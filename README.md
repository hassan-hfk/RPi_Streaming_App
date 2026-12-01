# RPi Streaming App: Remote Car Control over the Internet

> Drive a Raspberry Pi car from any browser in the world, with low-latency live video.

A low-latency remote control dashboard for a Raspberry Pi car. Streams live camera video and transmits motor, servo, and joystick commands over the internet.

<p align="center">
  <img src="docs/dashboard.jpg" width="850" alt="Browser control dashboard"/>
  <br/><i>The browser dashboard served by <code>app.py</code>: connection and drive status, servo panel, D-pad and analog joystick. The video area fills in once the car's camera client connects.</i>
</p>

**Contents:** [At a glance](#at-a-glance) · [Technical overview](#technical-overview) · [In depth](#in-depth) · [Getting started](#getting-started)

---

## At a glance

**What it is.** A remote-control system for a Raspberry Pi car. The car streams camera video and receives driving and servo commands through a small relay server on a VPS, and the driver uses a browser dashboard.

**Why it matters.** Driving a robot over the internet needs low latency and no port-forwarding on the robot's side. This design keeps video and controls on separate, simple channels behind one public port.

**Highlights**

- Video as raw binary JPEG frames over WebSocket, no base64 or Socket.IO overhead
- Controls over Socket.IO for reliable, auto-reconnecting commands
- nginx exposes both on port 80; systemd services and debug endpoints for operations
- Second-generation design after the WebRTC version (RaspberryPi-Car-Dashboard)

**Stack:** Python, Flask-SocketIO, WebSockets, nginx, OpenCV, JavaScript, Raspberry Pi

---

## Technical overview

### Architecture

```mermaid
flowchart LR
    subgraph Car[Raspberry Pi car]
        CC[camera_client.py]
    end
    subgraph VPS[Contabo VPS]
        NG[nginx :80]
        SR[stream_relay.py :8765<br/>raw byte relay]
        AP[app.py Flask-SocketIO :5000]
        NG --> SR
        NG --> AP
    end
    subgraph User[Browser]
        UI[Dashboard<br/>video + joystick]
    end
    CC == JPEG frames<br/>raw WebSocket ==> SR
    SR == JPEG frames ==> UI
    UI -- motor / servo / joystick<br/>Socket.IO --> AP
    AP -- commands --> CC
```

The text version of the same layout:

```
RPi / PC  ──────────────────────────────────────────  Contabo VPS
                                                      
  camera_client.py                                    nginx (port 80)
  ├── Raw WebSocket  ──── ws://SERVER/stream ────►   stream_relay.py (port 8765)
  │   sends JPEG frames                               pure byte relay, zero parsing
  │
  └── SocketIO  ────────── http://SERVER:5000 ────►  app.py (Flask, port 5000)
      receives motor /                                sends commands back to RPi
      servo / joystick commands
                                                      
Browser  ──── http://SERVER ────────────────────────► nginx
  ├── receives JPEG frames via WebSocket
  └── sends motor / servo / joystick via SocketIO
```

**Key design decisions:**
- Video uses raw WebSocket binary frames (no base64, no SocketIO overhead)
- Controls use SocketIO (reliable, auto-reconnecting)
- nginx proxies both on port 80 — only one port needs to be open
- Camera identified at connect time via `auth` parameter — no registration events

### Repo Structure

```
├── app.py                  # Flask server — controls only (motor/servo/joystick)
├── stream_relay.py         # Asyncio WebSocket relay — video frames
├── camera_client.py        # Runs on RPi/PC — sends video, receives commands
├── nginx.conf              # nginx reverse proxy config
├── setup.sh                # One-command server setup script
├── templates/
│   └── index.html          # Dashboard UI
└── static/
    ├── css/
    │   └── style.css
    └── js/
        └── script.js       # Raw WebSocket video + SocketIO controls
```

---

## In depth

### Managing Services

```bash
# View live logs
sudo journalctl -fu stream_relay
sudo journalctl -fu rpi_controls

# Restart after updating code
git pull
sudo systemctl restart stream_relay rpi_controls

# Stop / start manually
sudo systemctl stop stream_relay rpi_controls
sudo systemctl start stream_relay rpi_controls
```

### Debug Endpoints

| URL | Description |
|-----|-------------|
| `http://SERVER/` | Main dashboard |
| `http://SERVER/debug` | Camera registration status |

`/debug` returns:
```json
{
  "camera_registered": true,
  "camera_sid": "abc123...",
  "direction": "STOP"
}
```

### Troubleshooting

**Dashboard shows "Waiting for camera"**
- Check `stream_relay` is running: `sudo systemctl status stream_relay`
- Check camera client is connected: look for `[Stream] Connected` in client terminal
- Check port 8765 is listening: `ss -tlnp | grep 8765`

**Controls not working**
- Open `http://SERVER/debug` — check `camera_registered` is `true`
- Check port 5000 is open: `ss -tlnp | grep 5000`
- Restart Flask: `sudo systemctl restart rpi_controls`

**High latency / lag**
- Lower `JPEG_QUALITY` and `TARGET_FPS` in `camera_client.py`
- Check server CPU: `top`
- Check upload speed on RPi/PC connection

**Camera not opening on Windows**
The client tries DirectShow first, then MSMF, then auto-detect.
If all fail, try changing `CAMERA_INDEX = 1` or `2`.

**GSM module connection**
Works the same as WiFi — RPi always initiates outbound connection so dynamic IP is not an issue.

---

## Getting started

### Server Setup (Contabo VPS — Ubuntu 22.04)

#### 1. Clone the repo

```bash
git clone https://github.com/YOUR_USERNAME/YOUR_REPO.git
cd YOUR_REPO
```

#### 2. Run setup

```bash
bash setup.sh
```

That's it. The script will:
- Install nginx, Python 3, pip
- Create a Python virtual environment
- Install all Python dependencies
- Configure nginx
- Create and start systemd services for auto-start on boot

#### 3. Verify

```bash
sudo systemctl status stream_relay
sudo systemctl status rpi_controls
```

Open in browser: `http://YOUR_SERVER_IP`

### Camera Client Setup (RPi / PC)

#### 1. Install dependencies

```bash
pip install opencv-python python-socketio websockets aiohttp
```

On Raspberry Pi:
```bash
pip install opencv-python-headless python-socketio websockets aiohttp
```

#### 2. Configure

Edit `camera_client.py` and set your server IP:

```python
SERVER_IP = 'YOUR_CONTABO_IP'
```

Tune these for your connection speed:

```python
TARGET_FPS   = 30    # lower if connection is slow
JPEG_QUALITY = 80    # lower for less bandwidth (range: 20-95)
FRAME_WIDTH  = 640
FRAME_HEIGHT = 640
```

**Bandwidth guide:**

| Quality | Resolution | FPS | Upload needed |
|---------|-----------|-----|--------------|
| Q80 | 640x640 | 30 | ~600 KB/s |
| Q50 | 640x480 | 15 | ~200 KB/s |
| Q30 | 320x240 | 10 | ~50 KB/s |

#### 3. Run

```bash
python camera_client.py
```

### Requirements

**Server (VPS)**
- Ubuntu 22.04 or Debian 12
- nginx
- Python 3.10+
- Open ports: 80, 5000

**Camera client**
- Python 3.8+
- opencv-python
- python-socketio
- websockets

---

## License

MIT
