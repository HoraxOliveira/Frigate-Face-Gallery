# Frigate-Face-Gallery
A web-based gallery for managing Frigate's native facial recognition, running entirely on your local network. It adds capabilities not available in Frigate's built-in UI


## What it does

Frigate 0.17+ includes native facial recognition, but its interface is limited: you can train faces and review recent recognitions, but you cannot easily browse all recordings by person, correct misidentified events, or manage your training library. This project fills that gap.

**Recordings view** — for each person in your household, shows a mosaic of all Frigate events where that person was recognized. Each card displays the camera name, date, time, and duration, and plays the clip on hover. Clicking a card opens the full video in a modal player.

**Reassign** — when Frigate misidentifies a person, you can reassign the event to the correct person directly from the gallery. This does two things simultaneously: moves the face image from Frigate's `train/` folder to the correct person's training folder (equivalent to manually confirming it in Frigate's `/faces` UI), and updates the event's `sub_label` via Frigate's API. The model will use the corrected image the next time Frigate restarts.

**Delete events** — remove false positives or unwanted events directly from the gallery.

**Training library view** — shows all confirmed face images for each person. You can delete individual images to remove duplicates or incorrect ones, which improves recognition accuracy over time.

**Auto-detection** — the gallery detects whether you're accessing it from the local network or via ZeroTier (or any other VPN), and configures itself accordingly. No manual URL changes needed.

---

## Architecture

The solution adds two components alongside Frigate:

- **nginx container** — serves the HTML gallery and proxies API requests to Frigate, solving browser CORS restrictions
- **face_manager.py** — a lightweight Python HTTP server running as a systemd service on the Frigate VM, handling file operations (moving and deleting face images) that can't be done from the browser

Everything runs on the same machine as Frigate. No external services, no cloud, no dependencies beyond Python 3 (already present on Ubuntu) and nginx (via Docker).

---

## Requirements

- Frigate 0.17+ with native facial recognition enabled and working
- Frigate running inside a Docker container on an Ubuntu VM (tested on Proxmox VE 9.x)
- Docker Compose
- Python 3 (standard Ubuntu installation)
- SSH access to the Frigate VM

---

## Installation

### Step 1 — Create the face_manager backend

SSH into your Frigate VM:

```bash
ssh user@<frigate-vm-ip>
```

Create the backend script:

```bash
sudo tee /mnt/frigate-data/face_manager.py << 'EOF'
#!/usr/bin/env python3
import http.server
import json
import os
import shutil
import urllib.request
import urllib.parse
from pathlib import Path

FACES_DIR = Path("/mnt/frigate-data/storage/clips/faces")
TRAIN_DIR = FACES_DIR / "train"
FRIGATE_API = "http://localhost:5000"
PORT = 8889

class FaceManagerHandler(http.server.BaseHTTPRequestHandler):

    def log_message(self, format, *args):
        print(f"[face_manager] {self._format_address()} {format % args}")

    def _format_address(self):
        return self.address_string()

    def send_json(self, code, data):
        body = json.dumps(data).encode()
        self.send_response(code)
        self.send_header("Content-Type", "application/json")
        self.send_header("Content-Length", len(body))
        self.send_header("Access-Control-Allow-Origin", "*")
        self.end_headers()
        self.wfile.write(body)

    def do_OPTIONS(self):
        self.send_response(200)
        self.send_header("Access-Control-Allow-Origin", "*")
        self.send_header("Access-Control-Allow-Methods", "POST, GET, DELETE, OPTIONS")
        self.send_header("Access-Control-Allow-Headers", "Content-Type")
        self.end_headers()

    def do_DELETE(self):
        if not self.path.startswith("/library/"):
            self.send_json(404, {"error": "Not found"})
            return
        parts = self.path[len("/library/"):].split("/", 1)
        if len(parts) != 2:
            self.send_json(400, {"error": "Bad path"})
            return
        person, filename = parts[0], parts[1]
        if "/" in filename or ".." in filename or not filename.endswith(".webp"):
            self.send_json(400, {"error": "Invalid filename"})
            return
        filepath = FACES_DIR / person / filename
        if not filepath.exists():
            self.send_json(404, {"error": "File not found"})
            return
        try:
            filepath.unlink()
            self.send_json(200, {"deleted": filename})
        except Exception as e:
            self.send_json(500, {"error": str(e)})

    def do_GET(self):
        if not self.path.startswith("/library/"):
            self.send_json(404, {"error": "Not found"})
            return
        person = self.path[len("/library/"):].rstrip("/")
        if "/" in person or ".." in person:
            self.send_json(400, {"error": "Invalid person"})
            return
        person_dir = FACES_DIR / person
        if not person_dir.exists():
            self.send_json(200, {"files": []})
            return
        files = sorted([f.name for f in person_dir.iterdir() if f.suffix == ".webp"])
        self.send_json(200, {"files": files})

    def do_POST(self):
        if self.path != "/reassign":
            self.send_json(404, {"error": "Not found"})
            return
        length = int(self.headers.get("Content-Length", 0))
        body = self.rfile.read(length)
        try:
            data = json.loads(body)
            event_id = data["event_id"]
            new_name = data["new_name"]
        except Exception as e:
            self.send_json(400, {"error": f"Bad request: {e}"})
            return
        if not new_name or "/" in new_name or ".." in new_name:
            self.send_json(400, {"error": "Invalid name"})
            return
        moved = []
        errors = []
        if TRAIN_DIR.exists():
            for f in TRAIN_DIR.iterdir():
                if f.name.startswith(event_id + "-"):
                    remainder = f.name[len(event_id)+1:]
                    rem_parts = remainder.split("-")
                    if len(rem_parts) < 3:
                        errors.append(f"Unexpected filename format: {f.name}")
                        continue
                    timestamp_frame = rem_parts[0]
                    dest_dir = FACES_DIR / new_name
                    dest_dir.mkdir(exist_ok=True)
                    dest_file = dest_dir / f"{new_name}-{timestamp_frame}.webp"
                    try:
                        shutil.move(str(f), str(dest_file))
                        moved.append(f.name)
                    except Exception as e:
                        errors.append(f"Move failed for {f.name}: {e}")
        frigate_ok = False
        frigate_msg = ""
        try:
            payload = json.dumps({"subLabel": new_name}).encode()
            req = urllib.request.Request(
                f"{FRIGATE_API}/api/events/{event_id}/sub_label",
                data=payload,
                headers={"Content-Type": "application/json"},
                method="POST"
            )
            with urllib.request.urlopen(req, timeout=5) as resp:
                frigate_ok = resp.status == 200
                frigate_msg = resp.read().decode()
        except Exception as e:
            frigate_msg = str(e)
        result = {
            "event_id": event_id,
            "new_name": new_name,
            "files_moved": moved,
            "files_moved_count": len(moved),
            "errors": errors,
            "frigate_api_ok": frigate_ok,
            "frigate_api_msg": frigate_msg
        }
        code = 200 if (frigate_ok and not errors) else 207
        self.send_json(code, result)

if __name__ == "__main__":
    os.chdir("/")
    print(f"[face_manager] Starting on port {PORT}")
    print(f"[face_manager] FACES_DIR: {FACES_DIR}")
    server = http.server.HTTPServer(("0.0.0.0", PORT), FaceManagerHandler)
    server.serve_forever()
EOF
```

> **Note:** Adjust `FACES_DIR` and `FRIGATE_API` at the top of the script if your paths differ.

---

### Step 2 — Create the systemd service

```bash
sudo tee /etc/systemd/system/face-manager.service << 'EOF'
[Unit]
Description=Frigate Face Manager API
After=network.target

[Service]
Type=simple
User=root
ExecStart=/usr/bin/python3 /mnt/frigate-data/face_manager.py
Restart=always
RestartSec=5
Environment=PYTHONUNBUFFERED=1

[Install]
WantedBy=multi-user.target
EOF

sudo systemctl daemon-reload
sudo systemctl enable face-manager
sudo systemctl start face-manager
```

Verify it's running:

```bash
sudo systemctl status face-manager
```

---

### Step 3 — Create the nginx configuration

```bash
sudo tee /mnt/frigate-data/nginx.conf << 'EOF'
server {
    listen 80;
    location /api/ {
        proxy_pass http://<frigate-vm-ip>:5000/api/;
        proxy_set_header Host $host;
        add_header 'Access-Control-Allow-Origin' '*' always;
    }
    location /faces/ {
        proxy_pass http://<frigate-vm-ip>:8889/;
        proxy_set_header Host $host;
        add_header 'Access-Control-Allow-Origin' '*' always;
    }
    location /faceimg/ {
        alias /mnt/frigate-data/storage/clips/faces/;
        add_header 'Access-Control-Allow-Origin' '*' always;
    }
    location / {
        root /usr/share/nginx/html;
        index index.html;
    }
}
EOF
```

> Replace `<frigate-vm-ip>` with your Frigate VM's IP address.

---

### Step 4 — Create the gallery HTML file

Create the file `/mnt/frigate-data/frigate_faces.html` and paste your HTML gallery code inside it:

```bash
sudo tee /mnt/frigate-data/frigate_faces.html << 'HTMLEOF'
<!DOCTYPE html>
<html lang="es">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Frigate · Reconocimiento Facial</title>
<style>
  :root {
    --bg: #0d1117;
    --surface: #161b22;
    --border: #21262d;
    --accent: #2ea043;
    --accent-dim: #1a3a25;
    --text: #e6edf3;
    --text-dim: #7d8590;
    --card-bg: #1c2128;
    --hover: #262d36;
    --danger: #da3633;
    --danger-dim: #3a1a1a;
    --radius: 8px;
  }
  * { box-sizing: border-box; margin: 0; padding: 0; }
  body { background: var(--bg); color: var(--text); font-family: system-ui, sans-serif; min-height: 100vh; }
  header { background: var(--surface); border-bottom: 1px solid var(--border); padding: 16px 24px; position: sticky; top: 0; z-index: 100; }
  header h1 { font-size: 16px; font-weight: 600; }
  header .subtitle { font-size: 12px; color: var(--text-dim); margin-top: 2px; }
  .config-bar { background: var(--surface); border-bottom: 1px solid var(--border); padding: 10px 24px; display: flex; align-items: center; gap: 10px; font-size: 13px; flex-wrap: wrap; }
  .config-bar label { color: var(--text-dim); }
  .config-bar input { background: var(--bg); border: 1px solid var(--border); border-radius: 6px; color: var(--text); padding: 5px 10px; font-size: 13px; width: 260px; }
  .config-bar input:focus { outline: none; border-color: var(--accent); }
  .btn { background: var(--accent-dim); border: 1px solid var(--accent); color: var(--accent); border-radius: 6px; padding: 5px 12px; font-size: 13px; cursor: pointer; transition: background 0.15s; }
  .btn:hover { background: var(--accent); color: #fff; }
  .tabs-bar { background: var(--surface); border-bottom: 1px solid var(--border); padding: 0 24px; display: flex; gap: 4px; overflow-x: auto; }
  .tab-btn { background: none; border: none; color: var(--text-dim); padding: 12px 16px; font-size: 14px; cursor: pointer; border-bottom: 2px solid transparent; white-space: nowrap; display: flex; align-items: center; gap: 6px; }
  .tab-btn:hover { color: var(--text); }
  .tab-btn.active { color: var(--text); border-bottom-color: var(--accent); }
  .tab-count { background: #21262d; border-radius: 10px; padding: 1px 7px; font-size: 11px; color: var(--text-dim); }
  .tab-btn.active .tab-count { background: var(--accent-dim); color: var(--accent); }
  .content { padding: 20px 24px; }
  .view-tabs { display: flex; gap: 8px; margin-bottom: 16px; }
  .view-tab { background: var(--surface); border: 1px solid var(--border); border-radius: 6px; color: var(--text-dim); padding: 6px 14px; font-size: 13px; cursor: pointer; transition: all 0.15s; }
  .view-tab.active { background: var(--accent-dim); border-color: var(--accent); color: var(--accent); }
  .stats-row { display: flex; gap: 12px; margin-bottom: 16px; flex-wrap: wrap; align-items: center; }
  .stat-pill { background: var(--surface); border: 1px solid var(--border); border-radius: 20px; padding: 4px 12px; font-size: 12px; color: var(--text-dim); }
  .stat-pill span { color: var(--text); font-weight: 600; }
  .limit-select { background: var(--bg); border: 1px solid var(--border); border-radius: 6px; color: var(--text); padding: 4px 8px; font-size: 12px; margin-left: auto; cursor: pointer; }
  .grid { display: grid; grid-template-columns: repeat(auto-fill, minmax(210px, 1fr)); gap: 12px; }
  .grid-sm { display: grid; grid-template-columns: repeat(auto-fill, minmax(140px, 1fr)); gap: 10px; }
  .card { background: var(--card-bg); border: 1px solid var(--border); border-radius: var(--radius); overflow: hidden; position: relative; transition: border-color 0.15s, transform 0.1s; }
  .card:hover { border-color: var(--accent); transform: translateY(-2px); }
  .card-thumb { width: 100%; aspect-ratio: 4/3; background: #000; display: flex; align-items: center; justify-content: center; overflow: hidden; position: relative; cursor: pointer; }
  .card-thumb video { width: 100%; height: 100%; object-fit: cover; }
  .card-thumb .no-clip { color: var(--text-dim); font-size: 11px; text-align: center; padding: 8px; }
  .clip-badge { position: absolute; top: 6px; right: 6px; background: rgba(0,0,0,0.75); border-radius: 4px; padding: 2px 6px; font-size: 10px; color: #fff; pointer-events: none; }
  .card-info { padding: 8px 10px 4px; }
  .card-camera { font-size: 11px; color: var(--accent); font-weight: 600; text-transform: uppercase; letter-spacing: 0.5px; margin-bottom: 3px; }
  .card-time { font-size: 12px; color: var(--text); }
  .card-duration { font-size: 11px; color: var(--text-dim); margin-top: 2px; }
  .card-actions { padding: 6px 10px 8px; display: flex; align-items: center; gap: 6px; border-top: 1px solid var(--border); margin-top: 4px; }
  .reassign-label { font-size: 11px; color: var(--text-dim); white-space: nowrap; }
  .reassign-select { background: var(--bg); border: 1px solid var(--border); border-radius: 5px; color: var(--text); font-size: 11px; padding: 3px 5px; flex: 1; cursor: pointer; }
  .btn-reassign { background: none; border: 1px solid var(--border); border-radius: 5px; color: var(--text-dim); font-size: 11px; padding: 3px 8px; cursor: pointer; white-space: nowrap; transition: all 0.15s; }
  .btn-reassign:hover { border-color: var(--accent); color: var(--accent); }
  .btn-reassign.success { border-color: var(--accent); color: var(--accent); background: var(--accent-dim); }
  .btn-reassign.error { border-color: var(--danger); color: var(--danger); }
  .lib-card { background: var(--card-bg); border: 1px solid var(--border); border-radius: var(--radius); overflow: hidden; position: relative; transition: border-color 0.15s; }
  .lib-card:hover { border-color: var(--danger); }
  .lib-card img { width: 100%; aspect-ratio: 1; object-fit: cover; display: block; background: #000; }
  .lib-card-actions { padding: 5px 8px; display: flex; justify-content: center; }
  .btn-delete { background: none; border: 1px solid var(--border); border-radius: 5px; color: var(--text-dim); font-size: 11px; padding: 3px 10px; cursor: pointer; width: 100%; transition: all 0.15s; }
  .btn-delete:hover { border-color: var(--danger); color: var(--danger); background: var(--danger-dim); }
  .btn-delete.success { border-color: var(--accent); color: var(--accent); background: var(--accent-dim); }
  .btn-delete.error { border-color: var(--danger); color: var(--danger); }
  .state-box { text-align: center; padding: 60px 24px; color: var(--text-dim); }
  .state-box .icon { font-size: 40px; margin-bottom: 12px; }
  .state-box p { font-size: 14px; }
  .spinner { width: 32px; height: 32px; border: 3px solid var(--border); border-top-color: var(--accent); border-radius: 50%; animation: spin 0.7s linear infinite; margin: 0 auto 14px; }
  @keyframes spin { to { transform: rotate(360deg); } }
  .modal-overlay { position: fixed; inset: 0; background: rgba(0,0,0,0.88); z-index: 1000; display: none; align-items: center; justify-content: center; padding: 20px; }
  .modal-overlay.open { display: flex; }
  .modal { background: var(--surface); border: 1px solid var(--border); border-radius: 12px; width: 100%; max-width: 900px; overflow: hidden; }
  .modal-header { padding: 14px 18px; display: flex; justify-content: space-between; align-items: flex-start; border-bottom: 1px solid var(--border); }
  .modal-title { font-size: 14px; font-weight: 600; }
  .modal-meta { font-size: 12px; color: var(--text-dim); margin-top: 3px; }
  .modal-close { background: none; border: none; color: var(--text-dim); cursor: pointer; font-size: 20px; padding: 2px 6px; border-radius: 4px; }
  .modal-close:hover { background: var(--hover); color: var(--text); }
  .modal video { width: 100%; display: block; background: #000; max-height: 72vh; }
  .modal-footer { padding: 10px 18px; display: flex; gap: 8px; border-top: 1px solid var(--border); align-items: center; flex-wrap: wrap; }
  .btn-link { font-size: 12px; color: var(--text-dim); text-decoration: none; border: 1px solid var(--border); border-radius: 5px; padding: 4px 10px; transition: color 0.15s; }
  .btn-link:hover { color: var(--text); border-color: var(--text-dim); }
  .modal-reassign { display: flex; align-items: center; gap: 6px; margin-left: auto; }
  .modal-reassign label { font-size: 12px; color: var(--text-dim); }
  .modal-reassign select { background: var(--bg); border: 1px solid var(--border); border-radius: 5px; color: var(--text); font-size: 12px; padding: 4px 6px; cursor: pointer; }
  .modal-reassign .btn-reassign { font-size: 12px; padding: 4px 10px; }
</style>
</head>
<body>
<header>
  <h1>&#128247; Frigate &middot; Galer&iacute;a de personas</h1>
  <div class="subtitle">Grabaciones reconocidas por reconocimiento facial</div>
</header>
<div class="config-bar">
  <label>URL de Frigate:</label>
  <input type="text" id="frigateUrl" value="">
  <button class="btn" onclick="reloadAll()">&#8635; Recargar</button>
  <span id="urlNote" style="font-size:11px;color:var(--text-dim)"></span>
</div>
<div class="tabs-bar" id="tabsBar"></div>
<div class="content"><div id="mainContent"></div></div>
<div class="modal-overlay" id="modalOverlay" onclick="closeModal(event)">
  <div class="modal">
    <div class="modal-header">
      <div>
        <div class="modal-title" id="modalTitle"></div>
        <div class="modal-meta" id="modalMeta"></div>
      </div>
      <button class="modal-close" onclick="closeModalDirect()">&#10005;</button>
    </div>
    <video id="modalVideo" controls autoplay></video>
    <div class="modal-footer">
      <a id="modalClipLink" class="btn-link" target="_blank">&#8659; Descargar clip</a>
      <div class="modal-reassign">
        <label>Reasignar / Eliminar:</label>
        <select id="modalReassignSelect"></select>
        <button class="btn-reassign" id="modalReassignBtn" onclick="doReassign()">Guardar</button>
      </div>
    </div>
  </div>
</div>
<script>
const PEOPLE=["Kari","Charlie","Luca","Teo","Romi","Chiara","Abu"];
let currentPerson=PEOPLE[0],currentLimit=100,currentView='events',cache={},libCache={},currentModalEventId=null;

function autoDetectUrl(){
  document.getElementById('frigateUrl').value=window.location.origin;
  document.getElementById('urlNote').textContent='Detectado: '+window.location.hostname;
}
function getBase(){return document.getElementById('frigateUrl').value.replace(/\/$/,'');}
function fmtTime(ts){if(!ts)return'?';return new Date(ts*1000).toLocaleString('es-AR',{day:'2-digit',month:'2-digit',year:'2-digit',hour:'2-digit',minute:'2-digit',second:'2-digit'});}
function fmtDur(s,e){if(!s||!e)return'';const sec=Math.round(e-s);return sec<60?sec+'s':Math.floor(sec/60)+'m '+(sec%60)+'s';}
function camLabel(c){return c.replace(/^cam_/,'').replace(/_/g,' ');}

function buildOpts(excludePerson){
  return '<option value="">— elegir —</option>'
    +'<option value="__DELETE__" style="color:#da3633">&#128465; Eliminar</option>'
    +PEOPLE.filter(p=>p!==excludePerson).map(p=>'<option value="'+p+'">'+p+'</option>').join('');
}

function buildTabs(){
  document.getElementById('tabsBar').innerHTML=PEOPLE.map(p=>
    '<button class="tab-btn '+(p===currentPerson?'active':'')+'" id="tab-'+p+'" onclick="selectPerson(\''+p+'\')">'+
    p+'<span class="tab-count" id="count-'+p+'">...</span></button>'
  ).join('');
}

function selectPerson(p){
  currentPerson=p;
  currentView='events';
  document.querySelectorAll('.tab-btn').forEach(b=>b.classList.remove('active'));
  const t=document.getElementById('tab-'+p);if(t)t.classList.add('active');
  renderCurrent();
}

function renderCurrent(){
  if(currentView==='events') renderPerson(currentPerson);
  else renderLibrary(currentPerson);
}

async function fetchPerson(person){
  const base=getBase(),key=base+'|'+person+'|'+currentLimit;
  if(cache[key])return cache[key];
  const resp=await fetch(base+'/api/events?label=person&sub_label='+encodeURIComponent(person)+'&limit='+currentLimit,{cache:'no-store'});
  if(!resp.ok)throw new Error('HTTP '+resp.status);
  const data=await resp.json();cache[key]=data;return data;
}

async function fetchLibrary(person){
  const base=getBase(),key='lib|'+person;
  if(libCache[key])return libCache[key];
  const resp=await fetch(base+'/faces/library/'+encodeURIComponent(person),{cache:'no-store'});
  if(!resp.ok)throw new Error('HTTP '+resp.status);
  const data=await resp.json();libCache[key]=data.files||[];return libCache[key];
}

function viewTabs(){
  return '<div class="view-tabs">'
    +'<button class="view-tab '+(currentView==='events'?'active':'')+'" onclick="switchView(\'events\')">&#127909; Grabaciones</button>'
    +'<button class="view-tab '+(currentView==='library'?'active':'')+'" onclick="switchView(\'library\')">&#128443; Biblioteca de entrenamiento</button>'
    +'</div>';
}

function switchView(v){
  currentView=v;
  renderCurrent();
}

async function renderPerson(person){
  const box=document.getElementById('mainContent');
  box.innerHTML=viewTabs()+'<div class="state-box"><div class="spinner"></div><p>Cargando grabaciones de <strong>'+person+'</strong>...</p></div>';
  let events;
  try{events=await fetchPerson(person);}
  catch(e){box.innerHTML=viewTabs()+'<div class="state-box"><div class="icon">&#9888;</div><p>Error al conectar con Frigate.<br>Verificá la URL arriba.</p></div>';return;}
  const badge=document.getElementById('count-'+person);
  if(badge)badge.textContent=events.length;
  if(!events.length){box.innerHTML=viewTabs()+'<div class="state-box"><div class="icon">&#128269;</div><p>No hay grabaciones para <strong>'+person+'</strong>.</p></div>';return;}
  events.sort((a,b)=>b.start_time-a.start_time);
  const cameras=[...new Set(events.map(e=>e.camera))];
  const withClip=events.filter(e=>e.has_clip).length;
  const base=getBase();
  let html=viewTabs()+'<div class="stats-row">'
    +'<div class="stat-pill"><span>'+events.length+'</span> grabaciones</div>'
    +'<div class="stat-pill"><span>'+withClip+'</span> con clip</div>'
    +'<div class="stat-pill"><span>'+cameras.length+'</span> c&aacute;mara(s)</div>'
    +'<select class="limit-select" onchange="changeLimit(this.value)">'
    +[50,100,200,500].map(l=>'<option value="'+l+'"'+(l===currentLimit?' selected':'')+'>Mostrar '+l+'</option>').join('')
    +'</select></div><div class="grid">';
  events.forEach(ev=>{
    const clipUrl=base+'/api/events/'+ev.id+'/clip.mp4';
    const thumb=ev.has_clip
      ?'<video src="'+clipUrl+'" preload="metadata" muted playsinline onmouseenter="this.play()" onmouseleave="this.pause();this.currentTime=0;" style="width:100%;height:100%;object-fit:cover;"></video><span class="clip-badge">&#9654; clip</span>'
      :'<div class="no-clip">Sin clip</div>';
    html+='<div class="card" id="card-'+ev.id+'">'
      +'<div class="card-thumb" onclick="openModal(\''+ev.id+'\',\''+person+'\',\''+ev.camera+'\','+ev.start_time+','+(ev.end_time||0)+','+ev.has_clip+')">'+thumb+'</div>'
      +'<div class="card-info">'
      +'<div class="card-camera">'+camLabel(ev.camera)+'</div>'
      +'<div class="card-time">'+fmtTime(ev.start_time)+'</div>'
      +'<div class="card-duration">'+fmtDur(ev.start_time,ev.end_time)+'</div>'
      +'</div>'
      +'<div class="card-actions">'
      +'<span class="reassign-label">Acci&oacute;n:</span>'
      +'<select class="reassign-select" id="sel-'+ev.id+'">'+buildOpts(person)+'</select>'
      +'<button class="btn-reassign" id="btn-'+ev.id+'" onclick="doReassignCard(\''+ev.id+'\')">OK</button>'
      +'</div></div>';
  });
  box.innerHTML=html+'</div>';
}

async function renderLibrary(person){
  const box=document.getElementById('mainContent');
  box.innerHTML=viewTabs()+'<div class="state-box"><div class="spinner"></div><p>Cargando biblioteca de <strong>'+person+'</strong>...</p></div>';
  let files;
  try{files=await fetchLibrary(person);}
  catch(e){box.innerHTML=viewTabs()+'<div class="state-box"><div class="icon">&#9888;</div><p>Error al cargar la biblioteca.</p></div>';return;}
  if(!files.length){box.innerHTML=viewTabs()+'<div class="state-box"><div class="icon">&#128443;</div><p>No hay im&aacute;genes de entrenamiento para <strong>'+person+'</strong>.</p></div>';return;}
  const base=getBase();
  let html=viewTabs()+'<div class="stats-row">'
    +'<div class="stat-pill"><span>'+files.length+'</span> im&aacute;genes de entrenamiento</div>'
    +'</div><div class="grid-sm">';
  files.forEach(filename=>{
    const imgUrl=base+'/faceimg/'+encodeURIComponent(person)+'/'+encodeURIComponent(filename);
    html+='<div class="lib-card" id="lib-'+encodeURIComponent(filename)+'">'
      +'<img src="'+imgUrl+'" loading="lazy" onerror="this.style.height=\'80px\';this.style.background=\'#1c2128\'">'
      +'<div class="lib-card-actions">'
      +'<button class="btn-delete" id="libdel-'+encodeURIComponent(filename)+'" onclick="deleteLibraryFile(\''+person+'\',\''+filename+'\')">&#128465; Eliminar</button>'
      +'</div></div>';
  });
  box.innerHTML=html+'</div>';
}

async function deleteLibraryFile(person,filename){
  if(!confirm('¿Eliminar esta imagen de entrenamiento? No se puede deshacer.'))return;
  const base=getBase();
  const btn=document.getElementById('libdel-'+encodeURIComponent(filename));
  if(btn){btn.textContent='...';btn.className='btn-delete';}
  try{
    const r=await fetch(base+'/faces/library/'+encodeURIComponent(person)+'/'+encodeURIComponent(filename),{method:'DELETE'});
    if(r.ok){
      if(btn){btn.innerHTML='&#10003;';btn.className='btn-delete success';}
      setTimeout(()=>{
        const card=document.getElementById('lib-'+encodeURIComponent(filename));
        if(card)card.remove();
        delete libCache['lib|'+person];
      },600);
    } else throw new Error(r.status);
  }catch(e){
    if(btn){btn.innerHTML='&#10007;';btn.className='btn-delete error';setTimeout(()=>{btn.innerHTML='&#128465; Eliminar';btn.className='btn-delete';},2000);}
  }
}

function changeLimit(val){currentLimit=parseInt(val);cache={};renderPerson(currentPerson);}

async function doReassignCard(id){
  const sel=document.getElementById('sel-'+id);
  const btn=document.getElementById('btn-'+id);
  if(!sel.value)return;
  if(sel.value==='__DELETE__'){
    if(!confirm('¿Eliminar este evento de Frigate? Esta acción no se puede deshacer.'))return;
    await deleteEvent(id,btn);
  } else {
    await reassignEvent(id,sel.value,btn);
  }
  setTimeout(()=>{const c=document.getElementById('card-'+id);if(c)c.remove();cache={};renderPerson(currentPerson);},800);
}

async function doReassign(){
  const sel=document.getElementById('modalReassignSelect');
  const btn=document.getElementById('modalReassignBtn');
  if(!sel.value||!currentModalEventId)return;
  if(sel.value==='__DELETE__'){
    if(!confirm('¿Eliminar este evento de Frigate? Esta acción no se puede deshacer.'))return;
    await deleteEvent(currentModalEventId,btn);
  } else {
    await reassignEvent(currentModalEventId,sel.value,btn);
  }
  setTimeout(()=>{const eid=currentModalEventId;closeModalDirect();const c=document.getElementById('card-'+eid);if(c)c.remove();cache={};renderPerson(currentPerson);},800);
}

async function deleteEvent(id,btn){
  const base=getBase();
  btn.textContent='...';btn.className='btn-reassign';
  try{
    const r=await fetch(base+'/api/events/'+id,{method:'DELETE'});
    if(r.ok){btn.innerHTML='&#10003;';btn.className='btn-reassign success';}
    else throw new Error(r.status);
  }catch(e){btn.innerHTML='&#10007;';btn.className='btn-reassign error';setTimeout(()=>{btn.textContent='OK';btn.className='btn-reassign';},2000);}
}

async function reassignEvent(id,name,btn){
  const base=getBase();
  btn.textContent='...';btn.className='btn-reassign';
  try{
    const r=await fetch(base+'/faces/reassign',{method:'POST',headers:{'Content-Type':'application/json'},body:JSON.stringify({event_id:id,new_name:name})});
    const data=await r.json();
    if(r.ok||r.status===207){btn.innerHTML='&#10003;';btn.className='btn-reassign success';}
    else throw new Error(r.status);
  }catch(e){btn.innerHTML='&#10007;';btn.className='btn-reassign error';setTimeout(()=>{btn.textContent='OK';btn.className='btn-reassign';},2000);}
}

function openModal(id,person,camera,startTs,endTs,hasClip){
  currentModalEventId=id;
  const base=getBase();
  document.getElementById('modalTitle').textContent=person+' \u00b7 '+camLabel(camera);
  document.getElementById('modalMeta').textContent=fmtTime(startTs)+'  \u00b7  '+fmtDur(startTs,endTs)+'  \u00b7  '+camera;
  const v=document.getElementById('modalVideo');
  const clipUrl=base+'/api/events/'+id+'/clip.mp4';
  if(hasClip){v.src=clipUrl;v.style.display='block';}else{v.src='';v.style.display='none';}
  document.getElementById('modalClipLink').href=hasClip?clipUrl:'#';
  const ms=document.getElementById('modalReassignSelect');
  ms.innerHTML=buildOpts(person);
  const mb=document.getElementById('modalReassignBtn');
  mb.textContent='Guardar';mb.className='btn-reassign';
  document.getElementById('modalOverlay').classList.add('open');
}

function closeModal(e){if(e.target===document.getElementById('modalOverlay'))closeModalDirect();}
function closeModalDirect(){
  document.getElementById('modalOverlay').classList.remove('open');
  const v=document.getElementById('modalVideo');v.pause();v.src='';
  currentModalEventId=null;
}
document.addEventListener('keydown',e=>{if(e.key==='Escape')closeModalDirect();});

function reloadAll(){cache={};libCache={};renderCurrent();PEOPLE.forEach(p=>{if(p!==currentPerson)fetchPerson(p).then(ev=>{const b=document.getElementById('count-'+p);if(b)b.textContent=ev.length;}).catch(()=>{});});}

autoDetectUrl();buildTabs();renderPerson(currentPerson);
setTimeout(()=>{PEOPLE.forEach(p=>{if(p!==currentPerson)fetchPerson(p).then(ev=>{const b=document.getElementById('count-'+p);if(b)b.textContent=ev.length;}).catch(()=>{});});},800);
</script>
</body>
</html>
HTMLEOF
```

---

### Step 5 — Add the nginx container to docker-compose

Edit your `/mnt/frigate-data/docker-compose.yml` and add the following service inside `services:`:

```yaml
  webpanel:
    image: nginx:alpine
    container_name: webpanel
    restart: unless-stopped
    ports:
      - "8888:80"
    volumes:
      - /mnt/frigate-data/frigate_faces.html:/usr/share/nginx/html/index.html:ro
      - /mnt/frigate-data/nginx.conf:/etc/nginx/conf.d/default.conf:ro
      - /mnt/frigate-data/storage/clips/faces:/mnt/frigate-data/storage/clips/faces:ro
```

Then start the container:

```bash
cd /mnt/frigate-data
sudo docker compose up -d webpanel
```

---

### Step 6 — Configure the gallery

Open the gallery HTML file and edit the `PEOPLE` array at the top of the `<script>` section to match the names you have trained in Frigate:

```javascript
const PEOPLE = ["Person1", "Person2", "Person3"];
```

Names must match exactly (case-sensitive) the folder names inside `/mnt/frigate-data/storage/clips/faces/`.

---

## Accessing the gallery

**Local network:**
```
http://<frigate-vm-ip>:8888
```

**Via ZeroTier or other VPN:**
```
http://<zerotier-ip>:8888
```

The gallery auto-detects the access URL and configures itself accordingly.

---

## How reassignment works

When you reassign an event to a different person:

1. The face image(s) in Frigate's `train/` folder for that event are moved to the correct person's training folder (`clips/faces/<PersonName>/`) and renamed following Frigate's convention (`PersonName-timestamp.webp`)
2. The event's `sub_label` is updated via Frigate's API

This is equivalent to manually confirming the face in Frigate's `/faces` UI. Frigate will use the corrected images to retrain the model on the next restart.

---

## Backup

The files you need to back up separately (not included in a standard Frigate backup):

| File | Description |
|------|-------------|
| `/mnt/frigate-data/frigate_faces.html` | The gallery |
| `/mnt/frigate-data/face_manager.py` | The backend |
| `/mnt/frigate-data/nginx.conf` | nginx config |
| `/etc/systemd/system/face-manager.service` | systemd service |

The face training data (`/mnt/frigate-data/storage/clips/faces/`) is included in a standard Frigate data backup.

---

## Tested on

- Frigate 0.17.1
- Ubuntu 24.04 VM on Proxmox VE 9.2.2
- Beelink EQi12 (Intel Core i3-1220P, OpenVINO detector)
- 9 ESP32-CAM cameras via ESPHome
