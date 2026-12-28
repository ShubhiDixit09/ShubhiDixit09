# Shubhi Dixit

Computer Science undergraduate at **Delhi Technological University (DTU)** passionate about **Artificial Intelligence, Distributed Systems, Competitive Programming, and Software Engineering**.

I enjoy solving algorithmic challenges, building intelligent systems, and applying AI to real-world problems through hands-on projects. I believe in learning by building and continuously exploring new technologies.

---

## Featured Projects

---

## **TAAL | ताल: Coordinating Urban Crowds, Transit & Energy**

A community-first urban digital twin that explores how staggering the timing of human decisions can reduce synchronized transport and electricity demand without increasing infrastructure capacity.

<p align="center">
  <a href="https://taal-uznh.onrender.com/">
    <img src="https://raw.githubusercontent.com/ShubhiDixit09/ShubhiDixit09/main/assets/taal-dashboard.png" alt="TAAL Corridor Digital Twin showing the Red Fort exit, transit, EV charging, protected residential lanes and live node inspector" width="75%">
  </a>
</p>

### **Workflow**

`Aggregate Event Data` &nbsp;&nbsp;→&nbsp;&nbsp; `Decision-Phase Index` &nbsp;&nbsp;→&nbsp;&nbsp; `Cascade Forecast` &nbsp;&nbsp;→&nbsp;&nbsp; `Digital Twin` &nbsp;&nbsp;→&nbsp;&nbsp; `Resident Shield` &nbsp;&nbsp;→&nbsp;&nbsp; `Voluntary Visitor Recommendations` &nbsp;&nbsp;→&nbsp;&nbsp; `Live Feedback`

* Models how a synchronized monument exit can propagate through **Metro congestion, e-rickshaw demand, EV charging and electricity infrastructure** across Old Delhi.
* Adapts the **Kuramoto order parameter** into a Decision-Phase Index, using harmonic diagnostics to detect hidden bimodal crowd surges beyond simple footfall counts.
* Builds a time-stepped **Corridor Digital Twin** with matched-seed baseline and intervention simulations, comparing queue lengths, feeder loads and resident spillover while explicitly accounting for voluntary waiting.
* Uses **cascade lag analysis, reflexive forecasting, chronological OLS and seeded Monte Carlo experiments** to evaluate timing-sensitive demand and uncertainty.
* Enforces **Resident Shield and anti-herding guardrails** in the backend, automatically vetoing unsafe diversions and preserving a traceable intervention audit.
* Closes the loop through a **mobile Visitor Pass**, voluntary exit recommendations, demo Phase Credits and reversible choices, with live SSE updates and SQLite-backed records.
* Supports custom corridors, privacy-aware aggregate CSV/JSON ingestion and deduplicated simulated ESP32 sensor packets. **14/14 backend verification tests passed.**

<details>
<summary><b>View architecture</b></summary>

```mermaid
flowchart LR
    D["Aggregate event data"] --> P["Privacy-aware ingestion"]
    P --> A["DPI + cascade forecasting"]
    A --> T["Matched digital twin"]
    T --> G["Intervention scoring + Resident Shield"]
    G --> O["Operator review"]
    V["Visitor Pass"] --> S["Sessions + credit ledger"]
    S --> F["SSE + feedback"]
    F --> T
    F --> O
```

</details>

### **Tech Stack**

Python • JavaScript • HTML/CSS • SQLite • REST APIs • Server-Sent Events • Canvas/SVG • C++20 Reference Engine • Monte Carlo Simulation • Render

Built by **Team ShriHarivansh, DTU**, for the **Seva First Innovation Challenge 2026 (Local Community-Level Innovation)**. Working research prototype; field calibration is pending.

**Repository:** [TAAL](https://github.com/ShubhiDixit09/taal) • **Live Prototype:** [Open TAAL](https://taal-uznh.onrender.com/) • **Demo Video:** [YouTube](https://youtu.be/AvT05BO6oPg)

---

## **Ghar Tak | घर तक: Night-Safety Route Planner for Delhi NCR**

A free, no-login navigation web app that compares late-night walking, metro and cab routes across Delhi NCR, scoring each option for the exact hour you travel based on lit roads, open places, quiet stretches and nearby help.

<p align="center">
  <a href="https://www.ghartak.space">
    <img src="https://raw.githubusercontent.com/ShubhiDixit09/ShubhiDixit09/main/assets/ghartak-dashboard-light.png" alt="Ghar Tak light mode route comparison from Rajiv Chowk to Hauz Khas Village at 11:00 pm showing night scores, quiet stretches, nearby police and hospitals, and SOS controls" width="75%">
  </a>
</p>

### **Workflow**

`Origin & Destination` &nbsp;&nbsp;→&nbsp;&nbsp; `OSRM + Metro Routing` &nbsp;&nbsp;→&nbsp;&nbsp; `Time-Aware Sampling` &nbsp;&nbsp;→&nbsp;&nbsp; `7-Factor Night Score` &nbsp;&nbsp;→&nbsp;&nbsp; `Quiet-Stretch & Help Mapping` &nbsp;&nbsp;→&nbsp;&nbsp; `Trip Check-Ins & Live Link`

* Evaluates up to three route options across **366,631 road ways, ~63,000 places, 3,251 mapped CCTV cameras, 194 bus routes and 34 metro/RRTS line directions**, built from OpenStreetMap, Overture Maps and NASA Black Marble night-light data.
* Samples every route every **15 m on foot** or **25 m by car** at the hour you would pass, combining **7 weighted factors** (open shops, longest quiet stretch, light, road type, reachable help, CCTV and transit) while showing clear trade-offs like extra minutes for fewer dark stretches.
* Adds a **30-minute "best time to leave" curve (6 pm to 3 am)**, labels assumed vs. tagged opening hours honestly, and skips missing factors like sparse CCTV instead of penalising routes as zero.
* Surfaces **2,332 hospitals and 160 police stations** with one-tap calling along the path, an always-on **SOS panel** (112, 1091, 181, 1098, 102, 1090), **Walk + Metro** service-hour checks, and **Me, Teen, Parent and Elder** profiles.
* Runs live **Trip mode** check-ins for going off route, stopping too long, running late or sudden vehicle speed on foot (60-second alarm with trusted-contact SMS draft), plus expiring **`/t/...` live family links** backed by Upstash Redis.
* Works as an **installable English/Hindi PWA** with offline helplines, responsive light and dark MapLibre GL themes, **gesture-aware camera framing** that stops mobile zoom oscillation, and **privacy-safe analytics** that strip trip URLs and skip duplicate query updates.

<details>
<summary><b>View architecture</b></summary>

```mermaid
flowchart LR
    D["OSM + Overture + NASA Black Marble"] --> B["Python dataset pipeline"]
    B --> API["Next.js API routes"]
    Q["Trip request + departure time"] --> API
    API --> R["OSRM + Metro graph"]
    R --> S["7-factor time-aware scorer"]
    S --> UI["MapLibre GL + PWA UI"]
    UI --> T["Trip mode + check-in rules"]
    T --> L["Upstash Redis live link (/t/id)"]
```

</details>

### **Tech Stack**

Next.js • React • TypeScript • MapLibre GL • GeoJSON • OpenStreetMap • Overture Maps • NASA Black Marble • OSRM • Photon API • Upstash Redis • Python • DuckDB • PWA • Vercel

Collaborative project for safer late-night travel across Delhi NCR. Key contributions include light and dark theme architecture, mobile viewport and light-mode map fixes, MapLibre camera-framing stability, layer popup UX and privacy-safe analytics deduplication.

**Live App:** [Open Ghar Tak](https://www.ghartak.space) • **Repository:** [Ghar Tak](https://github.com/ShubhiDixit09/rasta-delhi-ncr-copy)

---

## **MuskMelon — Version-Controlled Digital Twin of Elon Musk**

An adaptive, two-way knowledge twin that uses temporal RAG to track how Elon Musk’s documented knowledge evolves instead of merely imitating his personality.

<p align="center">
  <a href="https://muskmelon-shubhidixit09.vercel.app/">
    <img src="https://raw.githubusercontent.com/ShubhiDixit09/muskmelon/main/muskmelon-dashboard.png" alt="MuskMelon temporal knowledge twin dashboard" width="75%">
  </a>
</p>

### **Workflow**

`User Query` &nbsp;&nbsp;→&nbsp;&nbsp; `Temporal Query Planning` &nbsp;&nbsp;→&nbsp;&nbsp; `Context Capsule` &nbsp;&nbsp;→&nbsp;&nbsp; `Weaviate Retrieval` &nbsp;&nbsp;→&nbsp;&nbsp; `Evidence-Grounded Generation` &nbsp;&nbsp;→&nbsp;&nbsp; `Grounding Gate` &nbsp;&nbsp;→&nbsp;&nbsp; `Answer Receipt`

* Converts dated statements, interviews and roadmap documents into traceable **Knowledge Commits** with temporal and provenance metadata.
* Supports **Now Mode, Time Lens and Belief Diff** to reveal current positions, reconstruct historical knowledge and compare belief shifts across periods.
* Produces **Answer Receipts** containing supporting sources, dates, contradictions, evidence coverage and grounding confidence.
* Enforces a **Knowledge–Voice Firewall** that prevents persona style from introducing unsupported factual claims.
* Reuses relevant evidence through a compact **Context Capsule**, improving follow-up continuity while reducing repeated retrieval and token usage.
* Maintains a separate, consent-based **User Twin** to personalise explanation depth and tone without changing historical evidence.
* Routes Google Drive ingestion, Weaviate retrieval and LLM generation through **Swytchcode** for policy-controlled and auditable execution.
* Secured **4th place among 108 teams in Round 2** of VibeWright at Oblivion’26, after advancing from 200+ Round 1 teams.

<details>
<summary><b>View architecture</b></summary>

```mermaid
flowchart LR
    U["User query"] --> T["Temporal planner"]
    T --> C["Context Capsule"]
    C --> S["Swytchcode"]
    S --> W["Weaviate retrieval"]
    W --> E["Evidence Pack"]
    E --> L["LLM + User Twin"]
    L --> G["Grounding Gate"]
    G --> A["Answer Receipt"]
```

</details>

### **Tech Stack**

Next.js • React • TypeScript • Node.js • Temporal RAG • Weaviate Cloud • OpenAI • Swytchcode • Google Drive

Built for the **VibeWright Hackathon at Oblivion’26, NSUT**.

**Repository:** [MuskMelon](https://github.com/ShubhiDixit09/muskmelon) • **Live App:** [Open MuskMelon](https://muskmelon-shubhidixit09.vercel.app/)

---

## **CHIRAAG — Evidence-Based Night Walking Routes**

A night-routing system that finds better-lit walking paths within a user-defined detour limit, measuring actual unlit street exposure rather than relying on generic safety scores.

<p align="center">
  <a href="https://chiraag-shubhidixit09.vercel.app/">
    <img src="https://raw.githubusercontent.com/ShubhiDixit09/ShubhiDixit09/main/assets/chiraag-dashboard.webp" alt="CHIRAAG dashboard comparing shortest and better-lit walking routes in Central Delhi" width="75%">
  </a>
</p>

### **Workflow**

`OpenStreetMap + Mapillary` &nbsp;&nbsp;→&nbsp;&nbsp; `PostGIS Street Graph` &nbsp;&nbsp;→&nbsp;&nbsp; `Lighting Gap Analysis` &nbsp;&nbsp;→&nbsp;&nbsp; `Exposure-Weighted Dijkstra` &nbsp;&nbsp;→&nbsp;&nbsp; `Detour Validation` &nbsp;&nbsp;→&nbsp;&nbsp; `Evidence-Backed Route Comparison`

* Builds a pedestrian network across **11.42 km² of Central Delhi**, using **3,970 road segments** and **7,120 mapped streetlights**.
* Calculates **unlit metres and the longest continuous dark stretch** by merging streetlight coverage intervals, rather than simply counting lamps.
* Compares distance-optimal and **exposure-weighted Dijkstra** routes while enforcing a user-selected detour cap and time-of-day weighting.
* Keeps **observed darkness separate from unknown streets** and lets users choose how unsurveyed segments affect routing.
* Exposes segment-level lighting evidence and incorporates **human night audits** that override inferred scores.
* In a **50-journey pilot**, found lower-exposure alternatives for **72% of journeys**, avoiding a median **136 m of unlit road** for **28 m of additional walking**.

<details>
<summary><b>View architecture</b></summary>

```mermaid
flowchart LR
    O["OSM streets + mapped lights"] --> P["Geospatial scoring pipeline"]
    A["Human night audits"] --> P
    P --> D["PostGIS road evidence"]
    D --> G["NetworkX weighted graph"]
    G --> R["Dijkstra + detour check"]
    R --> U["React route comparison"]
    D --> E["Inspectable segment evidence"]
    E --> U
```

</details>

### **Tech Stack**

React • Vite • MapLibre GL • Python • FastAPI • NetworkX • PostgreSQL • PostGIS • OSMnx • GeoPandas • Docker

Built for the **Smart India Hackathon**.

**Repository:** [CHIRAAG](https://github.com/ShubhiDixit09/CHIRAAG) *(private)* • **Live App:** [Open CHIRAAG](https://chiraag-shubhidixit09.vercel.app/)


---

## **GROVE-VCR | Grounded Visual Commonsense Reasoning**

A two-stage multimodal reasoning system that selects an image-grounded answer, then ranks its supporting explanations using both whole-scene context and question-focused visual evidence.

<p align="center">
  <img src="https://raw.githubusercontent.com/ShubhiDixit09/updated_VCR_AIMS_R2/main/figures/grove_vcr_demo_output.jpeg" alt="GROVE-VCR demo showing the image, locked answer, selected rationale, evidence and candidate scores" width="75%">
</p>

### **Workflow**

`Image + Question` &nbsp;&nbsp;→&nbsp;&nbsp; `Frozen Qwen2.5-VL` &nbsp;&nbsp;→&nbsp;&nbsp; `Constrained Answer Scoring` &nbsp;&nbsp;→&nbsp;&nbsp; `Answer Lock` &nbsp;&nbsp;→&nbsp;&nbsp; `Full + Focused Visual Evidence` &nbsp;&nbsp;→&nbsp;&nbsp; `Learned Rationale Ranker` &nbsp;&nbsp;→&nbsp;&nbsp; `Answer + Rationale`

* Uses a **frozen, 4-bit Qwen2.5-VL-3B** backbone to score four answer choices directly from token logits, without free-text answer generation.
* Enforces **strict sequential reasoning**: the selected answer is locked before ranking four candidate rationales, preventing the second stage from rewriting it.
* Grounds explanations in **dual-view visual evidence**, combining the complete annotated scene with a crop of entities referenced by the question.
* Trains a lightweight **five-feature logistic rationale ranker** using full-view and focused-view probabilities, their differences and candidate-relative margins.
* Applies **image-grouped cross-validation** to prevent same-frame leakage; exports the trained scaler and ranker coefficients to portable JSON.
* Achieved **80% answer, 55% rationale and 40% joint accuracy** on a **20-question locked evaluation**, improving rationale accuracy by **5 percentage points** over the final sequential baseline while leaving joint accuracy unchanged.
* Documents the earlier **60/40/15 to 80/55/40** development trajectory across different snapshots, and retains unsuccessful counterfactual, entailment and reciprocal-check experiments as transparent ablations.
* Includes a **Gradio demo, reproducible CLI, prediction CSVs and CPU tests**, with auditable candidate scores and fallback decisions.

<details>
<summary><b>View architecture</b></summary>

```mermaid
flowchart LR
    I["Image + question + choices"] --> G["Full-frame grounding"]
    G --> V["Frozen Qwen2.5-VL-3B"]
    V --> A["A/B/C/D token scoring"]
    A --> L["Locked answer"]
    L --> R["Rationale candidates"]
    G --> F["Question-guided entity crop"]
    R --> S["Full-view + focus-view scoring"]
    F --> S
    S --> X["5 probability + margin features"]
    X --> C["Standardized logistic ranker"]
    C --> O["Selected rationale"]
```

</details>

### **Tech Stack**

Python • PyTorch • Hugging Face Transformers • Qwen2.5-VL • bitsandbytes (4-bit NF4) • scikit-learn • Gradio • Google Colab (Tesla T4)

**Repository:** [GROVE-VCR](https://github.com/ShubhiDixit09/updated_VCR_AIMS_R2)

---

## **JeevanMesh — Self-Healing Disaster-Response Drone Swarm**

A browser-based rescue command center that simulates leaderless drone coordination when communication networks and disaster infrastructure become unreliable.

<p align="center">
  <a href="https://jeevanmesh-shubhidixit09.vercel.app/">
    <img src="https://raw.githubusercontent.com/ShubhiDixit09/JMesh/main/jeevanmesh-dashboard.png" alt="JeevanMesh disaster-response swarm command center" width="75%">
  </a>
</p>

### **Workflow**

`Disaster Mission`   →   `Local Drone Agents`   →   `BubbleNet Search`   →   `Evidence + Uncertainty Map`   →   `Role Reallocation`   →   `Store–Carry–Forward Mesh`   →   `Human Safety Checkpoint`

* Models a **leaderless, partition-tolerant swarm** in which losing one drone or communication link does not stop the rescue mission.
* Allows drones to switch between scout, verifier, communication-relay and supply roles according to mission priority, connectivity and battery state.
* Implements **BubbleNet Adaptive Search**, a whale-inspired confidence-driven spiral that reduced target-discovery time by **39.7% over grid scanning in the controlled prototype scenario**.
* Uses **Firefly Relay Positioning** to score potential relay locations from connectivity gain, survivor priority and energy cost, enabling temporary agents to repair the mesh.
* Preserves discoveries and tasks through **Search–Remember–Recover** and store–carry–forward communication, synchronising buffered information after reconnection.
* Represents survivor detections using confidence, source and recency; conflicting reports request another observation instead of being presented as confirmed truth.
* Visualises drone movement, 3D coordinates, mesh links, survivor heatmaps, battery-aware task inheritance, blocked-route rerouting and **JeevanLink** civilian connectivity.
* Includes a repeatable network-failure demonstration and human approval checkpoint for high-risk rescue recommendations.

<details>
<summary><b>View architecture</b></summary>

```mermaid
flowchart TD
    M["Disaster mission"] --> S["Leaderless drone swarm"]
    S --> P["Local perception + uncertainty map"]
    S --> R["Role, battery + relay manager"]
    P --> B["BubbleNet adaptive search"]
    R --> F["Firefly relay positioning"]
    B --> C["Store–carry–forward synchronisation"]
    F --> C
    C --> H["Human safety checkpoint"]
```

</details>

### **Tech Stack**

Next.js • React • TypeScript • Google Maps JavaScript API • Vite • Multi-Agent Simulation • Distributed Systems

**Repository:** [JeevanMesh](https://github.com/ShubhiDixit09/JMesh) • **Live App:** [Open JeevanMesh](https://jeevanmesh-shubhidixit09.vercel.app/)

---

## **PramaanBot | प्रमाणबॉट: Privacy-First Indian Legal Workspace**

A web-based legal assistance platform that turns everyday problems in English, Hindi, or Hinglish into source-linked legal information, structured case files, guided checklists, and ready-to-review drafts.

<p align="center">
  <a href="https://pramaan-bot-shubhidixit09.vercel.app/">
    <img src="https://raw.githubusercontent.com/ShubhiDixit09/ShubhiDixit09/main/assets/pramaanbot-dashboard.png" alt="PramaanBot case workspace showing a Delhi security deposit dispute in Hinglish, action plan, expanded legal research, and Source review trust score" width="75%">
  </a>
</p>

### **Workflow**

`Grievance (EN / HI / Hinglish)` &nbsp;&nbsp;→&nbsp;&nbsp; `Encrypted Case Vault` &nbsp;&nbsp;→&nbsp;&nbsp; `Evidence Entity Extraction` &nbsp;&nbsp;→&nbsp;&nbsp; `ShieldAI Checks` &nbsp;&nbsp;→&nbsp;&nbsp; `Hierarchical Legal Retrieval` &nbsp;&nbsp;→&nbsp;&nbsp; `Action Plan & Drafts` &nbsp;&nbsp;→&nbsp;&nbsp; `Trust Report`

* Protects private case files, evidence, drafts, and progress inside an **AES-256-GCM encrypted browser vault** (IndexedDB with PBKDF2 SHA-256, 310,000 iterations, 12+ character passphrase), with encrypted backup, restore, and `DELETE`-confirmed reset. Also supports an explicit `server` mode with **PBKDF2 auth, owner-scoped cases, and permanent account erasure** (`DELETE /api/auth/account`).
* Searches **33 plain-language summaries across 14 Indian Acts** (including BNS, BNSS, BSA, Consumer Protection, RTI, Transfer of Property, Contract, Motor Vehicles, NI, IT, Domestic Violence, Payment of Wages, Delhi Rent Control, and RERA) using **hierarchical TF-IDF retrieval** in both Python and TypeScript, with jurisdiction filtering and a **9-portal official legal-aid directory**. Entries are clearly labeled as summaries, not verbatim statutes or lawyer-verified guidance.
* Parses plain-text files plus uncompressed and **FlateDecode-compressed PDFs** locally (Web Streams `DecompressionStream` in browser; PyMuPDF or stdlib `zlib` on server) with word-boundary document classification. Images and scanned PDFs are stored intact and honestly marked as no OCR / no text layer instead of fabricating text.
* Runs **ShieldAI safeguards** (also extracted as a standalone, dependency-free Python package) to mask Aadhaar, phone, email, and PAN patterns, block prompt-injection attempts, check section references against attached sources, and enforce a legal-information disclaimer.
* Computes a real rule-based **Source review score** (`40% citation coverage + 35% section match + 15% PII check + 10% disclaimer - 15 × limitations`, zero with no sources) across offline TF-IDF analysis, local Ollama/Gemma, **and opt-in Google Gemini answers**.
* Turns guidance into action with **3 resumable procedure checklists** (Consumer Complaint, RTI Request, Police Complaint) and **4 fact-bound document drafts** (Legal Notice, Police Complaint, RTI Application, Consumer Complaint) with PDF export.
* Backs the persistent FastAPI server with **SQLite (13 legal domain tables, 3 supporting tables, and `users`)**, atomic Unit of Work transactions, compare-and-swap revision checks, idempotency keys, tombstone soft deletes, and GitHub Actions CI running **35 backend tests + 8 frontend unit tests**.

<details>
<summary><b>View architecture</b></summary>

```mermaid
flowchart LR
    U["Citizen input (EN / HI / Hinglish)"] --> UI["React + TypeScript UI"]
    UI --> V["AES-256-GCM Browser Vault (IndexedDB)"]
    UI --> DOC["Evidence Parser (dates, INR, parties)"]
    UI --> API["FastAPI Gateway"]
    API --> IN["ShieldAI Input Guards (PII + injection)"]
    IN --> RAG["Hierarchical TF-IDF Retrieval (33 provisions, 14 Acts)"]
    RAG --> AI["Local Fallback / Opt-in Gemini / Local Gemma"]
    AI --> OUT["Citation & Disclaimer Verification"]
    OUT --> ACT["Checklists, Drafts & PDF Export"]
    ACT --> V
    OUT --> DB["Local SQLite + Audit History"]
```

</details>

### **Tech Stack**

React • TypeScript • Vite • Python • FastAPI • Web Crypto (AES-256-GCM / PBKDF2) • IndexedDB • SQLite • TF-IDF Retrieval • ShieldAI • ReportLab • Google Gemini (Opt-in) • Ollama / Gemma • Pytest • Vercel

Evolved from **NyayaBot + ShieldAI** (originally built for the **Build with Gemma Hackathon, AIMS-DTU**) into a live web platform with encrypted local storage, expanded statutory coverage, and evidence parsing.

**Live App:** [Open PramaanBot](https://pramaan-bot-shubhidixit09.vercel.app/) • **Repository:** [PramaanBot](https://github.com/ShubhiDixit09/PramaanBot)

---

## **Oon Nirnay — Evidence-First Wool Decision Navigator**

An AI decision-support system for rural wool entrepreneurs that compares selling and processing choices using buyer evidence, real costs, constraints and uncertainty instead of giving generic advice.

<p align="center">
  <a href="https://partyrock.aws/u/shubhidixit/YF8fKzGqq/or-Oon-Nirnay">
    <img src="https://raw.githubusercontent.com/ShubhiDixit09/Oon-Nirnay-AWS/main/assets/oon-nirnay-dashboard.png" alt="Oon Nirnay dashboard" width="75%">
  </a>
</p>

### **Workflow**

`User Situation + Wool Batch` &nbsp;&nbsp;→&nbsp;&nbsp; `Buyer Evidence` &nbsp;&nbsp;→&nbsp;&nbsp; `Cost + Constraint Analysis` &nbsp;&nbsp;→&nbsp;&nbsp; `Missing-Evidence Check` &nbsp;&nbsp;→&nbsp;&nbsp; `Option Comparison` &nbsp;&nbsp;→&nbsp;&nbsp; `Explainable Recommendation`

* Compares **raw sale, cleaned/graded wool, yarn pilots and collective selling** using buyer offers, processing yield, labour, transport, packaging, storage and immediate cash constraints.
* Separates **verified buyer actions from assumptions**, highlights missing evidence and accounts for seasonal and biological risks before recommending a path.
* Produces an **explainable numerical cost–benefit breakdown** rather than a black-box answer, making the reasoning behind each recommendation visible.
* Uses a **multi-widget LLM workflow** to combine situation context, wool economics, buyer evidence, flock condition and language preference into one decision.
* Supports **simple Hindi/Kumaoni-aware communication**, uncertainty-aware outputs and responsible-AI guardrails for users with limited access to reliable market information.

### **Tech Stack**

AWS PartyRock • Generative AI • LLMs • Prompt Engineering • Multi-Widget AI Workflow • Responsible AI

Built for the **Women Who Master Hackathon**.

**Live App:** [Oon Nirnay](https://partyrock.aws/u/shubhidixit/YF8fKzGqq/or-Oon-Nirnay) • **Repository:** [Oon Nirnay](https://github.com/ShubhiDixit09/Oon-Nirnay-AWS)

---

## **ChronoSync — University Timetable Optimisation**

A full-stack scheduling platform that converts academic requirements into conflict-checked, preference-aware university timetables.

<p align="center">
  <a href="https://chronosync-shubhidixit09.vercel.app/">
    <img src="https://raw.githubusercontent.com/ShubhiDixit09/ChronoSync-updated/main/chronosync-dashboard.png" alt="ChronoSync timetable dashboard" width="75%">
  </a>
</p>

### **Workflow**

`Next.js UI`   →   `FastAPI + Pydantic`   →   `Genetic Algorithm`   →   `Feasibility Repair`   →   `Tabu Search`   →   `Validated Timetable + Metrics`

* Models university timetabling as an **NP-hard combinatorial optimisation problem** involving courses, faculty, rooms, laboratories, student groups and time slots.
* Separates hard constraints—such as faculty, room and student-group clashes—from soft objectives such as preferences and schedule quality.
* Uses a **Genetic Algorithm** to explore the global search space, followed by deterministic repair to remove remaining infeasibilities.
* Applies **Tabu Search** as a local-improvement stage to refine feasible schedules without repeatedly revisiting recent solutions.
* Returns generated timetables with conflict reports, warnings, fitness values and convergence information, making optimisation behaviour explainable.
* Provides typed validation, sample-data, generation and health APIs through FastAPI and Pydantic.
* Includes an interactive TypeScript dashboard for filtering, resource views, generation controls and optimisation metrics.
* Packages the frontend and optimisation service with Docker Compose for reproducible local execution.

<details>
<summary><b>View architecture</b></summary>

```mermaid
flowchart LR
    U["Academic inputs"] --> UI["Next.js UI"]
    UI --> API["FastAPI + Pydantic"]
    API --> GA["Genetic Algorithm"]
    GA --> RP["Feasibility repair"]
    RP --> TS["Tabu Search"]
    TS --> VL["Constraint validation"]
    VL --> UI
```

</details>

### **Tech Stack**

Next.js • React • TypeScript • Python • FastAPI • Pydantic • Genetic Algorithms • Tabu Search • Docker

**Repository:** [ChronoSync](https://github.com/ShubhiDixit09/ChronoSync-updated) • **Live App:** [Open ChronoSync](https://chronosync-shubhidixit09.vercel.app/)

---

## **SkillForge — Agentic AI Runtime**

A software-first runtime that converts natural-language goals into planned, permissioned and verified software actions.

<p align="center">
  <img src="https://raw.githubusercontent.com/ShubhiDixit09/SkillForge-updated/main/skillforge-dashboard.png" alt="SkillForge execution dashboard" width="75%">
</p>

### **Workflow**

`Next.js Dashboard`   →   `FastAPI`   →   `LangGraph Orchestrator`   →   `Specialised Agents`   →   `Bounded Tools`   →   `Verification`   →   `SQLite + Live SSE Events`

* Models each task as a stateful **plan → execute → verify** workflow rather than returning a single chatbot response.
* Routes steps across planning, coding, file, memory, execution and verification roles using central agent and tool registries.
* Executes workspace inspection, safe file reads, Git status, memory search and allow-listed test commands through a permissioned executor.
* Prevents path traversal and unrestricted shell access using workspace boundaries, command allow-lists, timeouts and output limits.
* Streams persisted workflow events to the dashboard using **Server-Sent Events**, making every step, failure and result observable.
* Works in deterministic zero-key mode, with optional local **Gemma through Ollama** for evidence-grounded final synthesis.
* Redesigns an initially hardware-dependent robotics concept as an environment-independent runtime; ROS2, Gazebo and physical devices remain future adapters.

<details>
<summary><b>View architecture</b></summary>

```mermaid
flowchart LR
    U["Natural-language goal"] --> UI["Next.js UI"]
    UI --> API["FastAPI"]
    API --> LG["LangGraph"]
    LG --> AG["Specialised agents"]
    AG --> EX["Policy-bound executor"]
    EX --> TL["Files · Git · Tests · Memory"]
    TL --> VR["Verification"]
    VR --> UI
```

</details>

### **Tech Stack**

Next.js • React • TypeScript • Python • FastAPI • LangGraph • SQLite • SSE • Ollama • Docker • Pytest

**Repository:** [SkillForge](https://github.com/ShubhiDixit09/SkillForge-updated)

---

## Areas of Interest

### Artificial Intelligence & Machine Learning

* Machine Learning and Deep Learning
* Computer Vision
* Retrieval-Augmented Generation
* Agentic and Multi-Agent AI
* Responsible and Evidence-Grounded AI

### Distributed Systems

* Fault-Tolerant Systems
* Decentralised Coordination
* Store–Carry–Forward Networks
* Event Synchronisation
* Human-in-the-Loop Autonomy

### Competitive Programming

* Dynamic Programming
* Graph Algorithms
* Trees and Binary Search
* Sliding Window and Two Pointers
* Greedy Algorithms

---

## Tech Stack

### Languages

C++ • Python • TypeScript • JavaScript

### Frontend

Next.js • React • HTML • CSS

### Backend

FastAPI • Node.js • Express.js

### Data and Storage

SQLite • MongoDB • Weaviate

### AI and Machine Learning

LangGraph • OpenCV • TF-IDF • RAG • Ollama • Gemma • Generative AI • LLMs • Prompt Engineering

### Core Computer Science

Data Structures and Algorithms • Object-Oriented Programming • Operating Systems • Distributed Systems

### Tools and Platforms

Git • GitHub • Docker • REST APIs • Google Maps API • Server-Sent Events

---

## Competitive Programming

I regularly practise Competitive Programming to strengthen algorithmic problem-solving and the ability to design efficient solutions under time constraints.

* **LeetCode:** 100+ problems solved
* **Codeforces:** 50+ problems solved

---

## 🏆 Achievements

* **99.08 Percentile** in JEE Main
* **Qualified JEE Advanced**
* **1st Place** – Guessapalooza, IEEE DTU INVICTUS Annual Technical Fest *(₹3,000 cash prize)*
* **2nd Place** – State-Level Mental Mathematics Competition *(₹10,500 cash prize)*
* **Rank 12** – MVPP Delhi State Scholarship Examination among **20,000+ participants** *(₹5,000 scholarship)*

---

## 📚 Currently Exploring

* Strengthening problem-solving through Data Structures and Algorithms and Competitive Programming.
* Studying **Machine Learning, Deep Learning, Generative AI, RAG and Multi-Agent AI** through hands-on projects.
* Exploring fault-tolerant autonomous systems, temporal reasoning and evidence-grounded AI.

---

## Connect

[LinkedIn](https://www.linkedin.com/in/shubhi-dixit-dtu/) •
[LeetCode](https://leetcode.com/u/shubhi_dixit_09/) •
[Codeforces](https://codeforces.com/profile/shubhi.dixit.dtu)
