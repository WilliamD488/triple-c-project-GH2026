# HabitatGuard

**Smart space-habitat supply-intake and survival decision system**

> Team: **Triple C** · LSU Hackathon 2026 · [William Dang](https://github.com/WilliamD488), [Phuong Tran](https://github.com/phuonqi), [Cohen Cunningham](https://github.com/bluefancystar), [Mai Tran](https://github.com/maiviettantran), [Muntrail Jones](https://github.com/MJon322)
>
> *"Create a system that helps humans sustain life in extreme off-Earth environments."*

## The problem

On a Moon or Mars base, every cargo delivery matters. A food crate that overheated in transit or a filter kit that arrived damaged isn't just a bad package — it changes how many days the crew can survive before the next resupply.

## What HabitatGuard does

Every incoming shipment goes through a small **intake station** (ESP32 + sensors) before the crew uses it. HabitatGuard:

1. **Screens the shipment** — temperature, humidity, weight vs. manifest, and package presence.
2. **Decides** — ✅ **Accept** (added to inventory), 🟡 **Inspect** (held for the crew), 🔴 **Quarantine** (not added) — and explains why.
3. **Shows the consequence** — recalculates days of food, water, oxygen, and energy, and the crew's survival time.
4. **Finds the bottleneck** — the resource that runs out first, compared with the next resupply date.
5. **Recommends what to do** — ranked recovery actions with predicted effects in days, including side effects on other resources.

> HabitatGuard doesn't only detect a bad supply. It shows how that supply decision affects crew survival time and recommends what to do next.

This is a **HACCP-inspired supply-risk screening prototype**, not a certified food-safety system.

## Project Demo

HabitatGuard integrates embedded hardware with a web-based monitoring dashboard to evaluate incoming supplies and monitor habitat resources.

### Arduino Hardware

![Arduino Hardware](media/arduino.png)

*Arduino and ESP32 hardware used for package detection and sensor integration.*

### Web Application Demo

![HabitatGuard Demo Website](media/demo_website.png)

*Functional demonstration of the HabitatGuard web application.*

### Final Dashboard Interface

![HabitatGuard Final Dashboard](media/polished_website.png)

*Final dashboard interface displaying HabitatGuard system information.*

### Hardware Demonstration Video

[Watch the HabitatGuard Hardware Demo](media/hardware_demo.mp4)

## My Contributions

As a member of Team Triple C, I contributed to the development of HabitatGuard across hardware integration, backend development, frontend development, testing, and project presentation.

- **Arduino & Hardware Development:** Developed Arduino code for the ultrasonic sensors used in HabitatGuard's package detection system.
- **ESP32 Communication:** Helped develop the code that connected the ESP32 to the computer, allowing sensor data to be transmitted to the software system.
- **Backend Development:** Assisted in the Python and FastAPI backend, supporting communication between the hardware components and the web application.
- **Frontend Development:** Contributed to the JavaScript frontend, helping develop the dashboard used to display environmental monitoring data and system information.
- **Testing & Debugging:** Participated in testing and troubleshooting hardware and software components to identify issues and improve system functionality.
- **Project Design & Presentation:** Collaborated with team members on overall project design and presented HabitatGuard's functionality and engineering solution to a panel of hackathon judges.

## System Architecture

The following diagram illustrates how HabitatGuard's hardware components communicate with the backend and frontend to display monitoring information.

![Mermaid Diagram](media/mermaid_diagram.png)

## Running It

The dashboard is already built (`habitatguard-main/frontend/dist`), so running the demo only needs **Python 3.10+**. No Node.js needed.

### 1. Get the code

```bash
git clone https://github.com/WilliamD488/triple-c-project-GH2026.git
cd triple-c-project-GH2026
```

No Git? On the GitHub page click **Code → Download ZIP**, then unzip it.

### 2. Start it

**Windows:**

Open the `habitatguard-main` folder and double-click `RUN_HABITATGUARD.bat`. It installs the Python packages, starts the server, and opens the dashboard. Close the "HabitatGuard server" window to stop it.

**Mac / Linux:**

From the repository root, run:

```bash
cd habitatguard-main/backend
python3 -m pip install -r requirements.txt
python3 -m uvicorn app:app --host 0.0.0.0 --port 8000
```

Then open **http://localhost:8000**.

### 3. Try the demo

Click **Simulate scan** and run:

*Overheated food* → *Normal food* → *Slightly warm food* (then **Approve**) → **Apply plan**.

**Reset mission** in the sidebar starts over.

### Editing the dashboard (developers, needs Node 18+)

From the repository root, use two terminals.

**Terminal 1 — Backend:**

```bash
cd habitatguard-main/backend
python3 -m pip install -r requirements.txt
python3 -m uvicorn app:app --host 0.0.0.0 --port 8000
```

**Terminal 2 — Frontend:**

```bash
cd habitatguard-main/frontend
npm install
npm run dev
```

Open the development dashboard at **http://localhost:5173**.

When finished making changes, build the frontend:

```bash
npm run build
```

This updates `frontend/dist`. Commit the updated build files if you want the built dashboard to reflect your changes.

### 4. Hardware (optional)

- The **main Arduino sketch to use** is `habitatguard-main/esp32/habitatguard_intake.ino`.
- Open this sketch in the Arduino IDE and install the three Arduino libraries listed at the top of the `.ino` file.
- Set the Wi-Fi name, password, and `SERVER_URL` (the laptop's IP on the same network, port 8000).
- Keep the station empty at power-on (the scale tares itself).
- On the dashboard, choose what the station **expects next** (food, water, etc.), then place the package.
- No hardware? From the repository root, run:

```bash
python habitatguard-main/esp32/fake_esp32.py --temp 41
```

The `triple_c_core_files/triple_c_GH2026_main_project.ino` file is also included in the repository as an additional Arduino sketch.

## API

The FastAPI backend exposes the following endpoints:

| Method | Path | Purpose |
|---|---|---|
| GET | `/api/state` | Full dashboard state |
| POST | `/api/scenarios/{scenario_id}` | Run a preset scenario |
| POST | `/api/scan` | Manual scan `{shipment_type, readings}` |
| POST | `/api/telemetry` | ESP32 reading → `{decision, led, id}` |
| POST | `/api/manifest` | Set what the station expects next |
| POST | `/api/inspections/{entry_id}` | Resolve an inspection with `{approve: true/false}` |
| POST | `/api/actions/{action_id}` | Apply a recovery action |
| POST | `/api/plan/apply` | Apply the whole recommended plan |
| POST | `/api/reset` | Restart the mission |

Example telemetry request:

```json
{
  "device_id": "esp32-intake-1",
  "temperature_c": 21.4,
  "humidity_pct": 44,
  "weight_g": 497,
  "distance_cm": 7
}
```

The `shipment_type` field is optional for telemetry. If omitted, the backend uses the shipment type currently selected in the manifest.

The backend maintains mission state in memory. Restarting the server or calling `/api/reset` starts a fresh mission.

## Demo Flow (2 Minutes)

1. **Start:** Food lasts **24 days**, with resupply in **28 days** → food is the CRITICAL bottleneck.
2. **Overheated food shipment:** Quarantined (42°C). Food stays at 24 days. The dashboard shows what survival would have been if the shipment had been accepted.
3. **Normal food shipment:** Accepted. Food increases from **24 to 30 days**; the bottleneck status moves to WATCH.
4. **Slightly warm food shipment:** Held for **Inspect**. Crew approves or rejects it from the dashboard.
5. **Apply a recommendation:** For example, *Prioritize greenhouse*. Observe food consumption decrease while energy consumption increases.
6. **Hardware demonstration:** Place a real package on the ESP32 station. The decision appears on the dashboard, and the station LED indicates green, yellow, or red.

## Demo Scenarios

HabitatGuard includes seven preset scenarios to demonstrate shipment screening:

| Scenario | Expected Decision | Purpose |
|---|---|---|
| Normal food shipment | Accept | Demonstrates successful food intake |
| Normal water shipment | Accept | Demonstrates successful water intake |
| Slightly warm food shipment | Inspect | Demonstrates temperature-based inspection |
| Overheated food shipment | Quarantine | Demonstrates temperature-based quarantine |
| Underweight food shipment | Quarantine | Demonstrates weight-based quarantine |
| Damaged air-filter kit | Quarantine | Demonstrates missing sensor data and insufficient weight |
| Normal battery pack | Accept | Demonstrates successful energy shipment intake |

The scenarios demonstrate how sensor readings affect shipment decisions and habitat inventory.

## Decision Rules

HabitatGuard evaluates each shipment using its shipment-specific sensor thresholds. The most severe individual check determines the final decision.

- **Accept:** All applicable checks pass. The shipment is immediately added to inventory.
- **Inspect:** One or more checks fall outside normal limits but remain within the inspection tolerance. The shipment is held for crew approval.
- **Quarantine:** A check falls outside its inspection tolerance, or a required sensor reading is missing. The shipment is not added to inventory.

### Weight Verification

Weight is compared against the expected physical demo-prop weight:

- **90%–110%:** Accept
- **75%–less than 90%:** Inspect
- **Less than 75%:** Quarantine
- **Greater than 110%:** Inspect

### Sensor Verification

Temperature and humidity limits vary by shipment type:

| Shipment | Temperature Accept | Temperature Inspect | Humidity Accept | Humidity Inspect |
|---|---|---|---|---|
| Food | 2–25°C | -5–35°C | 0–60% | 0–75% |
| Water | 4–30°C | 1–40°C | Not checked | Not checked |
| Air Filter | 5–30°C | 0–40°C | 0–50% | 0–65% |
| Battery | 10–30°C | 0–40°C | 0–60% | 0–80% |

- Values inside the normal range are accepted.
- Values outside the normal range but within the inspection range require inspection.
- Values outside the inspection range are quarantined.
- Missing required temperature, humidity, or weight readings result in quarantine.
- Sensor checks configured as `null` are skipped.

### Package Presence

The ultrasonic sensor provides an optional presence check:

- **15 cm or closer:** Accept presence check.
- **Greater than 15 cm:** Quarantine the scan.
- **Missing distance reading:** Skip the presence check.

The **worst** single check determines the shipment decision. Ranges per shipment type are defined in `habitatguard-main/data/shipment_types.json`.

## Survival Model

HabitatGuard estimates how long the crew can survive using current resource amounts and daily consumption.

```text
daily_usage    = usage_per_crew_per_day × crew_size × usage_multiplier + usage_offset
days_remaining = current_amount / daily_usage
bottleneck     = resource with the fewest days
shortfall      = next_resupply_day − bottleneck_days
```

For resources not calculated per crew, the system uses a fixed habitat-wide daily usage rate. Daily usage is never allowed to fall below 0.01 to prevent division by zero.

### Starting Mission Conditions

- **Mission:** Shackleton Outpost (simulated)
- **Location:** Lunar south pole
- **Crew:** 4
- **Next resupply:** 28 days

| Resource | Starting Amount | Daily Usage | Backup Reserve | Initial Survival |
|---|---:|---:|---:|---:|
| Food | 172.8 kg | 7.2 kg/day | 21.6 kg | 24 days |
| Water | 400 L | 10 L/day | 40 L | 40 days |
| Oxygen | 100.8 kg | 3.36 kg/day | 10 kg | 30 days |
| Energy | 700 kWh | 20 kWh/day | 60 kWh | 35 days |

Food is initially the bottleneck, with 24 days of supply compared with 28 days until resupply.

An accepted shipment adds:

`payload_amount × min(weight / expected_weight, 1)`

Actions modify daily usage, add a fixed usage offset, or move a backup reserve into the main supply.

Every recommendation is previewed on a copy of the habitat state so its predicted effect is calculated without immediately changing the actual mission state.

## Recovery Recommendations

HabitatGuard provides nine predefined recovery actions across four resource categories.

| Resource | Recommended Action | Effect |
|---|---|---|
| Food | Ration food | Reduces food consumption by 10% |
| Food | Open backup food reserve | Adds 21.6 kg |
| Food | Prioritize greenhouse | Saves 0.6 kg/day of food while consuming 4 kWh/day |
| Water | Repair water recycler | Reduces water consumption by 20% |
| Water | Open backup water reserve | Adds 40 L |
| Oxygen | Repair air system | Reduces oxygen losses by 15% while consuming 2 kWh/day |
| Oxygen | Open backup oxygen candles | Adds 10 kg |
| Energy | Reduce energy use | Reduces consumption by 15% |
| Energy | Switch to backup battery bank | Adds 60 kWh |

Recommendations are ranked by their estimated benefit to the bottleneck resource. Non-emergency actions are prioritized over emergency backup reserves.

The recovery planner estimates a combination of actions that can extend the bottleneck resource through the next resupply date, when possible. It also accounts for side effects on other resources.

## Tech Stack

| Part | Tech |
|---|---|
| Frontend | React 19 + Vite + Tailwind CSS 4, Recharts, Lucide icons |
| Backend | Python, FastAPI (in-memory state) |
| Data | Local JSON files in `habitatguard-main/data/` |
| Hardware | ESP32, DHT22, HX711 load cell, HC-SR04 ultrasonic, 3 LEDs |

**External APIs used: 0.** Google Fonts is loaded only as a stylesheet for typography.

## Project Structure

```text
triple-c-project-GH2026/
├── habitatguard-main/
│   ├── backend/
│   │   ├── app.py
│   │   ├── engine.py
│   │   └── requirements.txt
│   ├── data/
│   │   ├── actions.json
│   │   ├── habitat.json
│   │   ├── scenarios.json
│   │   └── shipment_types.json
│   ├── esp32/
│   │   ├── fake_esp32.py
│   │   └── habitatguard_intake.ino
│   ├── frontend/
│   │   ├── dist/
│   │   │   ├── assets/
│   │   │   │   ├── index-BXGfLobX.js
│   │   │   │   └── index-xspm77nD.css
│   │   │   ├── earthrise.jpg
│   │   │   └── index.html
│   │   ├── public/
│   │   │   └── earthrise.jpg
│   │   ├── src/
│   │   │   ├── components/
│   │   │   │   ├── ActivityFeed.jsx
│   │   │   │   ├── PackageCard.jsx
│   │   │   │   ├── ProjectionChart.jsx
│   │   │   │   ├── RecoveryPlan.jsx
│   │   │   │   ├── ScanMenu.jsx
│   │   │   │   ├── Sidebar.jsx
│   │   │   │   ├── SpaceBackground.jsx
│   │   │   │   ├── SupplyCards.jsx
│   │   │   │   ├── SurvivalBanner.jsx
│   │   │   │   └── ui.jsx
│   │   │   ├── App.jsx
│   │   │   ├── api.js
│   │   │   ├── index.css
│   │   │   └── main.jsx
│   │   ├── index.html
│   │   ├── package-lock.json
│   │   ├── package.json
│   │   └── vite.config.js
│   ├── RUN_HABITATGUARD.bat
│   └── TEST_FAKE_ESP32.bat
├── media/
│   ├── arduino.png
│   ├── demo_website.png
│   ├── hardware_demo.mp4
│   ├── mermaid_diagram.png
│   └── polished_website.png
├── triple_c_core_files/
│   └── triple_c_GH2026_main_project.ino
├── website/
│   ├── combo.js
│   ├── identification.html
│   ├── styles.css
│   └── test.html
├── README.md
└── vscode_core_ver.cpp
```

## Data & Assumptions

- Per-crew usage for food (~1.8 kg), drinking water (~2.5 L), and oxygen (~0.84 kg per crew member per day) is rounded from NASA's *Life Support Baseline Values and Assumptions Document (BVAD)*. Verify against the current BVAD before quoting exact numbers.
- Energy use (20 kWh/day for the whole habitat) and action effects (greenhouse yield, repair savings) are prototype assumptions.
- Water is modeled as net consumption after recycling; the recycling loop itself is not simulated.
- Starting amounts are configured so food is the initial bottleneck at 24 days versus a 28-day resupply window.
- `expected_weight_g` is the weight of the physical demo prop; `payload_amount` is the real-scale cargo it represents.

## AI Usage Disclosure

Per the hackathon AI policy: parts of this codebase were **generated with AI assistance (Claude, by Anthropic)** during the hackathon, including the initial version of the backend engine, FastAPI routes, React components, ESP32 sketch, and this README. The team reviewed, tested, and edited all code and can explain every file.

No AI-generated images or video were used; the logo is a hand-written SVG and the starfield is pure CSS.

## Image Credits

- `habitatguard-main/frontend/public/earthrise.jpg`: "Earthrise" (Apollo 8, AS08-14-2383). Image credit: NASA/William Anders. Original photograph, not AI-generated. [NASA source](https://www.nasa.gov/?p=582699).
- **Logo, icons, and space background:** The logo and space background were created in code. Icons are from [Lucide](https://lucide.dev/).
- **Animated visual assets:** Additional GIF assets are sourced from [Giphy](https://giphy.com/). See the original assets:
  - [Giphy asset 1](https://media0.giphy.com/media/v1.Y2lkPTc5MGI3NjExZ3dsZDg1ZjJ3a3R0ZGo3aHZhcTg3N2RlazRzYzlpMW11NDA1bDlsbCZlcD12MV9pbnRlcm5hbF9naWZfYnlfaWQmY3Q9Zw/dy54LwFL5yNInwMSye/giphy.gif)
  - [Giphy asset 2](https://media3.giphy.com/media/v1.Y2lkPTc5MGI3NjExdDdsYWhtamtyZTB5MzdicGx2cGx4Y29pcW41NTltdmM5bTNiZzV4ZiZlcD12MV9pbnRlcm5hbF9naWZfYnlfaWQmY3Q9Zw/W0DdAs9ruu70E9Yqt2/giphy.gif)

## Boilerplate Sources

The project uses the following documentation and tutorials as development references:

- [Vite Documentation](https://vite.dev/) — React project setup and build tooling.
- [Tailwind CSS Documentation](https://tailwindcss.com/docs/installation/using-vite) — Tailwind CSS v4 integration with Vite.
- [Last Minute Engineers: ESP32 Pinout Reference](https://lastminuteengineers.com/esp32-pinout-reference/) — ESP32 pin configuration.
- [YouTube ESP32 Tutorial](https://www.youtube.com/watch?v=KGwtit2bFyo).
- [SunFounder ESP32 Photoresistor Tutorial](https://docs.sunfounder.com/projects/umsk/en/latest/03_esp32/esp32_lesson11_photoresistor.html).
- [YouTube Hardware Tutorial](https://www.youtube.com/watch?v=IPrEjQn_cTM).
- [Last Minute Engineers: ESP32 Servo Motor Tutorial](https://lastminuteengineers.com/esp32-servo-motor-tutorial/).
