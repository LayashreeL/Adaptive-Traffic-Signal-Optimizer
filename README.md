# Smart Traffic Management System

AI-powered adaptive traffic signal control with vehicle detection, dynamic signal optimization, and emergency green-corridor support. This repository includes a FastAPI backend, a React + Vite dashboard, a YOLOv8-based ML pipeline, and infrastructure services (PostgreSQL/TimescaleDB, Redis, MQTT).

**Overview**
- Real-time traffic density estimation from video feeds.
- Adaptive signal timing based on lane density.
- Emergency corridor activation and monitoring.
- Live dashboard with WebSocket updates.

**Architecture**

```
Browser Dashboard (React + Vite)
        |  REST + WebSocket
        v
FastAPI Backend
  |       |        |
  |       |        +--> MQTT (Mosquitto) -> Signal hardware / simulator
  |       +--> Redis (state cache)
  +--> PostgreSQL (TimescaleDB for time-series)
  +--> ML pipeline (YOLOv8) for density detection
```

**Repository Structure**
- `backend/` FastAPI app, services, and database migrations
- `frontend/` React + Vite dashboard
- `ml/` YOLOv8 video processing utilities
- `mosquitto/` MQTT broker configuration
- `docker-compose.yml` Full local stack

**Prerequisites**
- Python 3.11+
- Node.js 18+
- Docker 24+ with Compose v2+

**Quick Start (Local Development)**
1. Copy environment file and adjust as needed.
```bash
cp .env.example .env
```
2. Start infrastructure services.
```bash
docker compose up -d postgres redis mosquitto
```
3. Install backend dependencies and run migrations.
```bash
cd backend
pip install -r requirements.txt
alembic upgrade head
cd ..
```
4. Start the backend API.
```bash
cd backend
uvicorn app.main:app --reload --host 0.0.0.0 --port 8000
```
5. Start the frontend.
```bash
cd frontend
npm install
npm run dev
```
6. Open the dashboard at `http://localhost:5173`.

**Full Docker Stack (Local)**
Bring up everything in one command.
```bash
docker compose up -d --build
```
Services:
- Dashboard: `http://localhost:5173`
- API: `http://localhost:8000`
- API docs: `http://localhost:8000/docs`
- MQTT: `localhost:1883`
- MQTT WebSocket: `localhost:9001`

**Environment Variables**
The backend and frontend are configured via `.env`.

Application
- `APP_ENV` Environment name, e.g. `development` or `production`
- `SECRET_KEY` Secret key for auth and signing
- `DEBUG` Enable debug logging

Database
- `DATABASE_URL` SQLAlchemy URL, example: `postgresql+asyncpg://user:pass@host:5432/traffic_db`

Redis
- `REDIS_URL` Redis connection URL, example: `redis://:password@host:6379/0`

MQTT
- `MQTT_BROKER_HOST`
- `MQTT_BROKER_PORT`
- `MQTT_USERNAME`
- `MQTT_PASSWORD`
- `MQTT_CLIENT_ID`

Frontend
- `VITE_API_BASE_URL` Base URL for the REST API
- `VITE_WS_URL` WebSocket URL for live updates

ML / YOLOv8
- `YOLO_MODEL_PATH` Path to model file, e.g. `yolov8n.pt`
- `VEHICLE_CLASSES` Comma-separated class IDs, e.g. `2,3,5,7`
- `MAX_LANE_CAPACITY` Used to normalize density
- `FRAME_SKIP` Process every Nth frame

Signal Timing
- `MIN_GREEN_DURATION`
- `MAX_GREEN_DURATION`
- `DEFAULT_YELLOW_DURATION`
- `EMERGENCY_GREEN_DURATION`

CORS
- `ALLOWED_ORIGINS` Comma-separated list or JSON list of allowed origins

**API Overview**
Traffic
- `GET /api/traffic/intersections` List all intersections
- `GET /api/traffic/density` Latest density for all lanes
- `GET /api/traffic/density/history` Paginated density history
- `POST /api/traffic/video/process` Upload and process a video

Signals
- `GET /api/signals/all` All signal states
- `GET /api/signals/{id}` One intersection signal state
- `POST /api/signals/{id}/manual` Manual timing override

Emergency
- `POST /api/emergency/activate` Start a green corridor
- `POST /api/emergency/deactivate` Clear a corridor
- `GET /api/emergency/active` List active emergencies
- `POST /api/emergency/simulate` One-click test

**WebSocket Messages**
Connect to `/ws` for live updates.
- `init` Initial state snapshot
- `density_update` Per-intersection density update
- `signal_update` Live signal changes
- `emergency_alert` Emergency corridor active
- `emergency_clear` Emergency corridor cleared
- `ping` Heartbeat

**ML Pipeline**
Run the detector directly.
```bash
python ml/video_processor.py --video ml/test_videos/sample.mp4
```
Post results to the API.
```bash
python ml/video_processor.py --video ml/test_videos/sample.mp4 --post-api
```
Disable display.
```bash
python ml/video_processor.py --video ml/test_videos/sample.mp4 --no-display
```

**Demo Script**
The demo script runs an end-to-end flow against local services.
```bash
python demo.py ml/test_videos/sample.mp4
```

**Deployment**

Frontend on Vercel
1. Set the project root to `frontend/`.
2. Build command: `npm run build`.
3. Output directory: `dist`.
4. Add environment variables `VITE_API_BASE_URL=https://<your-backend-domain>` and `VITE_WS_URL=wss://<your-backend-domain>/ws`.

Backend on Render
1. Deploy a Web Service from `backend/`.
2. Build command: `pip install -r requirements.txt`.
3. Start command:
   `uvicorn app.main:app --host 0.0.0.0 --port $PORT`
4. Set environment variables from `.env`.
5. Provide production services: PostgreSQL (TimescaleDB if you want hypertables), Redis, and an MQTT broker.

If your database does not support the TimescaleDB extension, remove or guard the `create_hypertable` calls in the Alembic migration.

**Production Hardening**
- Set `DEBUG=false`.
- Use a strong `SECRET_KEY`.
- Lock CORS down to your Vercel domain in `ALLOWED_ORIGINS`.
- Use TLS (HTTPS/WSS) for frontend and WebSocket connections.

**Testing**
```bash
cd backend
pytest
```
