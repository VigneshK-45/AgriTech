# AgriTech — Smart Farming Dashboard

AgriTech is a full-stack web application to monitor plant health in real-time, control automated sprinklers/pesticide sprayers, visualize historical data, and provide pesticide recommendations. It integrates camera image analysis, sensor streams (MQTT/WebSocket), a disease library (seeded + Wikipedia fetch), and a "smart bot" AI assistant that answers farmers' questions simply and accurately.

This repository contains:
- backend/ — Node.js + Express API, Socket.IO, MQTT integration, MongoDB models
- frontend/ — React + Tailwind UI, charts, live feed, heatmap overlay
- image_service/ — Python FastAPI image analysis microservice (placeholder for model)
- scripts/wiki_fetch.py — script to fetch plant/disease data from Wikipedia (MediaWiki API) to seed disease library
- seed/diseases_seed.json — initial disease entries

Important notes
- This is a production-ready scaffold with clear extension points (replace image analyzer with a trained model; supply OpenAI or local LLM API key for smart bot).
- For "all plant diseases", use the wiki_fetch.py to gradually import and validate data from Wikipedia. It's infeasible to bundle every disease in one commit; fetch and validate progressively.
- The "smart bot" is prepared to answer using OpenAI (or any LLM) with a response-simplification prompt. Add your API key to .env.

Quickstart (dev)
1. Install prerequisites:
   - Node 18+, npm/yarn
   - Python 3.10+
   - MongoDB (local or Atlas)
2. Copy .env.example → .env and fill values:
   - MONGODB_URI, JWT_SECRET, OPENAI_API_KEY (optional), MQTT_BROKER, IMAGE_SERVICE_URL
3. Start backend:
   cd backend
   npm install
   npm run dev
4. Start frontend:
   cd frontend
   npm install
   npm run dev
5. Start image analyzer (optional placeholder):
   cd image_service
   pip install -r requirements.txt
   uvicorn app:app --host 0.0.0.0 --port 8001 --reload
6. Seed diseases (optional):
   python3 scripts/wiki_fetch.py --out seed/diseases_seed.json --limit 100
   Then import to DB using the API endpoint or a mongoimport script (see /backend/seed/README).

Production notes
- Use HTTPS and enable CORS properly.
- Run behind a reverse proxy (NGINX) and use process manager (PM2, systemd) or containers.
- For image analysis, deploy GPU-backed image_service and connect via IMAGE_SERVICE_URL.
- For real-time sensor streams, use a reliable MQTT broker and ensure TLS.

Core features implemented
- Dashboard with quick health status, sensors, last spray
- Plant monitor: upload images and view returned infection %, heatmaps (placeholder)
- Sprinkler control API (toggle/manual/thresholds)
- Analytics placeholders: Chart.js integration
- Disease library model and UI viewer
- Smart Bot API wrapper that simplifies answers and identifies as "Smart Bot"
- Data models for sensors, plants, analyses, pesticide usage

Security & best practices
- JWT auth scaffold included.
- Input sanitization points marked.
- Rate limiting and file-upload size limits recommended in production.

Contact / Maintainer
Repo owner: @VigneshK-45
