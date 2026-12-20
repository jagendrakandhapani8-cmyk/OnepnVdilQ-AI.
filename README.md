# OpenVidIQ AI

A free-first, open-source YouTube creator research workspace. Includes a responsive Next.js PWA, FastAPI backend, hybrid OpenAI-compatible AI routing, AI ideation/SEO tools, keyword-structure scoring, YouTube video research and public channel lookup.

## Features

- **AI ideas:** generate original video concepts, viewer promises and opening hooks.
- **SEO studio:** title options, description, tags and hashtags.
- **Keyword score:** transparent heuristic only; it is not YouTube search volume, competition or ranking probability.
- **YouTube research:** official YouTube Data API search results with public views, likes, comments and duration when available.
- **Channel lookup:** public channel statistics; hidden subscriber counts are not exposed.
- **Hybrid routing:** ordered OpenAI-compatible providers such as OmniRoute and Ollama. The API tries the next configured provider when one fails.
- **PWA:** responsive web app installable from a supported mobile browser over HTTPS.

## Local development

### Backend

```bash
cd backend
python -m venv .venv
# Linux/macOS: source .venv/bin/activate
# Windows: .venv\\Scripts\\activate
pip install -r requirements.txt
cp .env.example .env
uvicorn app.main:app --reload --host 0.0.0.0 --port 8000
```

### Frontend (second terminal)

```bash
cd frontend
npm install
cp .env.example .env.local
npm run dev
```

Open `http://localhost:3000`. API docs are at `http://localhost:8000/docs`.

## Configure hybrid AI routing

Edit `backend/.env`. `AI_PROVIDERS` is a JSON array ordered by preference. The sample uses OmniRoute first and a local Ollama fallback (disabled until enabled). Set `OMNIROUTE_API_KEY` only if your OmniRoute endpoint requires it. Never place provider credentials in frontend environment variables or commit `.env` files.

Example provider object:

```json
{"name":"omniroute","base_url":"http://127.0.0.1:4000/v1","api_key_env":"OMNIROUTE_API_KEY","model":"your-model-id","enabled":true}
```

When running the API in Docker, `127.0.0.1` refers to the API container, not the Android host. Use a reachable host/LAN address or a shared Docker network service name. The router does not bypass provider authentication, quotas, usage limits or terms. Free model availability varies.

## YouTube data

Set `YOUTUBE_API_KEY` in `backend/.env` to enable video research and channel lookup. The API uses the official YouTube Data API v3 and is subject to Google's quota and terms. Without the key, AI ideation, SEO and the heuristic score still work. Public data is not equivalent to private YouTube Studio analytics.

## Android / iOS

Deploy the frontend over HTTPS, open it in Chrome on Android or Safari on iOS, then choose the browser's install/add-to-home-screen action. This is a PWA, not a Play Store or App Store native app.

## Deployment and launch status

This repository is an upgraded MVP foundation, **not yet a production-ready public SaaS**. Before opening public sign-ups, add identity/authentication, per-user quotas, distributed rate limiting, persistent storage, abuse controls, privacy policy, terms, monitoring, and provider cost controls. The current API has no user accounts and no per-user billing/quota enforcement. Deploy behind HTTPS and set `CORS_ORIGINS` to the exact frontend origin(s).

## API endpoints

| Method | Path | Purpose |
|---|---|---|
| GET | `/health` | API and configured-feature status |
| GET | `/api/providers` | Configured AI route names/models |
| POST | `/api/ideas` | AI video ideas |
| POST | `/api/seo` | AI SEO starter pack |
| POST | `/api/keyword-score` | Heuristic keyword structure score |
| POST | `/api/ai/generate` | General AI generation |
| GET | `/api/youtube/search?q=...` | Video research and public metrics |
| GET | `/api/youtube/channel?q=...` | Public channel lookup |


## Android / iPhone LAN setup

1. Start the backend on a computer or server reachable from the phone. Bind it to `0.0.0.0` (for example, `uvicorn app.main:app --host 0.0.0.0 --port 8000` from the backend directory).
2. Start the frontend and open it on the phone using the frontend host's LAN address.
3. In **Backend connection**, enter the backend host address, such as `http://192.168.1.10:8000`, then select **Save & test**. The phone and server must be on a network that permits device-to-device connections.
4. For LAN use, set `CORS_ORIGINS` in `backend/.env` to the exact frontend origin(s), comma-separated (the example uses `http://192.168.1.10:3000` as a placeholder). For public deployment, use HTTPS and restrict `CORS_ORIGINS` to the actual frontend origin rather than leaving a wildcard.

The browser UI cannot start the backend process on the phone. This project is a development MVP, not a production multi-user service.


## Provider configuration notes

- Put provider credentials only in `backend/.env`; never put them in the browser or commit the file.
- The example OmniRoute endpoint is a placeholder. It works only if the backend container/process can reach the OmniRoute host and the selected model is supported by that router. Verify `/health` and then run a real generation request.
- The keyword score is a transparent heuristic, not real YouTube search volume, competition, or ranking probability.
- YouTube search and channel lookup remain disabled until a valid YouTube Data API v3 key is configured.


## Wan 2.2 video generation (optional)

The app includes an optional Wan 2.2 Studio panel and backend proxy endpoints:

- `GET /api/wan22/status` reports whether an inference adapter URL is configured.
- `POST /api/wan22/generate` forwards `{prompt, mode, model, resolution, image_url?}` to the adapter's `/generate` endpoint.
- Configure `WAN22_API_URL` and optional `WAN22_API_KEY` in `backend/.env`. Keep both blank to leave generation disabled.

**Important:** the official Wan 2.2 repository is model/inference source code, not a hosted API. You must separately deploy a compatible HTTP adapter on a GPU machine and download the model weights. The integration uses TI2V-5B as the default model selection. The official model supports text-to-video and image-to-video at 720p/24fps; its published reference setup targets a powerful GPU such as an RTX 4090. This is not suitable for direct execution on a typical Android phone. See the [official Wan 2.2 repository](https://github.com/Wan-Video/Wan2.2) and [TI2V-5B model card](https://huggingface.co/Wan-AI/Wan2.2-TI2V-5B).

The `/generate` payload contract is an adapter interface, not an endpoint provided by the official Wan repository. Implement or deploy a small service that translates this JSON request into the official `generate.py` inference call and returns a JSON result (for example a job ID and output URL). Do not expose the adapter publicly without authentication.

No GPU provider, paid API, model download, or cloud deployment is automatically activated by this project.
