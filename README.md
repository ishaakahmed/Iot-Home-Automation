# HomeSense — IoT Home Automation

`App (Expo) → FastAPI → Mosquitto → ESP32 → relay`. Acks, telemetry and online/offline flow back and reach the app over WebSocket.

## Run (dev)
```bash
# Mosquitto + MySQL running, then:
cd backend && python -m venv .venv && . .venv/bin/activate && pip install -r requirements.txt
cp .env.example .env   # set values
uvicorn app.main:app --host 0.0.0.0 --port 8000

# No hardware yet? Simulated ESP32s (same protocol as real firmware):
python simulator/esp32_sim.py sim-light:light sim-fan:fan sim-temp:climate sim-door:door

# App (set EXPO_PUBLIC_API_URL in mobile/.env: emulator http://10.0.2.2:8000/api, phone http://<PC-LAN-IP>:8000/api)
cd mobile && npm install && npx expo start --android
```
In the app: **Add device** with the same ID as the simulator (e.g. `sim-light`) → it goes online instantly.

## Tests
`backend/.venv/bin/python backend/tests/e2e.py` (needs API + MQTT + MySQL up; use `COMMAND_TIMEOUT_S=3 OFFLINE_AFTER_S=8` for the API). 27 checks.

## Real hardware
Flash `firmware/esp32_node/esp32_node.ino` with the device's ID from the app. Mosquitto ACL (`infra/acl`) restricts each ESP32 to its own `sh/d/<uid>/…` topics (client-id must equal the uid).

## Push notifications (FCM)
Create a Firebase project → add Android app `com.homesense.app` → put `google-services.json` in `mobile/` and the service-account JSON path in `FIREBASE_CREDENTIALS`. Needs a dev build (`npx expo run:android` / EAS), not Expo Go. In-app alerts work without it.

## Before exposing to the internet
Set a strong `JWT_SECRET`, change all default passwords, serve the API over HTTPS (Caddy/nginx), enable TLS on Mosquitto (8883). The phone never talks to MQTT or holds broker credentials.
