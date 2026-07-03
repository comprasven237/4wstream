# 4WStreamLive — Sistema de Streaming 24/7 Multi-Canal

Transmisión continua automatizada para YouTube con dos canales: **@4Wedia** (primario, música 24/7) y **@4WStream** (secundario, noticias/tech/lifestyle/finanzas).

Diseñado para correr en hardware mínimo (Intel Celeron N2805, 1.8GB RAM, Intel HD Graphics BayTrail). Usa CPU encoding `libx264 ultrafast` — la GPU BayTrail no da ventaja en encoding pero sí en decode local.

---

## Requisitos del Sistema

### Hardware mínimo
- CPU: cualquier x86_64 (probado en Intel Celeron N2805)
- RAM: 1.5GB+ (2GB recomendado para ambos canales simultáneos)
- Disco: 20GB+ (depende de la biblioteca de videos)
- Red: subida ≥ 2 Mbps por canal (depende de resolución/bitrate)

### Software Requerido

```bash
# Sistema base
sudo apt update && sudo apt install -y python3 python3-pip python3-venv ffmpeg curl git

# MediaMTX (servidor RTMP)
# Descargar desde: https://github.com/bluenviron/mediamtx/releases
# Binario único, ~10MB. Colocar en ~/4wstreamlive/mediamtx o en $PATH

# Python packages (instalar en venv)
pip install aiohttp google-auth google-auth-oauthlib google-auth-httplib2 google-api-python-client yt-dlp
```

### Servicios Externos
- **YouTube Data API v3** — habilitada en Google Cloud Console, con OAuth 2.0 configurado
- **Google Cloud Project** — con credenciales OAuth (client ID + client secret)
- **Bot de Telegram** (opcional) — token de @BotFather para control remoto vía Hermes

---

## Configuración Inicial (Primera Vez)

### 1. Clonar y crear estructura

```bash
git clone <repo-url> ~/4wstreamlive
cd ~/4wstreamlive
mkdir -p logs videos music config channels/4wedia channels/4wstream
```

### 2. Configurar MediaMTX

Crear `config/mediamtx.yml`:

```yaml
logLevel: info
rtmp: yes
rtmpAddress: :1935
paths:
  live/4wedia:
    source: publisher
  live/4wstream:
    source: publisher
```

### 3. Configurar canales

Crear `config/channels.json`:

```json
{
  "4wedia": {
    "name": "4Wedia",
    "description": "Música 24/7",
    "youtube_channel_id": "<tu_channel_id>",
    "pipe": "/tmp/4w_stream_pipe_4wedia",
    "schedule_file": "channels/4wedia/schedule.json",
    "media_path": "music",
    "banner_default": "BANNER8_720p",
    "video_width": 640,
    "video_height": 360,
    "video_bitrate": "800k",
    "video_framerate": 18,
    "audio_bitrate": "128k",
    "audio_channels": 2,
    "audio_sample_rate": 44100,
    "rtmp_path": "live/4wedia",
    "relay_port": 1936,
    "env_file": "config/.env.4wedia"
  },
  "4wstream": {
    "name": "4WStream",
    "description": "Contenido variado 24/7",
    "youtube_channel_id": "<tu_channel_id>",
    "pipe": "/tmp/4w_stream_pipe_4wstream",
    "schedule_file": "channels/4wstream/schedule.json",
    "media_path": "videos",
    "banner_default": "Banner_720p",
    "video_width": 640,
    "video_height": 360,
    "video_bitrate": "800k",
    "video_framerate": 18,
    "audio_bitrate": "128k",
    "audio_channels": 2,
    "audio_sample_rate": 44100,
    "rtmp_path": "live/4wstream",
    "relay_port": 1937,
    "env_file": "config/.env.4wstream"
  }
}
```

### 4. Archivos .env por canal

Crear `config/.env.4wedia`:

```bash
YOUTUBE_STREAM_KEY=<stream_key_de_youtube>    # Se renueva por broadcast
YOUTUBE_CHANNEL_ID=<channel_id>
YOUTUBE_CLIENT_ID=<oauth_client_id>
YOUTUBE_CLIENT_SECRET=<oauth_client_secret>
BANNER_DEFAULT=BANNER8_720p
VIDEO_WIDTH=640
VIDEO_HEIGHT=360
VIDEO_BITRATE=800k
VIDEO_FRAMERATE=18
AUDIO_BITRATE=128k
SKIP_GAP_SECONDS=3
```

Crear `config/.env.4wstream` con los mismos campos pero valores del canal secundario.

### 5. Autenticación OAuth YouTube

```bash
# Primera vez — autorizar la aplicación con Google
python3 scripts/authorize_youtube.py

# Esto abre un navegador, pide login Google, y guarda:
#   config/youtube-oauth-client.json    (credenciales de app)
#   config/youtube-oauth-token-4wedia.json   (token por canal)
#   config/youtube-oauth-token-4wstream.json

# Refresco automático cada 30 min:
python3 scripts/refresh_youtube_tokens.py --once
```

**⚠️ Regla crítica:** Todos los scripts deben obtener el token vía `youtube_auth.obtener_token(canal)`. **NUNCA leer `access_token` directamente del JSON.**

### 6. Crear programación (schedule)

Crear `channels/4wedia/schedule.json`:

```json
{
  "version": 1,
  "blocks": [
    {
      "day": "monday",
      "start": "00:00",
      "end": "06:00",
      "type": "music",
      "genre": "ambient",
      "title": "Ambient Night",
      "description": "Música ambiental para la madrugada"
    },
    {
      "day": "monday",
      "start": "06:00",
      "end": "12:00",
      "type": "music",
      "genre": "lofi",
      "title": "Lo-Fi Morning",
      "description": "Lo-fi para empezar el día"
    }
  ]
}
```

Misma estructura para `channels/4wstream/schedule.json` pero con type `video` y paths a archivos.

### 7. Poblar biblioteca de contenido

```
music/                          # Contenido de @4Wedia (solo audio)
├── ambient/
│   ├── track1.mp3
│   └── track2.flac
├── lofi/
│   └── ...
├── jazz/
├── classical/
└── electronic/

videos/                         # Contenido de @4WStream (video + audio)
├── tech/
├── news/
├── lifestyle/
├── finances/
└── registry.json              # Índice de videos con metadata
```

`videos/registry.json`:

```json
{
  "videos": [
    {
      "file": "tech/ai_news_2026.mp4",
      "title": "AI News July 2026",
      "duration_seconds": 600,
      "license": "CC BY",
      "source_url": "https://..."
    }
  ]
}
```

---

## Estructura Completa del Proyecto

```
~/4wstreamlive/
├── config/
│   ├── channels.json              # Config multi-canal (datos, paths, encoding)
│   ├── mediamtx.yml               # Config servidor RTMP local
│   ├── .env.4wedia                # Environment variables @4Wedia
│   ├── .env.4wstream              # Environment variables @4WStream
│   ├── ai_config.json             # Config del chat AI del dashboard (NO Hermes)
│   ├── custom_broadcasts.json     # Broadcasts personalizados
│   ├── youtube-oauth-client.json  # OAuth client credentials
│   ├── youtube-oauth-token-4wedia.json
│   └── youtube-oauth-token-4wstream.json
├── channels/
│   ├── 4wedia/
│   │   └── schedule.json          # Programación semanal
│   └── 4wstream/
│       └── schedule.json
├── src/                           # CORE — lógica principal
│   ├── config_loader.py           # ChannelConfig dataclass + loader
│   ├── stream_manager.py          # ORQUESTADOR: schedule → ffmpeg → pipe → YouTube metadata
│   ├── stream_pipe.py             # FIFO a RTMP (conecta ffmpeg → MediaMTX)
│   ├── youtube_auth.py            # OAuth2 centralizado (obtener_token, refresh)
│   ├── youtube_updater.py         # YouTube Data API: título, descripción, transiciones
│   ├── watchdog.py                # Health check periódico por canal
│   └── scraper.py                 # Scraper de contenido (buscador de videos)
├── scripts/                       # PERIPHERALS — servicios, herramientas
│   ├── api_server.py              # REST API :8080 para el dashboard
│   ├── log_monitor.py             # Supervisor pasivo de logs
│   ├── rtmps_tunnel.py            # Proxy TLS: RTMP → RTMPS (:1936/:1937)
│   ├── relay_4wedia.sh            # Relay ffmpeg -c copy → YouTube @4Wedia
│   ├── relay_4wstream.sh          # Relay ffmpeg -c copy → YouTube @4WStream
│   ├── refresh_youtube_tokens.py  # Cron de refresco OAuth
│   ├── authorize_youtube.py       # First-time OAuth authorization flow
│   ├── youtube_scheduler.py       # Programador de streams vía YouTube API
│   ├── test_youtube_api.py        # Diagnóstico y test de YouTube API
│   ├── classify_schedule.py       # Clasificador de bloques de schedule
│   ├── generate_chrome_lut.py     # Generador de LUTs cromáticas para banners
│   ├── hermes_bridge.py           # Puente HTTP → Hermes Agent (:3005)
│   └── install.sh                 # Generador de servicios systemd
├── Dashboard/
│   └── 4wstreamlive_dashboard.html # Panel web completo (parrilla, status, chat AI)
├── videos/                        # Biblioteca de video organizada por categoría
│   └── registry.json              # Índice con metadata (título, duración, licencia)
├── music/                         # Biblioteca de música organizada por género
├── logs/                          # Todos los logs del sistema
├── tests/                         # Tests
├── pyproject.toml                 # Python project config
├── check_status.py                # Health check rápido
├── start_local.sh                 # Inicio rápido (modo local)
├── stop_local.sh                  # Apagado limpio
├── AGENTS.md                      # Instrucciones para agentes IA
└── README.md                      # Este archivo
```

---

## Arquitectura del Pipeline

```
┌─────────────────────────────────────────────────────────┐
│  stream_manager.py --channel 4wedia                      │
│  ┌─────────────┐    ┌──────────┐                        │
│  │ Lee schedule │ → │ FFmpeg   │ → H.264+AAC → FIFO     │
│  │ (JSON)       │    │ libx264  │   /tmp/4w_stream...   │
│  └─────────────┘    └──────────┘                        │
└──────────────────────────┬──────────────────────────────┘
                           │ (named pipe / FIFO)
                           ▼
┌──────────────────────────────────────────────────────────┐
│  stream_pipe.py --channel 4wedia                          │
│  Lee bytes del FIFO → publica RTMP a 127.0.0.1:1935     │
└──────────────────────────┬───────────────────────────────┘
                           │ rtmp://127.0.0.1:1935/live/4wedia
                           ▼
┌──────────────────────────────────────────────────────────┐
│  MediaMTX (:1935) — Hub RTMP local                        │
│  Recibe múltiples streams y los sirve a relays            │
│  Paths: live/4wedia, live/4wstream                       │
└────────────────────┬──────────────────┬───────────────────┘
                     │                  │
                     ▼                  ▼
┌────────────────────────┐  ┌────────────────────────┐
│ relay_4wedia.sh        │  │ relay_4wstream.sh       │
│ ffmpeg -c copy         │  │ ffmpeg -c copy          │
│ (zero CPU, copy stream)│  │ (zero CPU, copy stream) │
└───────────┬────────────┘  └───────────┬────────────┘
            │                           │
            ▼                           ▼
┌────────────────────────┐  ┌────────────────────────┐
│ rtmps_tunnel :1936     │  │ rtmps_tunnel :1937     │
│ TLS proxy RTMP→RTMPS   │  │ TLS proxy RTMP→RTMPS   │
└───────────┬────────────┘  └───────────┬────────────┘
            │                           │
            ▼                           ▼
    a.rtmp.youtube.com:443      b.rtmp.youtube.com:443
            │                           │
            ▼                           ▼
      YouTube @4Wedia            YouTube @4WStream
```

### Por qué este diseño

1. **FFmpeg codifica una sola vez** (CPU-intensive). El relay usa `-c copy` (zero CPU) para duplicar.
2. **MediaMTX** como hub RTMP local — desacopla encoding del envío a YouTube.
3. **FIFO (named pipe)** en lugar de RTMP directo — evita timeouts de conexión entre ffmpeg y el pipe.
4. **rtmps_tunnel** como proxy TLS — evade bloqueos de puerto 1935 (RTMP plano) usando RTMPS sobre 443.
5. **Cada canal es independiente** — fallo en uno no afecta al otro.

---

## Inicio Rápido

### Modo Local (desarrollo/pruebas)

```bash
cd ~/4wstreamlive
bash start_local.sh
```

Esto levanta secuencialmente:
1. API Server (:8080)
2. Log Monitor
3. MediaMTX (:1935)
4. Stream Pipes (4wedia + 4wstream)
5. Stream Managers (orquestadores)
6. Túneles RTMPS (:1936, :1937)
7. Relays (ffmpeg copy → YouTube)
8. Refresh Tokens (cron OAuth)

### Detener

```bash
bash stop_local.sh
```

### Modo Systemd (producción 24/7)

```bash
# Instalar servicios
sudo python3 scripts/install.sh

# Habilitar e iniciar todos
sudo systemctl enable mediamtx \
  4w-stream-manager-4wedia 4w-stream-manager-4wstream \
  4w-stream-pipe-4wedia 4w-stream-pipe-4wstream \
  4w-relay-4wedia 4w-relay-4wstream \
  4w-rtmps-tunnel-4wedia 4w-rtmps-tunnel-4wstream \
  4w-api-server 4w-log-monitor 4w-refresh-tokens \
  4w-watchdog.timer

sudo systemctl start mediamtx \
  4w-stream-manager-4wedia 4w-stream-manager-4wstream \
  4w-stream-pipe-4wedia 4w-stream-pipe-4wstream \
  4w-relay-4wedia 4w-relay-4wstream \
  4w-rtmps-tunnel-4wedia 4w-rtmps-tunnel-4wstream \
  4w-api-server 4w-log-monitor 4w-refresh-tokens \
  4w-watchdog.timer
```

---

## Gestión de la Programación (Schedule)

### Formato

Cada canal tiene un `schedule.json` con bloques de tiempo:

```json
{
  "version": 1,
  "blocks": [
    {
      "day": "monday",         // monday-sunday
      "start": "06:00",        // HH:MM 24h
      "end": "12:00",
      "type": "music",         // music | video | banner | intermission
      "genre": "lofi",         // subcarpeta en music/ o videos/
      "title": "Lo-Fi Morning",
      "description": "Lo-fi beats para empezar el día"
    }
  ]
}
```

### Modificar en vivo

```bash
# Editar el JSON
nano channels/4wedia/schedule.json

# Recargar sin apagar el stream
touch /tmp/reload_schedule_4wedia
# El stream_manager detecta el flag y recarga en el próximo ciclo
```

### Forzar skip al siguiente bloque

```bash
touch /tmp/skip_signal_4wedia
```

---

## Monitoreo y Control

### Health Check Rápido

```bash
# Diagnóstico completo
python3 src/watchdog.py --all

# Estado de procesos
ps aux | grep -E "ffmpeg|stream_pipe|relay_4w|rtmps_tunnel|mediamtx" | grep -v grep

# Estado de puertos
ss -tlnp | grep -E "1935|8080|3000"

# Estado vía API
curl -s http://localhost:8080/api/system/status | python3 -m json.tool
```

⚠️ **Cuidado:** Los datos de `bitrate_kbps`, `fps`, `frames` en `/api/system/status` son del **último run**, no del estado en vivo. Siempre verificar con `ps aux | grep ffmpeg` primero.

### Logs

```
logs/
├── stream_manager_4wedia.log     # Orquestador — schedule, ffmpeg output, YouTube metadata
├── stream_manager_4wstream.log
├── 4w_stream_pipe_4wedia.log     # Pipe — bytes leídos, reconexiones
├── 4w_stream_pipe_4wstream.log
├── relay_4wedia.log              # Relay — ffmpeg copy output, estado conexión RTMPS
├── relay_4wstream.log
├── rtmps_tunnel_4wedia.log       # Tunnel — conexiones TLS, handshake
├── rtmps_tunnel_4wstream.log
├── api_server.log                # API — requests, errores
├── watchdog.log                  # Watchdog — health checks periódicos
└── youtube_diagnostico.json      # Último diagnóstico YouTube API
```

### Parada de Emergencia

```bash
pkill -9 -f stream_manager.py
pkill -9 -f stream_pipe.py
pkill -9 -f relay_4w
pkill -9 -f rtmps_tunnel
pkill -9 -x ffmpeg
```

---

## Hermes Agent — Integración con IA

[Hermes Agent](https://hermes-agent.ai) es el agente IA autónomo que controla el sistema por voz/texto vía Telegram y web.

### Componentes Hermes

| Componente | Puerto | Rol |
|---|---|---|
| Hermes Dashboard | 3000 | UI web completa |
| Hermes Gateway | (PID) | Mensajería multicanal (Telegram) |
| Hermes Bridge | 3005 | Puente HTTP Dashboard 4WSL → Hermes |

### Inicio Dashboard Hermes

```bash
hermes dashboard --port 3000 --host 0.0.0.0 --skip-build --no-open
```

Acceso: `http://<ip-servidor>:3000`

### Inicio Gateway (Telegram)

```bash
# Configurar .env de Hermes
# ~/.hermes/.env:
#   TELEGRAM_BOT_TOKEN=<token_de_botfather>
#   TELEGRAM_CHAT_ID=<tu_chat_id>

hermes gateway run
```

### Skills de Hermes para 4WStreamLive

Hermes carga el skill `4wstreamlive` desde `~/.hermes/skills/media/4wstreamlive/SKILL.md` que contiene todos los comandos operativos. El usuario puede decir frases como:

- "Inicia el sistema" / "Estado del sistema" / "Salta al siguiente video"
- "Reinicia el relay" / "Dame los logs" / "Cambia a privado"

### Comandos Útiles de Hermes

```bash
hermes                        # Chat interactivo
hermes -z "estado del sistema" # Consulta one-shot
hermes doctor                 # Diagnóstico de configuración
hermes dashboard --port 3000  # Dashboard web
hermes gateway run            # Gateway mensajería
hermes skills                 # Ver skills instalados
```

---

## Troubleshooting

### "Agente HERMES" dice "Sin configurar" en el dashboard
El chat del dashboard usa `config/ai_config.json` (NO Hermes Agent). Abrir "Configurar APIs", elegir provider y API key, guardar.

### Relay se suspende/cuelga
```bash
pkill -f relay_4wedia && sleep 1 && bash scripts/relay_4wedia.sh &
```
Los relays ya incluyen `-nostdin` para evitar suspensión por stdin.

### Broken pipe / ffmpeg no escribe al FIFO
```bash
pkill -f stream_pipe.py && pkill -x ffmpeg
python3 src/stream_pipe.py --channel 4wedia &
python3 src/stream_manager.py --channel 4wedia &
```

### MediaMTX "i/o timeout"
Reducir resolución o framerate en `config/.env.<canal>`:
```bash
VIDEO_WIDTH=480   # de 640
VIDEO_HEIGHT=270  # de 360
VIDEO_FRAMERATE=15  # de 18
```

### Conexiones CLOSE-WAIT colgadas
```bash
pkill -f stream_pipe.py && pkill -x ffmpeg
# Luego reiniciar pipe y manager
```

### Token YouTube expirado
```bash
python3 scripts/refresh_youtube_tokens.py --once
```

### Hermes Dashboard no arranca (puerto 3000 ocupado)
```bash
ss -tlnp | grep ":3000 "     # ¿quién lo ocupa?
pkill -f api_server           # puede ser el API server si no se cambió a :8080
hermes dashboard --port 3000 --host 0.0.0.0 --skip-build --no-open
```

### Gateway Hermes no conecta a Telegram
```bash
# Verificar token en ~/.hermes/.env
grep TELEGRAM_BOT_TOKEN ~/.hermes/.env

# Ver logs del gateway
tail -f ~/.hermes/logs/gateway.log

# Si hay DNS failure para api.telegram.org:
# Cambiar DNS a 8.8.8.8 o hardcodear IP en /etc/hosts
```

---

## Limitaciones del Hardware

- **CPU encoding, no GPU:** BayTrail `h264_vaapi` no supera a `libx264 ultrafast` (~18fps ambos a 640×360). Usar CPU encoding.
- **Resolución máxima recomendada:** 640×360 a 18fps para stream estable
- **Dos canales simultáneos:** posible pero al límite del Celeron N2805 (~1.8GB RAM)
- **GPU decode útil para playback local** (framebuffer HDMI) pero no para encoding

---

## AGENTS.md — Instrucciones para IAs

El archivo `AGENTS.md` contiene reglas que cualquier AI agent debe seguir al trabajar en este proyecto. Actualmente cubre la regla crítica de OAuth. Se debe expandir con reglas de arquitectura y troubleshooting.

---

## Puertos del Sistema

| Puerto | Proceso | Protocolo |
|---|---|---|
| 1935 | MediaMTX | RTMP (local) |
| 1936 | rtmps_tunnel 4Wedia | TLS → RTMPS |
| 1937 | rtmps_tunnel 4WStream | TLS → RTMPS |
| 8080 | API Server 4WSL | HTTP REST |
| 3000 | Hermes Dashboard | HTTP (UI web) |
| 3005 | Hermes Bridge | HTTP (puente dashboard → Hermes) |
| 8642 | Hermes API Server | HTTP (API interna Hermes) |