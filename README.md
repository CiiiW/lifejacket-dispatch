<div align="center">

# 🛟 LifeJacket

**Multimodal agents and drones for wildlife rescue**

Charlotte Zhang · Cindy Wang · Yuta Kobayashi<br>
MS in Applied Data Science Capstone · University of Chicago · 2026

[Architecture](#architecture) · [Run it](#run-it) · [Components](#components) · [Results](#results) · [Code map](#code-map)

</div>

---

Someone who finds an animal in trouble sends a photo and a location. A chain of multimodal agents identifies the species, records the animal's condition, cross-checks the record against the photo and writes a structured report, while deterministic rules score urgency. A coordinator reviews the case in a rescue console and chooses to **ignore** it, **dispatch a team or volunteers**, or **dispatch a drone**. Drones monitor reported cases today; patrolling past rescue sites for unreported animals is the next step.

**Models perceive, code decides, humans approve.** Nothing dispatches or flies on a model's say-so.

> Research prototype, not a deployed emergency service. Demo cases are fictional.

## Architecture

<img src="docs/images/architecture.png" alt="LifeJacket architecture: public app with eight steps from photo to report, rescue console where an organization ignores, dispatches a team or dispatches a drone, and drone patrol and monitoring missions" width="100%">

| Part | What it does | Code |
|---|---|---|
| **01 Public app** | Eight steps from a photo to a structured report | [`clients/reporter_app/`](clients/reporter_app/) · [`services/pipeline.py`](backend/lifejacket/services/pipeline.py) |
| **02 Rescue console** | Incident map, ranked responders, the coordinator's decision | [`clients/responder_console/`](clients/responder_console/) · [`dispatch/`](backend/lifejacket/dispatch/) |
| **03 Drones** | Monitor a reported case; patrol past rescue sites | [`drones/`](backend/lifejacket/drones/) · [`research/aerial_detector/`](research/aerial_detector/) |

## Run it

Needs **Git** and **Node.js 24.3+**.

**Try the app and console now (no credentials):**

```bash
git clone https://github.com/CiiiW/lifejacket-dispatch.git && cd lifejacket-dispatch
npm ci && npm run setup:demos
npm run demo:network
```

Open **<http://127.0.0.1:8082>** for two fictional-data fixtures:
- **Reporter app:** *Start with completed fictional draft* → prepare report → any invented phone number → code `123456`.
- **Rescue console:** *Fictional California Center* → open its case → confirm response updates. Switch to *NOAA* for the read-only agency view.

Drone request demo: `npm run demo:drone-requests`, then open **<http://127.0.0.1:8084>** and pick *Bear report · approximate location*. More in [`docs/teammate_setup.md`](docs/teammate_setup.md).

<details>
<summary><strong>Full stack with live Gemini calls</strong></summary>

Needs Python 3.11+ and [Application Default Credentials](https://cloud.google.com/docs/authentication/provide-credentials-adc) with Vertex AI access.

```bash
make setup PYTHON=python3.11           # backend venv + dependencies
gcloud auth application-default login
make run                               # API on http://localhost:8000
make seed && make demo                 # 33 rescue centres + demo incidents

cd clients/responder_console && npm ci
EXPO_PUBLIC_NETWORK_MODE=false npx expo start --web --port 19006   # Triage → Incident → Decide

cd clients/reporter_app && npm ci
npx expo start --web --port 19007
```

- On a phone, set `EXPO_PUBLIC_API_URL=http://<your-LAN-IP>:8000`.
- Phone-verified reporting and real staff sign-in need Firebase/SMS setup: [`reporter_phone.md`](docs/reporter_phone.md), [`network_console.md`](docs/network_console.md).
- The model is set by `LLM_MODEL` (default `gemini-2.5-flash`) in `.env` ([`.env.example`](.env.example)); make sure it is still served on Vertex AI.
- `make test` runs the backend tests offline. `python scripts/run_connected_scenario.py --with-drone` walks one case through the real API routes ([guide](docs/connected_drone_scenario.md)).

</details>

## Components

### 1. Public app

Numbers match the diagram. 🤖 = multimodal agent (Gemini via Vertex AI, JSON-schema output). Prompts are Markdown in [`prompts/`](prompts/), with shared safety rules in [`system_principles.md`](prompts/system_principles.md).

| # | Step | What it does | Code |
|:-:|---|---|---|
| 1 | Report | Photo, exact map pin, tap the animal in frame | [`detection.py`](backend/lifejacket/agents/detection.py) |
| 2 | Context | Tide, weather, waves and place name from four free APIs (NOAA, Open-Meteo ×2, Nominatim) | [`context/`](backend/lifejacket/context/) |
| 3 | Identify 🤖 | Up to 4 candidate species, up to 5 questions; stops at 90% pooled confidence | [`identification.py`](backend/lifejacket/agents/identification.py) · [`taxonomy.py`](backend/lifejacket/taxonomy.py) |
| 4 | Assess 🤖 | Records condition and hazards, up to 5 questions; never sets urgency | [`assessment.py`](backend/lifejacket/agents/assessment.py) |
| 5 | Cross-check 🤖 | Flags contradictions with the photo, up to 2 follow-ups | [`validation.py`](backend/lifejacket/agents/validation.py) |
| 6 | Severity | Weighted rubric, **no model** | [`severity.py`](backend/lifejacket/dispatch/severity.py) · [`scoring.json`](config/scoring.json) |
| 7 | Write report 🤖 | Summary for rescue organizations; every claim must trace to the data | [`report.py`](backend/lifejacket/agents/report.py) |
| 8 | Guardrail 🤖 | Flags invented claims and unsafe advice; a flagged report is held for a person | [`guardrail.py`](backend/lifejacket/agents/guardrail.py) |

The model is kept honest by one job per agent, agents checking each other, bounded question loops, and enforced output schemas ([`llm/client.py`](backend/lifejacket/llm/client.py)).

### 2. Rescue console

<div align="center">
<img src="docs/evidence/network_console_fixture.png" width="720" alt="Rescue console fixture with fictional cases">
</div>

- **Triage map and incident card:** urgency-colored pins, species, hazards, live tide and weather ([`TriageMap.web.tsx`](clients/responder_console/src/components/TriageMap.web.tsx), [`IncidentDetailScreen.tsx`](clients/responder_console/src/screens/IncidentDetailScreen.tsx))
- **Ranked responders** by distance and capability ([`matching.py`](backend/lifejacket/dispatch/matching.py)) and **reporter messaging** ([`reporter_thread.py`](backend/lifejacket/api/routes/reporter_thread.py))
- **Decision:** ignore, dispatch a team, send volunteers ([`volunteers.py`](backend/lifejacket/services/volunteers.py)), or dispatch a drone ([`DecisionPanel.tsx`](clients/responder_console/src/components/DecisionPanel.tsx), [`coordinator_decisions.md`](docs/coordinator_decisions.md))
- **Multi-organization access** across centers and agencies: [`network_case_access.md`](docs/network_case_access.md)

<details>
<summary><strong>Severity rules (no model)</strong></summary>

Assess answers yes/no questions; code turns them into a level and lists every rule that fired.

- **Automatic Critical:** entanglement, bleeding wound, breathing trouble, unresponsive animal, or a whale or dolphin that can't move.
- **Points:** breathing trouble 1.5 · injury 1.4 · bleeding 1.4 · wound 1.3 · can't move 1.2 · abnormal posture 0.9 · swelling 0.7 · near people 0.6 · near dogs 0.5.
- **Weather and tide** add at most 0.5 or bump Monitor to Respond; they never make a case Critical alone.
- **Levels:** Critical 6.5+ · Respond 3.0+ · Monitor 1.0+ · Guidance below 1.0. Unknowns add no points.

Weights are starting values chosen by the team and not yet calibrated against expert triage.

</details>

### 3. Drones

| | **Monitor** (built) | **Patrol** (next step) |
|---|---|---|
| Trigger | A reported case in the console | Schedule plus [historical hotspots](docs/historical_strandings.md) |
| Flight | Fly to the reported spot and sweep it | Fixed waypoint route in Litchi |
| Models | DroneMegaDetector + YOLO-World | DroneMegaDetector fine-tuned for target species |
| Output | Video and frames for review | New cases for review |

DJI Mini 2 with Litchi. A coordinator approves every flight and reviews every result.

- **Detectors:** we compared four models. DroneMegaDetector found 10/14 small seals; YOLO-World found 23/30 people and 5/6 vehicles. We pair them: [report](research/aerial_detector/REPORT.md) · [reproduce](research/aerial_detector/REPRODUCING.md).
- **Fine-tuning pipeline** (frames → labels → split by video → fine-tune with replay): [`finetune.py`](research/aerial_detector/finetune.py), [`dataset.py`](research/aerial_detector/dataset.py).
- **Frame selection:** free code filters, the model only describes, code picks up to 5 frames per clip: [`frame_select.py`](backend/lifejacket/drones/frame_select.py).
- **Planning and simulation:** survey planner ([`planner.py`](backend/lifejacket/drones/planner.py)) and ArduPilot simulation: [`sitl.md`](docs/sitl.md). Live video workflow: [`drone_live_workflow.md`](docs/drone_live_workflow.md).

## Results

| Evidence | Result |
|---|---|
| [Identification](research/identification_eval/) (102 photos, photo + location, no follow-ups) | Animal group **96%**, species **70%** |
| [Confidence vs accuracy](archive/vision_round1_testing/) (4,800 calls) | Right 85% of the time at 90–100% confidence, 43% at 80–89%: a signal, not a probability |
| [Detector comparison](research/aerial_detector/REPORT.md) | DMD 10/14 seals; YOLO-World 23/30 people (small test sets) |
| [Staged plush clip](docs/mini2_demo.md) | Plush, person and vehicle found together in 9 of 120 frames |
| [ArduPilot simulation](docs/sitl.md) | 1.18 m max route deviation over 280 samples |

**Not shown yet:** response-time or survival gains, expert-validated injury assessment, a flight-log-confirmed Litchi waypoint flight, fine-tuned detectors on real species, calibrated confidence or severity weights, or a partner field trial.

## Code map

```
clients/reporter_app/       public app (Expo, TypeScript)
clients/responder_console/  rescue console (Expo, web)
backend/lifejacket/         agents/ dispatch/ context/ services/ drones/ api/
prompts/  config/           agent prompts, tunable numbers
research/  archive/         evaluations and detector comparison
docs/  scripts/             design notes, demo launchers
```

Start with [`services/pipeline.py`](backend/lifejacket/services/pipeline.py) and the [backend tour](docs/backend_tour.md). Design history: [`PROJECT_NOTES.md`](PROJECT_NOTES.md).

**Stack:** Python · FastAPI · SQLite · Gemini on Vertex AI · Expo/React Native · MapLibre · DroneMegaDetector, YOLO-World · DJI Mini 2 · Litchi · ArduPilot SITL · MediaMTX
