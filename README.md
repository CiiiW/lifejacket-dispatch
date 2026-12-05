<div align="center">

# 🛟 LifeJacket

**Multimodal agents and drones for wildlife rescue**

Charlotte Zhang · Cindy Wang · Yuta Kobayashi<br>
MS in Applied Data Science Capstone · University of Chicago · 2026

[Motivation](#1--project-motivation) · [Architecture](#architecture) · [Run it](#run-it) · [Components](#components) · [Results](#results) · [Code map](#code-map) · [Walkthrough](#detailed-project-walkthrough)

</div>

---

## 1. 🌊 Project Motivation

*We injure and strand countless animals, so we owe them the best rescue system we can build.*

### Meet Seldovia

| When | What happened |
|---|---|
| **Oct 31, 2023** · Found alone | A resident of Seldovia, a small town on Alaska's Kenai Peninsula, saw a young sea otter circling the harbor docks and crying, with no mother in sight |
| **Same day** · A trained responder made the call | Stephen Payton of the Seldovia Village Tribe had been trained by the Alaska SeaLife Center. He knew to call the center's 24-hour stranding hotline |
| **Two hours later** · Monitor first, then rescue | Protocol meant watching for two hours in case the mother returned, while an adult male otter approached the pup. The rescuers then checked him: about three weeks old, dehydrated, malnourished and wounded |
| **Nov 29, 2023** · A new home | After round-the-clock care in Seward he was deemed non-releasable and moved to Shedd Aquarium in Chicago |

> Seldovia's rescuers knew exactly **what to look for, who to call and how to report**. Most finders don't: in the RSPCA's 2026 Kindness Index, 54% of people said they don't feel confident helping sick or injured wildlife.

*Sources: [Shedd Aquarium, Saving a sea otter: the story of Seldovia](https://www.sheddaquarium.org/stories/saving-a-sea-otter-the-story-of-seldovia) · [Shedd press release, December 2023](https://www.sheddaquarium.org/about-shedd/press-releases/rescued-northern-sea-otter-pup-2023) · [RSPCA Kindness Index, as reported June 2026](https://www.essexmagazine.co.uk/2026/06/more-than-half-of-people-dont-know-what-to-do-to-help-injured-wildlife/)*

### Seldovia is one of the lucky few

*"Most of the rescues we go to don't end as well … Seldovia is the first sea otter rescue I've led with this happy outcome."* — Stephen Payton, Seldovia Village Tribe, in Shedd's account

### Where the current system breaks down

Today a rescue begins with a phone call. That starts a chain of hand-offs where time and information are lost.

| ⏳ Time loss | 📞 Information loss | 🧰 Scarce resources |
|---|---|---|
| Finders must first work out who to call and what to say. Rescue organizations then relay the details to dispatch teams and coordinate volunteers | Finders often don't know the species or what to report. The scene is described by phone, so key details such as the exact location get lost | Most organizations are underfunded, and **94% of wildlife rehabilitation programs rely on volunteers** ([IWRC, 2026](https://theiwrc.org/2026-wildlife-rehabilitator-survey/)). Help waits for a call, so animals in places people don't visit go unseen |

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

- To open the public app on a phone, see **Public app on your phone (Expo Go)** below.
- Phone-verified reporting and real staff sign-in need Firebase/SMS setup: [`reporter_phone.md`](docs/reporter_phone.md), [`network_console.md`](docs/network_console.md).
- The model is set by `LLM_MODEL` (default `gemini-2.5-flash`) in `.env` ([`.env.example`](.env.example)); make sure it is still served on Vertex AI.
- `make test` runs the backend tests offline. `python scripts/run_connected_scenario.py --with-drone` walks one case through the real API routes ([guide](docs/connected_drone_scenario.md)).

</details>

<details>
<summary><strong>Public app on your phone (Expo Go)</strong></summary>

Expo Go only displays the app. Your laptop serves it and runs the API, so first follow **Full stack with live Gemini calls** above through `make run`, which listens on your local network so the phone can reach it.

1. **Install Expo Go** on the phone. The project uses Expo SDK 58; if Expo Go says the project is incompatible, update Expo Go.
2. **Use the same Wi-Fi** on the phone and the laptop. Campus and public Wi-Fi often block phones from reaching laptops; a phone hotspot or a home network works.
3. **Point the app at your laptop:**

   ```bash
   cd clients/reporter_app && npm ci
   cp .env.example .env        # first time only
   ipconfig getifaddr en0      # your laptop's Wi-Fi address on macOS (Windows: ipconfig)
   ```

   In `clients/reporter_app/.env`, set `EXPO_PUBLIC_API_URL=http://<that-address>:8000`.
4. **Start it** with `npx expo start -c` in `clients/reporter_app`, then scan the QR code: with the Camera app on iPhone, or from inside Expo Go on Android. If Expo asks you to sign in, run `npx expo login` on the laptop and sign in to Expo Go on the phone.
5. **Allow camera, photos and location** when asked. On first launch the app asks for a phone number once. This path is not phone-verified, and the app shows a banner saying so ([details](docs/reporter_phone.md#native-app)).

Reports go to the API on your laptop, so they appear in the rescue console from the full-stack steps.

- `EXPO_PUBLIC_DEMO_MODE=true` in the same `.env` pins **Share location** to Jetty Beach, Moss Landing, so your real position stays off screen recordings.
- If the app hangs on "Starting your report", your laptop's address has probably changed, for example after switching networks. Check it again with `ipconfig getifaddr en0`, update `.env`, and restart with `npx expo start -c`.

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

---

## Detailed project walkthrough

<details>
<summary>Expand the detailed walkthrough, which follows our final presentation</summary>

This walkthrough follows our final presentation: an overview of LifeJacket, then the public app, the rescue console and the drones, with links to the code behind each part. Section 1, [Project Motivation](#1--project-motivation), is at the top of this README.

<div align="center">

# LifeJacket

### *Integrating AI-Powered Rescue Coordination and Drone Surveillance for Wildlife Protection*

Charlotte Zhang · Cindy Wang · Yuta Kobayashi

MS in Applied Data Science Capstone · University of Chicago · 2026

</div>

---

## Table of Contents

1. [🌊 Project Motivation](#1--project-motivation)
2. [🦭 Overview of LifeJacket](#2--overview-of-lifejacket)
3. [🧭 The Project](#3--the-project)
   - [3.1 Public App — a guided report from the person who found the animal](#31-public-app--a-guided-report-from-the-person-who-found-the-animal)
     - [3.1.1 Behind the app: eight steps from photo to report](#311-behind-the-app-eight-steps-from-photo-to-report)
     - [3.1.2 Live data shapes the decision](#312-live-data-shapes-the-decision)
     - [3.1.3 Keeping the model honest](#313-keeping-the-model-honest)
     - [3.1.4 How accurate is identification?](#314-how-accurate-is-identification)
     - [3.1.5 Can we trust the model's confidence?](#315-can-we-trust-the-models-confidence)
   - [3.2 Rescue Console — where rules score urgency and coordinators decide](#32-rescue-console--where-rules-score-urgency-and-coordinators-decide)
     - [3.2.1 Every incident on one map](#321-every-incident-on-one-map)
     - [3.2.2 Models perceive, code decides](#322-models-perceive-code-decides)
     - [3.2.3 The coordinator's four choices](#323-the-coordinators-four-choices)
     - [3.2.4 One case, shared across centers and agencies](#324-one-case-shared-across-centers-and-agencies)
   - [3.3 Drones — a look at places crews can't reach](#33-drones--a-look-at-places-crews-cant-reach)
     - [Monitor and Patrol](#monitor-and-patrol) · [Choosing the detectors](#choosing-the-detectors) · [Field footage at 57th Street Beach](#field-footage-at-57th-street-beach) · [From camera to reviewed evidence](#from-camera-to-reviewed-evidence)
   - [3.4 Architecture](#34-architecture)
4. [📊 Evaluation and Results](#4--evaluation-and-results)
5. [🌍 Why It Matters Beyond the Animals](#5--why-it-matters-beyond-the-animals)
6. [🚀 Future Work](#6--future-work)
7. [🛠️ Tools Used](#7-️-tools-used)
8. [⚡ Getting Started](#8--getting-started)

---

## 2. 🦭 Overview of LifeJacket

*LifeJacket aims to save more animals by making the wildlife rescue system more efficient, with people, AI and drones working together.*

| | How LifeJacket helps an animal in trouble |
|:---:|---|
| **1** | You find a baby sea otter alone on the beach |
| **2** | You take a photo and send it to LifeJacket with your location |
| **3** | Vision models and LLMs work out what animal it is and how hurt it is, and write a report for the rescuers |
| **4** | The report goes to the right rescue team's LifeJacket page. They choose: leave it, go help, or send a drone |
| **5** | A drone flies to the location to monitor the animal and scan the surrounding area |
| **6** | Drones can also patrol areas where animals have needed help before |

**1. The Public App** — Gives anyone the know-how Seldovia's rescuers had. An AI chatbot identifies the animal, asks only what the photo can't show, gives safety guidance while the reporter waits, and routes the report to the right organizations.

**2. The Rescue Console** — Coordinators analyze rather than extract. Every report arrives with weather, tide, daylight, exact location and directions already attached. Humans override anything the AI got wrong, and nothing is dispatched without approval.

**3. Drones** — A quick look at animals and places crews can't easily reach: **monitoring** a reported case now, and next, **patrolling** past rescue sites for animals nobody has reported.

> Together, these turn a scattered phone-and-notepad process into one structured case that any coordinator on duty can pick up.

---

## 3. 🧭 The Project

### 3.1 Public App — a guided report from the person who found the animal

*In Seldovia's rescue, his trained rescuers knew what to look for and how to report. The app gives that know-how to anyone who finds an animal in need.*

| | What the reporter does |
|:---:|---|
| **1** | **Photo + map pin.** A photo and an exact location replace the hardest part of the phone call — describing the animal and the place |
| **2** | **Tap the animal you mean.** If several animals are in frame, detection AI outlines each one and the reporter picks the one in trouble |
| **3** | **A few tap-to-choose questions.** The AI asks only what the photo can't show — at most five to identify the species, five to assess condition and two to resolve contradictions. Every question comes with answer buttons |
| **4** | **Safety guidance and a trackable case.** Keep your distance, don't handle the animal, keep people and dogs away, and follow the case through every status update. Rescue teams can message the reporter in the app |

```
Received  →  Accepted  →  En route  →  On scene  →  Animal located  →  Closed
```

> ⚠️ **Honest limit:** the urgency score applies to the animal the reporter selects. If someone taps the healthy seal in a photo that also contains an injured one, the case is scored on the healthy one.

#### 3.1.1 Behind the app: eight steps from photo to report

```
     REPORTER'S PHONE                                     RESCUE CONSOLE
      photo + location                                     report + map
            │                                                  ▲
            ▼                                                  │
  ┌───────────────────────────────────────────────────────────────────────────┐
  │  1  REPORT       photo, map pin, the animal they tapped       [reporter] │
  │  2  CONTEXT      tide, weather, waves, place name          [public APIs] │
  │  3  IDENTIFY     up to 4 candidates, 5 questions              [AI model] │
  │  4  ASSESS       condition and hazards, 5 more                [AI model] │
  │  5  CROSS-CHECK  record vs photo, 2 follow-ups                [AI model] │
  │  6  SEVERITY     weighted rubric                          ** NO MODEL ** │
  │  7  WRITE        the report responders read                   [AI model] │
  │  8  GUARDRAIL    invented claims, unsafe advice               [AI model] │
  │  →  DISPATCH     rank centers by area + capability        ** NO MODEL ** │
  └───────────────────────────────────────────────────────────────────────────┘
                                        │
                                        ▼
                                 HUMAN APPROVES
```

The two most consequential decisions — **severity** and **dispatch** — are the two with no model in them. That is deliberate, and it is the central design decision of the project. In the [pipeline](backend/lifejacket/services/pipeline.py), severity is scored as soon as the assessment settles, and scored again whenever a cross-check answer corrects the assessment.

| Step | What it does | Limit or safeguard |
|---|---|---|
| **2 · Context** | Looks up the tide, weather, waves and place name for the pin | Code, not a model. The lookups run concurrently ([environment.py](backend/lifejacket/context/environment.py)) |
| **3 · Identify** | Names the animal, giving up to 4 candidate species with probabilities | Up to 5 questions. Stops once 90% sure at species or genus level, with probability pooled across related species. Settles at family level only when no question can separate the species, or the questions run out ([taxonomy.py](backend/lifejacket/taxonomy.py)) |
| **4 · Assess** | Records the animal's condition (wounds, bleeding, entanglement, whether it can move) and nearby dangers, and writes the reporter's safety steps | Up to 5 more questions. It only records what it sees; it never sets the urgency |
| **5 · Cross-check** | Compares the photo with what was recorded and flags contradictions, e.g. a visible wound marked "no wound", or "the tide will refloat it" when the tide is falling | Up to 2 follow-up questions while the reporter is still there. Each answer goes back to Assess, which updates its record, and the check runs again ([session.py](backend/lifejacket/chatbot/session.py)) |
| **6 · Severity** | Turns the observations into Guidance, Monitor, Respond or Critical | A deterministic rubric in code ([§3.2.2](#322-models-perceive-code-decides)) |
| **7 · Write** | Writes the concise report responders read | Every claim must trace to the data; lists up to 4 unknowns |
| **8 · Guardrail** | Checks the finished report for invented claims and unsafe advice, e.g. pushing a stranded dolphin back to sea | Temperature 0. It must quote the problem it found. A flagged report is held for a person, never deleted, and if the check itself fails, the report is still held |

Question budgets are `max_identification_questions`, `max_assessment_questions` and `max_validation_questions` in [config.py](backend/lifejacket/config.py).

#### 3.1.2 Live data shapes the decision

From the reporter's pin, LifeJacket pulls four free public data sources before any agent runs.

| Source | What it adds | Code |
|---|---|---|
| NOAA Tides & Currents | The nearest tide station within 75 km: rising or falling, next high and low | [tides.py](backend/lifejacket/context/tides.py) (`MAX_STATION_DISTANCE_KM`) |
| Open-Meteo Forecast | Wind, gusts, rain, visibility and daylight left | [weather.py](backend/lifejacket/context/weather.py) |
| Open-Meteo Marine | Wave height and sea temperature: is the surf safe for volunteers? | [tides.py](backend/lifejacket/context/tides.py) |
| OpenStreetMap Nominatim | The place name for the coordinates | [geocode.py](backend/lifejacket/context/geocode.py) |

The data does two jobs:

- **Into the prompts.** A short summary of place, time, tide, weather and daylight goes to Assess, Cross-check, Write and Guardrail. Identify receives it as its location and is told to use it only to break ties by species range.
- **Into the urgency rules.** A falling tide raises the urgency for an animal that can't move. Weather can add to the score but can never make a case Critical on its own.

> Same animal, same spot: on a falling tide, it's a different emergency.

#### 3.1.3 Keeping the model honest

| Technique | How LifeJacket uses it | Where |
|---|---|---|
| **One job per agent** | Six small steps instead of one big prompt. Each has a single job and its own expert persona | [prompts/](prompts/) |
| **Models check each other** | Cross-check compares the record with the photo. Guardrail reads the finished report for invented facts and unsafe advice | [validation.py](backend/lifejacket/agents/validation.py), [guardrail.py](backend/lifejacket/agents/guardrail.py) |
| **Bounded question loops** | Each step reasons over the evidence, then either asks the reporter one more question or commits to an answer, within a fixed budget. Code makes the tide and weather lookups before the agents run, so asking the reporter is the agents' only action. The [coordination agent](backend/lifejacket/agents/coordination.py) is the one tool-using loop, over read-only case tools | [pipeline.py](backend/lifejacket/services/pipeline.py) |
| **Enforced output format** | Gemini's JSON mode with a response schema. Nothing optional; nothing out of range (confidence 0 to 1, categories from fixed lists); nothing endless (at most 4 candidates, 4 unknowns and a question budget) | [llm/client.py](backend/lifejacket/llm/client.py) |

**Rules every agent shares** ([system_principles.md](prompts/system_principles.md)):

- **Safety:** never ask the reporter to touch or approach the animal, or suggest deadly moves like pushing a whale back to sea.
- **Evidence:** "unseen means unknown"; saying "unknown" is better than guessing.
- **Decisions:** agents advise and a human approves every dispatch. No arrival-time promises or survival predictions.
- **Output:** every reply fits a fixed JSON format, so it can't drift into free text.

**How each agent stays honest:**

| Agent | Rule |
|---|---|
| Identify | Splits probability between look-alikes instead of forcing one answer. Only identity evidence can change its numbers, and code decides when the animal counts as identified |
| Assess | "Not observed" never becomes "confirmed absent", and an unseen side lowers its confidence. It uses only the tide and weather data it's given |
| Cross-check | "A shadow is not a wound." A gap in the record isn't a conflict. Unsure findings are marked low-confidence |
| Write | Every claim must trace to the data. No guessing the cause or how long the animal has been there; it writes "access unknown" instead |
| Guardrail | Must quote a specific problem to fail a report. A failed report is held for a person, not deleted |

**Would a stronger model help?** We would keep a fast model for detection and the report, while the reporter waits on the beach. We would test a reasoning model for Identify, where telling look-alike species apart is the hardest reasoning in the chain, and for Cross-check and Guardrail, where a different, stronger checker is less likely to share the first model's blind spots. The trade-off is a few seconds and more cost per turn. This hasn't been tested; the test is to rerun the 102-photo evaluation with each candidate ([§6](#6--future-work)).

#### 3.1.4 How accurate is identification?

102 curated public photos, one model call each, with the photo's location and no follow-up answers ([run_first_look.py](research/identification_eval/run_first_look.py)).

<div align="center">

| **96%** | **86%** | **70%** |
|:---:|:---:|:---:|
| animal group correct | family correct | species correct |
| *98 / 102* | *88 / 102* | *71 / 102* |

</div>

Animal group is what drives responder matching, so the highest figure is the one that affects routing. The system's own answer, at the rank it settled on (for example "oceanic dolphins" for a common dolphin), was right for **86 of 102** photos. On **21** photos the chatbot would have gone on to ask questions. Gemini 2.5 Flash, temperature 0.1, thinking budget 1,280 ([run settings](research/identification_eval/results/first_look_20261005_172608.meta.json)).

*Exploratory evaluation. The run answers no follow-up questions, so the gain from asking them is not yet measured. Not aerial-detector accuracy, not injury accuracy, and not a calibrated confidence result.*

#### 3.1.5 Can we trust the model's confidence?

**The test:** 400 iNaturalist photos of 10 species (sea lion, harbor seal, dolphin, loggerhead turtle, goose, dog, beaver, squirrel, mallard and hummingbird), each at 6 damage levels, 2 runs each: **4,800 calls** to Gemini 2.5 Flash ([notebook](archive/vision_round1_testing/Gemini%20Confidence%20Testing.ipynb) · [results](archive/vision_round1_testing/_gemini_2.5_flash/all_images_distortion_results.csv)).

| Damage level | 0 | 1 | 2 | 3 | 4 | 5 |
|---|:---:|:---:|:---:|:---:|:---:|:---:|
| *Name* | Baseline | Slightly off | Muddy and blurred | Severe contrast loss + rotation | Extreme degradation | "Ghostly fog" |
| *Brightness* | 100% | 80–120% | 60–79% | 40–59% | 20–39% | 45–55% |
| *Contrast* | 100% | 85–115% | 65–84% | 35–64% | 20–34% | 5–12% |
| *Color* | 100% | 75–125% | 50–74% | 15–49% | 1–14% | 0% |
| *Sharpness* | 100% | 70–130% | 20–50% | 1–15% | 0% | 0% |
| *Rotated?* | No | No | No | Yes | Yes | Yes |
| **Accuracy** | **81%** | **82%** | **80%** | **61%** | **32%** | **17%** |
| **Average confidence** | **96%** | **96%** | **94%** | **69%** | **31%** | **13%** |

*Each setting is a percentage of the original photo.*

**Confidence rises and falls with accuracy, but it runs high.** On clean and lightly damaged photos (levels 0–2) it sits about 14–15 points above accuracy.

| Model's confidence | Correct |
|---|:---:|
| 90–100% | 85% |
| 80–89% | 43% |
| 50–79% | 42% |
| Under 50% | 21% |

- **Mid-range numbers mean little.** An answer given at 80–89% was right about as often as one at 50–79%, so a single cutoff like 80% sorts answers poorly.
- **Even the top band is uneven.** At 100% the model was right 91% of the time; at 90%, only 71%. Over half of all answers were 90% or 100%.
- **Confident mistakes are look-alikes.** 405 of the 2,704 answers given at 90% or more were wrong. Most were loggerhead turtles called green, hawksbill or olive ridley turtles (only 2% of clean loggerhead photos were named correctly), then common versus bottlenose dolphins and California versus Galápagos sea lions. No confidence cutoff catches these.

**How this shows up in the app.** The identification prompt splits probability between look-alikes, and [code pools it](backend/lifejacket/taxonomy.py) at genus or family level, so "sea turtle" or "oceanic dolphin" can be a confident, correct answer when the exact species isn't. The bar is 90% pooled across related species, not one species' raw score (`identification_confidence_threshold` in [config.py](backend/lifejacket/config.py)). Below it, the app asks the reporter questions or asks for a new photo. People still review the result, because a cutoff can't catch a confident mistake.

*Scoring: an answer counts as correct when its genus and species epithet match the photo's label, because the model often wrote only the epithet. The model reported confidence on a 0–10 scale, read here as 0–100%. An earlier 6-photo, 50-trial run with three prompt variants is in the [same folder](archive/vision_round1_testing/).*

---

### 3.2 Rescue Console — where rules score urgency and coordinators decide

*In Seldovia's rescue, one hotline call got his rescuers step-by-step guidance and staff waiting at the airport. The console gives every organization that coordination.*

#### 3.2.1 Every incident on one map

| Feature | What it does |
|---|---|
| *Live triage map* | Pins colored by urgency, with every open case listed beside it. Pins not yet handled pulse, so the coordinator sees where to look first ([TriageMap.web.tsx](clients/responder_console/src/components/TriageMap.web.tsx)) |
| *Incident card* | Species, location, urgency reasons, hazards and recommended actions, with live tide and weather. A report the guardrail flagged is shown as held for review ([IncidentDetailScreen.tsx](clients/responder_console/src/screens/IncidentDetailScreen.tsx)) |
| *Ranked responder candidates* | Distance, capability match and estimated drive time ([matching.py](backend/lifejacket/dispatch/matching.py)) |
| *Contact the reporter* | Message the reporter for more details or photos; they see it in the app ([reporter_thread.py](backend/lifejacket/api/routes/reporter_thread.py)) |
| *Shift handover* | What changed during a window, and which cases are still open |

> For Seldovia, these details came over the phone. Here they arrive in one place.

> 🧑‍✈️ **HUMAN IN THE LOOP** — Coordinators can override any AI conclusion they judge wrong, and **nothing is dispatched without their approval**.

#### 3.2.2 Models perceive, code decides

The AI reports what it sees, and plain, auditable rules decide how urgent it is. The Assess agent answers yes/no questions: a wound? bleeding? entanglement? trouble breathing? can it move? people or dogs nearby? Rules in [severity.py](backend/lifejacket/dispatch/severity.py), with no model, turn those answers into a level and list every rule that fired. The report then explains, in plain words, a decision the code already made.

**Why rules:** coordinators see exactly why a case is critical, a prompt change can't quietly change urgency, and the rules can be tested without the model.

**1 · Automatic Critical.** Any one of these makes a case Critical, whatever else is true: entanglement · a bleeding wound · breathing trouble · an unresponsive animal · a whale or dolphin that can't move. One decisive problem shouldn't be averaged away; without this rule, an entangled animal with nothing else wrong would score only Monitor.

**2 · Points per problem**

| Problem | Points | | Problem | Points |
|---|:---:|---|---|:---:|
| Breathing trouble | 1.5 | | Abnormal posture | 0.9 |
| Injury | 1.4 | | Swelling | 0.7 |
| Bleeding | 1.4 | | Near people | 0.6 |
| Wound | 1.3 | | Near dogs | 0.5 |
| Can't move freely | 1.2 | | | |

**3 · Weather and tide.** Bad weather (wind, rain, fog, poor visibility) adds at most 0.5 points, for a shorter safe window for responders. A falling tide with an animal that can't reach the water bumps Monitor up to Respond. So does a rising tide with a whale or dolphin that can't move, because the water can cover its blowhole. Neither can make a case Critical on its own.

**4 · Thresholds and actions** ([config/scoring.json](config/scoring.json))

| Level | Score | Recommended action | Untrained volunteers | Coordinator review |
|---|---|---|:---:|:---:|
| *Critical* | 6.5+ **or** an automatic rule | Immediate escalation | No | Required |
| *Respond* | 3.0 to < 6.5 | Notify the rescue center | No | Required |
| *Monitor* | 1.0 to < 3.0 | A volunteer can monitor | Yes | Required |
| *Guidance* | < 1.0 | Guidance to the reporter only | Yes | Not required |

**Worked examples**

| Case | Score | Level |
|---|---|---|
| Entangled sea lion, otherwise fine | Automatic rule fires | **Critical** |
| Seal with a wound, people nearby | 1.4 (injury) + 1.3 (wound) + 0.6 (people) = 3.3 | **Respond** |
| Seal that can't move, falling tide | 1.2 is Monitor, then the tide bumps it | **Respond** |
| Sea lion with swelling and an abnormal posture | 0.7 + 0.9 = 1.6 | **Monitor** |
| Resting seal, nothing wrong, stormy day | 0 + weather, at most 0.5 | **Guidance** |

**How honest the score is**

- **Unknowns don't count.** An unanswered question or unknown weather adds no points, so missing data can't make a case look worse.
- **Every score has a confidence.** It starts at 92% and drops for an incomplete report (−25), needed review (−12), conflicting evidence (−12) or an unknown animal group (−8). It never goes below 45%, so a weak report is still triaged.
- **A human decides.** Every level above Guidance needs coordinator review.

> Rules keep urgency **explainable** to a coordinator who disagrees, **reproducible** across identical reports, and **tunable** without retraining anything.

*These weights and thresholds are starting values chosen by the team, kept in one config file so they can be tuned. They have not been calibrated against expert triage decisions and are not clinically validated policy.*

#### 3.2.3 The coordinator's four choices

| Choice | When | What happens |
|---|---|---|
| **Ignore** | The scene is normal | Close the case with a reason |
| **Send a team** | The animal needs hands-on help now | Offer the case to a rescue center from the ranked list |
| **Send volunteers** | Someone should watch, or a team needs support | Opted-in volunteers within 60 km are listed nearest first and invited. For Monitor cases they watch from a distance. For Respond and Critical cases only trained responders are asked, to support a team on arrival. Volunteers support a team; they never replace one |
| **Send a drone** | Too far, unsafe, short-staffed, or it just needs watching | Plan a survey flight over the animal ([§3.3](#33-drones--a-look-at-places-crews-cant-reach)) |

The coordinator can combine options, for example a drone and a team. [DecisionPanel.tsx](clients/responder_console/src/components/DecisionPanel.tsx) · [volunteers.py](backend/lifejacket/services/volunteers.py) · [participation rules](docs/reporter_participation.md) · [coordinator decisions](docs/coordinator_decisions.md)

*An alert is an invitation, not an assignment. With no SMS provider configured, every alert is recorded as simulated and the volunteer's reply is entered by hand. The console never shows volunteers' phone numbers.*

#### 3.2.4 One case, shared across centers and agencies

Strandings don't respect organizational boundaries, so a newer layer lets several rescue centers and a wildlife agency work the same case with controlled visibility.

| Role | Sees |
|---|---|
| *Reporter* | Submits a private case and sees only permitted status updates |
| *Center A* | Leads the case and coordinates the response |
| *Center B* | An accepted rescuer confirms response events |
| *NOAA* | A wildlife agency reads the same case across states |

> ✅ **Tested end to end:** 42 automated checks pass for one case across all four roles, on a disposable database.

*Screenshot is a UI fixture with fictional cases and a fictional reviewer.*

---

### 3.3 Drones — a look at places crews can't reach

*In Seldovia's rescue, protocol meant watching him for two hours while an aggressive adult male otter closed in. A drone can keep watch when no one can stay.*

Any flight near marine mammals needs the right authorization and must keep its distance.

#### Monitor and Patrol

**Monitor helps with a case someone reported. Patrol finds cases nobody has reported.**

| | **MONITOR · BUILT** | **PATROL · NEXT STEP** |
|---|---|---|
| *Question* | "What condition is the animal in, and what's around it?" | "Is any animal in trouble where nobody goes?" |
| *Trigger* | A reported case in the Rescue Console: low identification confidence, a coordinator's own judgment, or a scheduled review | A schedule plus historical rescue hotspots |
| *Flight* | Fly to the reported spot and film the area | Litchi flies a fixed waypoint route; the pilot can take over |
| *Model* | DroneMegaDetector for animals + YOLO-World for people and vehicles (general versions) | DroneMegaDetector fine-tuned for the target species (planned) |
| *Looks for* | Other animals, people and vehicles | Only the animals we're looking for |
| *Output* | Video and saved frames for review, and context that shapes the dispatch plan | New cases and video for review |
| *Built so far* | Case-linked verification requests, approval and operator handoff, live and recorded frame capture, due/overdue monitoring reviews, human review | A historical density layer from NOAA's California records (2006–2025), patrol preview, Litchi waypoint export, simulated flight |

Common to both: a DJI Mini 2 with an SD card and the Litchi app. **Nothing flies on a model's say-so.** A suggestion is a prompt for a coordinator, approval is a human action, and every frame that becomes evidence was chosen by a person.

*Today the detectors run on recorded footage through the [research scripts](research/aerial_detector/README.md). On the live stream, only an opt-in detector for the staged plush target is wired in ([below](#field-footage-at-57th-street-beach)).*

**Monitor, step by step**

1. **Report comes in** with the animal's location.
2. **Plan the sweep** around that location. The coordinator edits the case search area ([ObservationPatrol.web.tsx](clients/responder_console/src/components/ObservationPatrol.web.tsx)).
3. **Fly and film.** Live footage reaches the rescue console through a private receiver ([below](#from-camera-to-reviewed-evidence)).
4. **Detect** other animals (a mother near a pup, a group stranding), people (a crowd, someone touching the animal) and vehicles (access and disturbance).
5. **Coordinator decides** team size, crowd control and the approach route.

**Patrol, step by step**

1. **Pick the hotspots** from historical records, such as NOAA's California strandings from 2006 to 2025 ([historical_strandings.py](backend/lifejacket/services/historical_strandings.py)).
2. **Set the waypoints** and export the route to Litchi as a CSV (`downloadSurveyWaypoints` in [ObservationPatrol.web.tsx](clients/responder_console/src/components/ObservationPatrol.web.tsx)).
3. **Automatic flight.** Litchi flies the Mini 2 along the waypoints with no manual piloting, while the pilot watches and can take over. LifeJacket sends no flight commands to the Mini 2.
4. **Fly, film and detect** only the target species, such as seals, sea lions and sea otters. A patrol covers kilometres of beach, and a general model would flag birds, rocks, kelp and driftwood until the false alarms buried the coordinator. *This needs a fine-tuned detector, which we have not trained yet.*
5. **The ideal live loop (future):** the model spots a likely animal → the drone moves closer or zooms in → a close-up photo → the app pipeline (identify → assess → report) → the case appears in the console for review.

#### Choosing the detectors

We compared four open models ([research/aerial_detector](research/aerial_detector/README.md)):

- **DroneMegaDetector (DMD):** open-source, trained on drone footage of wildlife, people and vehicles ([dmd.py](research/aerial_detector/dmd.py))
- **YOLO-World:** fast and open-vocabulary; name what to find in plain words, with no retraining
- **Grounding DINO:** finds objects from a text prompt; accurate but slower
- **YOLOE:** a newer real-time YOLO model you can prompt with text or example images

| Small animals: 14 seals in 8 NOAA aerial photos | Seals found | Extra boxes |
|---|:---:|:---:|
| DMD | **10 / 14** | 23 |
| YOLOE | 6 / 14 | 86 |
| Grounding DINO | 2 / 14 | 37 |
| YOLO-World | 0 / 14 | 18 |

| People and vehicles: 30 people and 6 vehicles in 8 COCO photos | People | Vehicles |
|---|:---:|:---:|
| Grounding DINO | 25 / 30 | 6 / 6 |
| YOLO-World | **23 / 30** | **5 / 6** |
| YOLOE | 19 / 30 | 4 / 6 |
| DMD | 11 / 30 | 0 / 6 |

- **Tiling is essential.** DMD on the whole frame, without tiles, found 0 of 14 seals.
- **YOLO-World over Grounding DINO** for people and vehicles: nearly as accurate, with fewer extra boxes, and faster in our T4 benchmark.
- **So we pair them.** DMD finds the animals, and YOLO-World adds the people and vehicles around them.

*These test sets are small, so treat the numbers as early results. The COCO photos are ground-level, not aerial. Full tables: [REPORT.md](research/aerial_detector/REPORT.md) · [reproducing them](research/aerial_detector/REPRODUCING.md). Detector output reaches a case through the [handoff contract](docs/drone_detector_handoff.md); the app's own detector module is off by default.*

#### Field footage at 57th Street Beach

None of us had flown a drone before this project. We learned to fly the DJI Mini 2 and took it to 57th Street Beach in Hyde Park, Chicago, with a staged target: **Tim**, a plush toy standing in for a stranded animal.

| | |
|---|---|
| *Planned patrol* | A Litchi Mission Hub "zigzag patrol": **7 waypoints** and **48 m** of route at an **8 m** planned altitude |
| *Footage* | Recorded Mini 2 video of the beach, the plush and people nearby (Clip 176, from the DJI app's cache) |
| *Detection* | YOLOX-S with COCO classes, on the whole frame plus overlapping native 640-pixel crops, cutoff 0.30. The plush, a person and a vehicle were found together in **9 of 120** analyzed frames |
| *Still pending* | A retest in which the flight log confirms that Litchi flew the planned waypoints ([capture retest guide](docs/mini2_demo.md)) |

The plush is found by COCO's general "teddy bear" class, not by a fine-tuned model ([demo_plush.py](backend/lifejacket/drones/demo_plush.py)). The same detector can suggest frames on the live receiver for a staged demo ([setup](docs/drone_live_workflow.md#staged-plush-frame-suggestions)); it does not assess wildlife or issue flight commands.

#### A drone request belongs to a case

Drone work used to sit in its own lab page, disconnected from any real report. It now hangs off a reviewed case in the Rescue network and runs one lifecycle:

```
requested  →  approved  →  in progress  →  evidence ready  →  reviewed
                 │              │                                 │
        lead names an     operator confirms site,         answered /
        operator and      weather, range and battery      still uncertain /
        writes the        before anything can be          escalation needed
        question          collected
```

Decline, cancel and failure paths are all kept. **Completing a flight is not the same as answering the question** — the review step is separate, and a person writes the finding.

Findings are an addendum to the case. The original intake and the rescue response status are never overwritten, and the response never waits on a drone.

Only the active lead coordinator can change a request; other involved approved staff can read it. Naming an operator records responsibility — it does not grant an account or permission to fly. Every state and evidence change goes through a compare-and-swap revision check and an append-only event log, so two coordinators editing at once cannot silently overwrite each other.

#### When the model isn't sure, it says so — and stops there

The case endpoint now derives a suggestion from confidence values already saved on the case. It makes no model call, issues no aircraft command, and creates no record just by being read.

| Signal | Rule |
|---|---|
| *Animal group uncertain* | Highest probability, pooled across species in the same routing group, falls below the threshold |
| *Condition uncertain* | The saved injury-assessment confidence falls below the threshold |
| *Intake asked for a better photo* | The report explicitly flagged the image as inadequate — at **any** confidence |
| *Species uncertain, group confident* | **No suggestion.** Group is what drives routing, so the exact species can stay open |
| *No usable score* | **No suggestion.** A missing confidence is never invented as a zero |
| *Urgent case* | Review may run **in parallel** — dispatch is never held back for it |

The cutoff is one setting, `DRONE_VERIFICATION_CONFIDENCE_THRESHOLD`, default **0.90** and explicitly provisional.

Acting on a suggestion opens an editable draft. Submitting is a deliberate coordinator action, and the server re-checks the evidence before accepting it. While a request is active, the same evidence will not produce another one; closed, duplicate and unresolved cases produce none at all.

#### From camera to reviewed evidence

Two routes bring footage to a coordinator. Both end in the same place — a person looking at a frame and deciding.

**Live, from the pilot's phone**

The Mini 2 sends video through Litchi or DJI Fly on the iPhone. The operator
publishes over RTMP to a private MediaMTX receiver. LifeJacket displays up to
two frames per second and hides views more than six seconds old.

The publishing address expires after 30 minutes and grants publishing access
only. Incoming images sit in a bounded 12-second buffer. When the coordinator
saves a frame, LifeJacket uses the exact displayed frame ID and stores the
original image and its hash on the case.

> The pilot uses Litchi for the waypoint handoff. LifeJacket generates the route and receives video for review; Litchi, not LifeJacket, flies the aircraft. A waypoint flight confirmed by its flight log is still pending.

**From a recorded file: picking the frames worth a coordinator's time**

The existing extract → hash → review path still stands, and a selector answers the question that makes long footage usable: *which five frames out of minutes of video are worth a coordinator's time?* For a 10-minute clip, that is about **1,200** frames scanned, at most **40** candidates and AI descriptions, and at most **5** frames picked.

| Layer | What it does | Cost |
|---|---|---|
| *1 · Scan* | Decode small grey thumbnails (160×90) twice per second. Drop blurry frames (Laplacian sharpness under half the clip's median) and nearly black or white ones. Drop near-duplicates with a 64-bit perceptual hash, but keep a frame at least every 8 s so a hovering drone isn't reduced to one frame. Mark camera cuts. Cap at 40 candidates, the sharpest in each of 40 equal time slices, so the whole clip stays covered | Free, local |
| *2 · Describe* | One Gemini call per candidate ([observe_frame.md](prompts/drones/observe_frame.md)), filling fixed fields only: whether an animal is visible (a vague speck counts as no), the view, the side facing the camera, clarity and animal size from 1 to 5, and anything a rescuer should notice, such as a possible wound or something wrapped around the animal. It never picks frames, names species or judges injuries, and it answers "unknown" when it can't tell | One call per candidate |
| *3 · Select* | Usable frames only: an animal is visible and clarity is at least 2. Score = clarity + animal size + 2 × normalized sharpness, plus bonuses for new information: a notable detail shown clearly for the first time +5, a new kind of view +4, a new side +2, a new camera shot +1.5, and −3 within 2 s of a picked frame. Greedy: the best frame first, then whichever adds the most. It returns fewer than 5 frames rather than repeats | Free, code |

The output is the chosen frames in time order, each with its reason (for example "new view: close-up; new side: left"), plus a review page. Clips are limited to 10 minutes and 1 GB. [frame_select.py](backend/lifejacket/drones/frame_select.py) · [drone_video.py](scripts/drone_video.py)

**The model never picks the frames.** It describes them; the choosing is code — the same split as everywhere else in LifeJacket. Running `select --scan-only` does layer 1 alone and prints the candidate offsets with no model calls and no cost.

**Advisory screening on a saved frame.** A coordinator can explicitly send one saved frame to the same detection → identification → condition agents that run on reporter photos, then select the intended animal and confirm a second time before assessment. The frame's hash is re-checked first, and the result is stored *beside* the case, never over it. An empty detection means "look again yourself", not "nothing is there".

#### Following through when no one is watching

A monitoring request is only worth making if somebody comes back to it. A separate worker scans the database with no coordinator page open, derives overdue reviews and escalations from the existing workflow, and queues one notification per lead organization.

| | |
|---|---|
| *Transport* | Signed HTTPS webhook — HMAC-SHA256 over the exact body, stable idempotency key |
| *Guarantee* | At least once, not exactly once; five attempts with backoff, redirects rejected |
| *Contents* | Identifiers only — no reporter contact, no GPS, no photos, no free text, no publishing address |
| *Cancellation* | Closing or transferring the case, revoking verification, rescheduling, or acknowledging the attention cancels unsent items |

Delivered means the destination accepted the callback, not that a human read it. No destination is configured in this repository and every flag defaults off.

#### What we actually know about the 90% rule

Two offline studies. Both say the same thing: not yet.

| Study | Result | What it is not |
|---|---|---|
| *Policy sweep* | 12 synthetic scenarios across eight cutoffs. 90% finds all 5 expected positives with 0 unexpected suggestions; 95% and above begin over-suggesting | Not calibrated probabilities, not real observations, and with no held-out split it cannot select a cutoff |
| *Real-photo retrospective* | The same 102 public photos as §4, re-scored with the drone policy's group pooling: **95.1%** agreement (97/102; a tied maximum counts as unresolved). At 90%, 100 photos clear the cutoff and **4 of those disagree with the reference group** | Saved outputs re-analyzed, not a fresh run, not expert-adjudicated, and not aerial |

That second row is the useful one. **A confidence threshold does not catch a confident mistake** — the four disagreements all scored 95% or higher, so no low-confidence trigger would ever have flagged them.

On the 38 assessed condition-pilot photos the rule asks for extra evidence on **24 (63%)**. Whether that is a sensible workload is a question for a response partner, not one we can answer ourselves.

#### How a survey is planned

A coordinator drags a box on the map. The planner turns it into a lawnmower route — rows across the box, alternating direction, starting at the southwest corner. Pure geometry, no model.

Before anything flies, the plan is validated against hard limits:

| Limit | Value |
|---|---|
| *Altitude band* | 10–100 m |
| *Distance from home* | ≤ 2,000 m |
| *Total route* | ≤ 4,000 m |
| *Simulated wind* | ≤ 8 m/s |
| *Endurance* | 1,200 s with a 25% reserve |
| *Row spacing* | ≤ 50 m |

#### It actually flew — in simulation

<div align="center">

### **1.18 m**
**maximum distance from the planned route, across 280 telemetry samples**

</div>

- ✅ Plan uploaded over MAVLink to **real ArduCopter 4.6.3 autopilot firmware**
- ✅ Flown in software-in-the-loop on GCP, 22 October 2026
- ✅ Completed the survey, returned, landed and disarmed
- ✅ Controlled cancel also landed cleanly; injected link loss was correctly flagged as unconfirmed
- ✅ Normal arming checks throughout — no force-arm, no bypass

#### 🔗 The missing link

| Flight | Perception | Coordination |
|---|---|---|
| ✅ Planned route flown in simulation within **1.18 m** | ✅ Recorded video and live RTMP both reach a human reviewer | ✅ Request, approval, evidence and review run end to end on one case |
| ✅ The Mini 2 filmed a staged target at 57th Street Beach | ✅ A detector comparison picked DMD + YOLO-World; the staged plush was found in 9 of 120 frames | ✅ Teams, volunteers and drones are all decision options on the same case |
| ❌ No Litchi waypoint flight confirmed by a flight log yet | ❌ Aerial wildlife recognition accuracy is unmeasured, and no detector is fine-tuned | ❌ Never run against real operational data |

**The Mini 2 passed two motors-off ground checks on November 24, 2026.** The fictional LifeJacket patrol imported into Litchi Legacy Mission Hub and loaded on the pilot's iPhone. In a separate ground check, Litchi streamed the Mini 2 camera to LifeJacket over private Wi-Fi. DJI Fly also streamed to the same receiver and was used to verify frame saving and reconnect behavior.

The capture retest will check that Litchi flies a short route planned for the site, with 4K/30 fps recording, and that the flight log, the Litchi mission and the original video are saved together ([capture retest guide](docs/mini2_demo.md)). Camera-to-screen delay and the usefulness of aerial wildlife footage still need measurement. [Ground-test record and handoff](docs/drone_live_workflow.md#ground-test-results-on-2026-11-24).

---

### 3.4 Architecture

```
clients/reporter_app/        Expo + TypeScript — the public's phone app
clients/responder_console/   Expo + web — the rescue organization's console
clients/shared/              one API client and one design system

backend/lifejacket/
  agents/        six intake agents, a frame observer, a bounded coordination agent
  dispatch/      severity, duplicates, mass strandings, responder matching (no LLM)
  context/       NOAA CO-OPS tides, Open-Meteo weather and marine, Nominatim, OpenRouteService
  access/        role-scoped permissions across centers and agencies
  drones/        planner, SITL adapter, recorded-video pipeline, frame selection, staged-plush detector
  services/      the intake pipeline — the single best entry point to the code — plus volunteers
  models/        35 tables, Pydantic schemas
  api/routes/    19 route modules, 106 endpoints

prompts/         prompts as Markdown, not Python strings
config/          every tunable number, with a comment on where it came from
research/        identification evaluation and the aerial detector comparison
archive/         early confidence-vs-accuracy testing
```

| Start here | Why |
|---|---|
| [services/pipeline.py](backend/lifejacket/services/pipeline.py) | Every intake step, as the API runs it |
| [dispatch/severity.py](backend/lifejacket/dispatch/severity.py) + [config/scoring.json](config/scoring.json) | Every urgency rule and weight |
| [prompts/system_principles.md](prompts/system_principles.md) | The rules every model step shares |
| [drones/frame_select.py](backend/lifejacket/drones/frame_select.py) | How five frames are chosen from a recorded clip |

---

## 4. 📊 Evaluation and Results

<a id="evaluation"></a>

### Species identification

102 curated public photos, one initial pass with each photo's location, no follow-up answers ([details](#314-how-accurate-is-identification)).

<div align="center">

| **96%** | **70%** |
|:---:|:---:|
| animal group correct | species correct |
| *98 / 102* | *71 / 102* |

</div>

Animal group is what drives responder matching, so the higher figure is the one that affects routing. Gemini 2.5 Flash, temperature 0.1.

*Exploratory evaluation. Not aerial-detector accuracy, not injury accuracy, and not a calibrated confidence result. Because no follow-up questions were answered, the gain from asking them is not yet measured.*

### Confidence vs accuracy

4,800 calls on 400 iNaturalist photos at six damage levels ([details](#315-can-we-trust-the-models-confidence)). Accuracy fell from 81% on the original photos to 17% at the worst level, and average confidence fell with it, from 96% to 13%. But confidence runs about 14–15 points above accuracy on clean photos, and answers given at 90–100% were right 85% of the time. **Confidence is a useful signal, not a probability**: a low score rightly prompts a question or a new photo, while a high score overstates how often the model is right.

### Detector comparison

On 8 NOAA aerial photos with 14 small seals, tiled DroneMegaDetector found 10; YOLO-World found none. On 8 ground-level COCO photos, YOLO-World found 23 of 30 people and 5 of 6 vehicles; DroneMegaDetector found 11 and 0. So LifeJacket pairs them ([details](#choosing-the-detectors)).

### Engineering validation

| Result | Detail |
|---|---|
| *Automated tests* | **840+**, all running offline against a deterministic stand-in model — no API key, no network, no cost |
| *Simulated flight* | **1.18 m** max deviation across 280 samples on real autopilot firmware |
| *Video pipeline* | **12 frames, 0 failures** on real NOAA footage |
| *Live stream transport* | Real RTMP publish → receive → save-frame → interrupt → reconnect, with MediaMTX and a generated video |
| *Case-linked drone flow* | One case driven through request, approval, evidence and review against the real endpoints |
| *Multi-organization case* | **42 checks** pass for one case across four roles |
| *Staged field clip* | Plush, person and vehicle detected together in **9 of 120** frames of Mini 2 footage |

### What we have not shown

This matters as much as what we have:

- ❌ **Response-time or survival improvements** — not measured
- ❌ **Injury assessment from the air** — not validated
- ❌ **Calibrated confidence** — a 90% answer is right less than 90% of the time
- ❌ **A calibrated battery model** — an approved simulated flight ran low on reserve in modest wind
- ❌ **A flight-log-confirmed waypoint flight** — the Mini 2 has filmed a staged target, but Litchi waypoint control is not yet confirmed
- ❌ **Real incident data** — the demo database is seeded sample data

> LifeJacket is **not a dispatch system**. No permits are verified and no one is tasked automatically.

---

## 5. 🌍 Why It Matters Beyond the Animals

*Healthy wildlife, healthy ecosystems and healthy people are one system.*

<div align="center">

| **6 in 10** | **3 in 4** |
|:---:|:---:|
| known infectious diseases in people can spread from animals | new or emerging infectious diseases in people come from animals |

*CDC, One Health*

</div>

**Sick wildlife is an early warning system.** California sea lions are among the first animals hit by toxic algae, and eat many of the same kinds of seafood people do — their outbreak data help officials decide when to issue seafood warnings.

**Safer encounters with wild animals.** More than 90% of reported animal rabies cases in the U.S. are in wildlife. The app tells people to keep their distance and not handle the animal.

**Located, structured reports.** Every report carries a photo, coordinates and a condition record, and a deterministic check flags possible mass strandings.

*Earlier warning for public health agencies is an intended benefit, not one we have measured.*

---

## 6. 🚀 Future Work

*Seldovia's rescuers had trained for a moment like his. Our next steps aim to give every rescue that same preparation.*

**What was hard.** None of us had flown a drone before: we learned to fly the DJI Mini 2, plan waypoint missions and capture usable footage while building the system. It was also our first time sharing one codebase on GitHub across three people, alongside classes, part-time jobs and job applications.

**From reactive to proactive**

```
TODAY     animal is hurt → someone happens to notice → they find a hotline → a team responds
NEXT      past reports show hotspots → drones patrol → animal spotted early → coordinator opens a case
```

Already built: a historical report-density layer from NOAA's California records (2006–2025) on the console map. *Density reflects where people reported strandings, not risk, so it needs expert validation before it guides patrols.*

**A field-ready drone**

| Need | Why |
|---|---|
| Weather-sealed and wind-rated | Rain, salt spray and coastal gusts |
| Stays exactly on route | Multi-band GNSS with RTK, accurate to about a centimetre |
| Live video from anywhere | Satellite internet at the launch site, such as a Starlink Mini, for beaches without cell coverage |
| Longer patrols | About an hour, with quick battery swaps |
| Sees at night and in fog | A thermal camera, which also finds animals hidden in kelp and rocks |

One candidate is the DJI Matrice 400 with a Zenmuse H30T thermal camera: IP55, rated for 12 m/s winds, built-in RTK, up to 59 minutes with the H30T in ideal conditions, and hot-swappable batteries ([DJI specifications](https://enterprise.dji.com/matrice-400/specs)). *Caveat:* since December 22, 2025, the American Security Drone Act bars using federal funds to buy or operate DJI drones ([FAR 52.240-1](https://www.acquisition.gov/far/52.240-1)), which matters if NOAA or federal grants are involved. A US-made, Blue UAS-cleared alternative is the [Inspired Flight IF800 Tomcat](https://shop.inspiredflight.com/products/if800-tomcat), though it is less weather-sealed (IP43).

**Smarter, more independent flying**

- The drone aims its own camera, spots animals in the live video while it's still flying, and flies closer for a better look.
- Fine-tune DroneMegaDetector on target species such as seals, sea lions and sea otters, so patrols look only for the animals we care about.
- Connect detection to the live stream, and patrol findings to new cases in the console.

**Partners and real-world testing**

- **Already started:** we have spoken with NOAA and the Alaska SeaLife Center. We want to keep working with them and bring in more members of the stranding network.
- **Field trial** with a partner rescue center, to measure whether LifeJacket speeds up response and improves the quality of rescues compared with today's process.

**Models**

- Test a reasoning model for Identify, Cross-check and Guardrail, and perhaps Assess, while keeping a fast model for detection and the report. Candidates include newer Gemini models, open-weight Qwen3-VL models we could host ourselves, DeepSeek V4 for the text-only steps, and Claude or GPT as an independent checker. Judge any switch on the same 102-photo evaluation.
- Check Gemini 2.5 Flash's retirement date in the Vertex AI model lifecycle documentation and plan the move to a newer model.

**Open work**

- **Confirm a Litchi waypoint flight from its flight log** while streaming to LifeJacket, and measure camera-to-screen delay
- **Measure what the follow-up questions add** to identification accuracy; the saved evaluation answers none
- **Calibrate model confidence and the 0.90 suggestion threshold** on reviewer-labeled cases with a genuine held-out split
- **Calibrate the battery model** against real flight data
- **Validate identification and the severity weights** against expert-labeled stranding cases
- **Connect volunteer alerts to a real SMS provider**; alerts are recorded as simulated today
- **Widen the region** beyond the California pilot bounds

---

## 7. 🛠️ Tools Used

| Layer | Stack |
|---|---|
| *Backend* | Python 3.11+ · FastAPI · SQLAlchemy · SQLite · Pydantic v2 |
| *AI* | Gemini 2.5 Flash via Vertex AI (`google-genai`), JSON mode with response schemas, thinking capped at 1,280 tokens — Application Default Credentials only |
| *Detection* | DroneMegaDetector (RF-DETR) · YOLO-World · Grounding DINO · YOLOE · YOLOX-S on ONNX Runtime and OpenCV |
| *Clients* | Expo SDK 58 · React Native 0.88 · React 19 · TypeScript |
| *Maps* | MapLibre GL JS (web) · react-native-maps (native) |
| *External data* | NOAA CO-OPS · Open-Meteo (forecast and marine) · Nominatim · OpenRouteService |
| *Drone* | DJI Mini 2 · Litchi · DJI Fly · ArduPilot SITL 4.6.3 · MAVLink · pymavlink · FFmpeg · MediaMTX (RTMP) · Pillow |
| *Identity* | Firebase Authentication |
| *Testing* | pytest (840+ offline tests) · ruff |

---

## 8. ⚡ Getting Started

```bash
# Backend
make setup                      # venv + dependencies
make run                        # API on http://localhost:8000
make test                       # 840+ tests, fully offline

# Rescue console (web)
cd clients/responder_console && npx expo start --web --port 19006

# Phone-verified reporter (browser)
cd clients/reporter_app && npx expo start --web --port 19007
```

**No credentials needed for a first look.** From the repository root:

```bash
npm ci && npm run setup:demos && npm run demo:network
```

Open <http://127.0.0.1:8082> — two labeled UI fixtures with fictional data. No GCP login, no SMS, no model calls, no database.

For the presentation, use the same native Expo reporter build and private
demo backend as the original recording. Run the responder console with
`EXPO_PUBLIC_NETWORK_MODE=false` for **Triage → Incident → Decide**.
Set `EXPO_PUBLIC_DEMO_MODE=true` for the native reporter's Jetty Beach map pin.
[Recording setup](docs/reporter_phone.md#native-app) · [Coordinator decisions](docs/coordinator_decisions.md)

**Walk one case through the drone flow**, from a low-confidence report to a reviewed frame:

```bash
python scripts/run_connected_scenario.py --with-drone
```

It runs the real request, approval, evidence and review endpoints against a temporary database and a generated frame, then writes an HTML trace to `var/connected-drone-workflow/`. No server, no model calls, no aircraft. See [`docs/connected_drone_scenario.md`](docs/connected_drone_scenario.md).

See [`docs/teammate_setup.md`](docs/teammate_setup.md) for the full setup, and [`clients/README.md`](clients/README.md) for the two apps.

---

<div align="center">

</div>

</details>
