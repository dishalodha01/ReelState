# ReelEstate — Real-Estate Tour-Video Pipeline

Turn a single **Zillow listing URL** into a planned, per-shot **property-tour video**.

The pipeline scrapes a Zillow listing, downloads its HD photos, classifies every photo
by room/area with a **local Ollama vision model** (`qwen2.5vl`), loads everything into
**PostgreSQL**, and builds a **tour plan** — the best photo per room in a natural walk-
through order, each with a cinematic **video-generation prompt** — for your chosen
duration, quality, aspect ratio, and template. Finished video clips are recorded back
via a **webhook** from the external video generator.

Everything for a property is keyed by its Zillow **zpid** and saved under
`output/<zpid>/`.

> **Full technical reference:** see [`DETAILED_DOCUMENTATION.md`](DETAILED_DOCUMENTATION.md).
> Other `*.md` files in this folder are older and may be stale.

---

## Files

```
coding/
├── api.py            # FastAPI HTTP service (10 endpoints) — the main way to use it
├── realestate.py     # pipeline + shared logic/constants (scrape→download→classify→plan)
├── db.py             # PostgreSQL layer (schema + all reads/writes)
├── build_db.py       # bulk-load existing output/ folders into PostgreSQL
├── .env              # secrets + settings (NOT committed)
├── pipeline.log      # full run log (everything; file only)
└── output/<zpid>/    # one folder per property (images, labels, metadata, …)
```

Only these four Python files exist. Classification runs **locally on Ollama** — no cloud
AI key is required.

---

## Setup

**1. Dependencies**
```bash
pip install apify-client requests python-dotenv psycopg2-binary pillow fastapi "uvicorn[standard]"
```

**2. Services**
- A running **PostgreSQL** (tables auto-create on first write).
- A reachable **Ollama** server with the vision model: `ollama pull qwen2.5vl:7b`.

**3. `.env`** (in this folder)
```ini
APIFY_TOKEN=your_apify_token            # scraping

PG_HOST=localhost
PG_PORT=5432
PG_DB=realestate
PG_USER=postgres
PG_PASSWORD=your_postgres_password

OLLAMA_URL=http://192.168.0.146:11434   # optional (default shown)
OLLAMA_MODEL=qwen2.5vl:7b               # optional (default shown)

VIDEO_MODEL=veo-3.0-generate-001        # optional; shown in GET /models
VIDEO_MODELS=veo-3.0-generate-001       # optional; comma-separated list

API_KEY=                                # optional; if set, protected endpoints need X-API-Key
```

---

## API quickstart

Start the server:
```bash
uvicorn api:app --host 0.0.0.0 --port 8000
```
Open the interactive docs (Swagger UI): **http://localhost:8000/docs**

### Endpoints

| Method & path | Auth | What it does |
|---|---|---|
| `GET /health` | open | service + Ollama/Apify readiness |
| `GET /models` | open | models used for classification & video generation |
| `GET /admin/config` | key | current prompts + labels |
| `PUT /admin/config` | key | change the classify/video prompts + labels at runtime |
| `POST /scrape` | key | scrape + download + classify one URL (synchronous) |
| `POST /tour-plan` | key | build the tour plan for chosen options |
| `POST /process` | key | run the whole pipeline in the background → `job_id` |
| `GET /status/{job_id}` | key | live progress of a `/process` job |
| `POST /webhook/subscribe` | open | register a callback_url to be notified with video results |
| `POST /webhook/result` | open | receive a finished clip; store it + push to subscribers |

*"key"* = protected only when `API_KEY` is set in `.env`; otherwise the `x-api-key`
field is optional — leave it blank.

### Typical flow (background + live status)

```bash
# 1) Start the whole pipeline in the background — returns a job_id immediately
curl -X POST "http://localhost:8000/process?duration=30s&quality=1080p&aspect_ratio=16:9&template=video%20only" \
     -H "Content-Type: application/json" \
     -d '{"url":"https://www.zillow.com/homedetails/.../16915465_zpid/","force":true}'
# -> {"job_id":"e7e0b2b6f1ed","status":"processing","status_url":"GET /status/e7e0b2b6f1ed", ...}

# 2) Poll progress (steps: scrape → download → classify → plan; percent, ETA)
curl "http://localhost:8000/status/e7e0b2b6f1ed"
# -> {"status":"processing","percent":72,"current_step":"classify",
#     "steps":[...],"elapsed_seconds":410.2,"eta_seconds":150.0, ...}
# When done: status "completed" and result.tour_plan holds the full plan.
```

### Two-step flow (scrape, then plan)

```bash
# 1) Scrape + classify (cached instantly on repeat unless force:true)
curl -X POST "http://localhost:8000/scrape" -H "Content-Type: application/json" \
     -d '{"url":"https://www.zillow.com/homedetails/.../16915465_zpid/"}'
# -> {"id":"16915465","images":[ ...classified photos with url/size/dimensions... ], ...}

# 2) Build the plan for that id (duration/quality/aspect_ratio/template are dropdowns)
curl -X POST "http://localhost:8000/tour-plan?duration=15s&quality=4k&aspect_ratio=9:16&template=video%20%2B%20audio" \
     -H "Content-Type: application/json" -d '{"id":"16915465"}'
# -> {"resolution":"2160x3840","shot_count":5,"shots":[{order,image,label,video_prompt, +image details}], ...}
```

### Options (dropdowns in `/docs`)

| Option | Values |
|---|---|
| `duration` | `15s` · `30s` · `60s` · `full` |
| `quality` | `720p` · `1080p` · `4k` |
| `aspect_ratio` | `16:9` · `9:16` · `1:1` · `4:5` · `4:3` |
| `template` | `video only` · `video + audio` · `video + audio + caption` · `video + audio + caption + avatar` |

Resolution is derived from aspect ratio + quality (e.g. `16:9`+`1080p` → `1920x1080`,
`9:16`+`4k` → `2160x3840`). In a URL, the `+` in template values must be percent-encoded
(`%2B`) — Swagger's "Try it out" handles this for you.

### Video-generation webhook (subscribe + push)

Register a callback URL to be notified with the full result when a clip finishes. Scope
it to one shot (`job_id`), a whole property (`zpid`), or neither (every result):
```bash
curl -X POST "http://localhost:8000/webhook/subscribe" -H "Content-Type: application/json" \
     -d '{"callback_url":"https://your-app.example.com/hooks/video","zpid":"16915465"}'
# -> {"subscribed":true,"subscription_id":1, ...}
```
When the external generator finishes a clip it delivers it to the receiver, which stores it
and **pushes the full output to every matching subscriber's callback_url**:
```bash
curl -X POST "http://localhost:8000/webhook/result" -H "Content-Type: application/json" \
     -d '{"job_id":"16915465-007","status":"completed","video_url":"https://cdn/clip.mp4"}'
# -> {"received":true,"stored":true,"subscribers_notified":1, ...}
```
`job_id` is the per-shot id (`<zpid>-<image_stem>`). The clip URL + status are recorded on
that shot's `video_generation` row (its prompt/image are preserved).

### Runtime-editable prompts & labels

```bash
# See current prompts + labels
curl "http://localhost:8000/admin/config"
# Change the video prompt (use <<ROOM>> / <<DESCRIPTION>>) and add a label
curl -X PUT "http://localhost:8000/admin/config" -H "Content-Type: application/json" \
     -d '{"video_prompt":"Slow push-in through the <<ROOM>>. Visible: <<DESCRIPTION>>.","add_labels":["wine room"]}'
# Revert to defaults
curl -X PUT "http://localhost:8000/admin/config" -H "Content-Type: application/json" -d '{"reset":["video_prompt","labels"]}'
```
Classification uses `<<LABELS>>`. Changes take effect on the next classify/plan run.

### Errors

Every error returns `{"detail":"<reason>"}` and the docs show a single **Error** response
per endpoint. Examples: bad dropdown value → `422` listing allowed values; missing
`id`/`url` → `400`; unknown `job_id` → `404`; unexpected → `500`.

---

## Command-line usage (alternative to the API)

```bash
# Full pipeline for a URL (prompts for duration/quality/aspect/template)
python realestate.py "https://www.zillow.com/homedetails/.../16915465_zpid/"

# Video-plan only for an already-classified property (no re-scrape)
python realestate.py --plan 16915465

# (Re)load existing output/ folders into PostgreSQL
python build_db.py            # only new ones
python build_db.py --force    # reload everything
```
The CLI additionally writes `tour_plan.txt` and `video_plan.json` to the property folder.
The API returns the plan as JSON and saves it to the DB (it does not write those files).

---

## What gets produced

**On disk** — `output/<zpid>/`: `images/` (HD photos), `labels.json` (classification),
`metadata.json`, `image_sources.json` (photo→source-URL), `tie_break_grids/`, and (CLI
only) `tour_plan.txt` + `video_plan.json`.

**In PostgreSQL** — `properties`, `photos`, `photo_labels` (classification) and
`video_generation` + `video_generation_jobs` (the per-shot video jobs, prompts, and the
clip URLs the webhook fills in).

Inspect a property's video jobs:
```sql
SELECT g.image, g.status, g.video_clip, j.duration_seconds, j.resolution, j.template
FROM video_generation g
JOIN video_generation_jobs j ON g.job_id = j.id
WHERE j.zpid = '16915465'
ORDER BY g.image;
```

---

## How it works (one paragraph)

`realestate.py` holds the shared logic; both the CLI (`python realestate.py`) and the API
(`uvicorn api:app`) call the same functions, so results match. A run scrapes the listing
(Apify), downloads HD photos, classifies each with Ollama (room labels + a factual
description), saves to PostgreSQL, then selects the best photo per room in tour order
(resolving confidence ties with a vision-model grid), writes a cinematic video prompt per
shot plus a global negative prompt, computes the output resolution, and records each shot
as a video-generation job. Video generation itself happens externally; finished clips are
delivered to `/webhook/result`, which stores them and pushes the full output to any
callback URLs registered via `/webhook/subscribe`. Full detail:
[`DETAILED_DOCUMENTATION.md`](DETAILED_DOCUMENTATION.md).
