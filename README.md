# MMRCL Offline AI Application Blueprint
**Mumbai Metro Line 3 — 10 Production-Ready AI Systems for On-Premise Server Deployment**

> All 10 applications are fully offline. No cloud, no external APIs. Each runs on MMRCL's existing RHEL-based OCC servers or kiosk hardware.

---

## Document Structure
Each application follows: **Overview → How It Works → Technology Stack → Implementation Phases → Architecture → Risk Assessment**

---

## Application 1: Track Vision — Automated Rail Defect Inspector

### Overview
**Type:** Computer Vision · **Model:** YOLOv8 + ResNet50 · **Data Source:** Inspection car cameras + CCTV

Equips MMRCL's inspection vehicles with AI-powered cameras that scan the 33.5 km tunnel at maintenance speed and automatically detect rail surface cracks, missing fasteners, catenary wire fraying, and damaged sleepers. Replaces time-intensive manual visual inspection.

### Key Metrics
- Inspection speed: 80 km/h (vs. 5 km/h manual)
- Defect recall target: >96% mAP on trained defect classes
- Deployment: OCC GPU server, air-gapped from passenger networks

### How It Works

**Step 1 — Data Ingestion**
High-definition line-scan cameras (≥4K, 200 fps) are mounted on inspection vehicles and aimed at the rail head, web, foot, fastener clips, sleepers, and overhead catenary wire. Video is written to local NVMe storage on the vehicle and simultaneously transferred via the FOTS fiber backbone to the OCC server as the car traverses the tunnel.

**Step 2 — Two-Stage AI Pipeline**
- Stage 1 (Detection): YOLOv8 runs at 60 fps and draws bounding boxes around candidate defect regions. The lightweight YOLOv8n variant is used for real-time speed.
- Stage 2 (Classification): Each bounding box crop is passed to a fine-tuned ResNet50 classifier that assigns a defect class:
  - Rail head crack (transverse / longitudinal)
  - Missing fastener clip
  - Broken Pandrol clip
  - Catenary strand broken / kinked
  - Sleeper crack / spalling
- Both models run on an NVIDIA A100 or RTX 4090 GPU card housed in the OCC server room — fully offline, no cloud inference.

**Step 3 — Geo-Stamping and CMMS Integration**
Every detection is stamped with its kilometer-point position (via GPS Master Clock pulse + odometer), stored in a PostgreSQL defect database, and surfaced on the CMMS dashboard. Severity levels (P1–P4) automatically generate work orders. P1 (imminent derailment risk) triggers an OCC alarm and automatic notification to the maintenance manager via TETRA radio.

### Technology Stack
```
Python 3.11 · PyTorch 2.x · Ultralytics YOLOv8 · OpenCV · 
PostgreSQL · FastAPI · NVIDIA CUDA 12 · RHEL 9
```

### Implementation Phases
| Phase | Duration | Activity |
|-------|----------|----------|
| 1 | Months 1–3 | Collect & label 50,000+ defect images from existing inspection footage |
| 2 | Months 4–6 | Train YOLOv8 + ResNet50; tune per-class thresholds |
| 3 | Months 7–9 | Camera hardware procurement & installation on inspection car |
| 4 | Months 10–12 | Shadow mode alongside human inspectors; sign-off; go-live |

### Server Requirements
- 1× GPU server: NVIDIA A100 40 GB (or dual RTX 4090) + 128 GB RAM + NVMe storage
- Runs on existing RHEL 9 OCC infrastructure

### Risk Assessment
| Risk | Level | Mitigation |
|------|-------|-----------|
| Data privacy | Low | No passenger images; tunnel & rail footage only |
| Model drift | Medium | Quarterly re-training as rail wear patterns evolve |
| Safety dependency | High | Advisory mode only; human engineer approves P1 track closures — AI does not autonomously stop trains |

---

## Application 2: Bogie Diagnostics — Rolling Stock Anomaly Detector

### Overview
**Type:** Unsupervised Deep Learning · **Model:** LSTM Autoencoder + 1D-CNN · **Data Source:** VOBC sensor streams

Continuously monitors ~120 sensor channels per train — vibration, motor currents, brake pressure, temperatures — to detect developing mechanical failures 3 to 14 days before they would cause a breakdown.

### Key Metrics
- Sensor channels monitored: ~120 per train consist
- Vibration sampling rate: 1 kHz (accelerometers on bogies)
- Alert lead time: 3–14 days before predicted failure
- Latency: health score updated every 30 seconds

### How It Works

**Step 1 — Sensor Data Tapping (Read-Only)**
The VOBC already streams sensor data over the CBTC Wi-Fi/LTE-M link. A read-only mirror of this data bus is established at the OCC (SPAN port or dedicated OPC-UA feed). Apache Kafka ingests the stream and distributes it to consumer workers without any write-back to the safety-critical VOBC — preserving RTOS certification.

Sensor groups captured:
- Bogie bearing vibration (3-axis accelerometers, 1 kHz)
- Traction motor phase currents (3-phase, 100 Hz)
- Motor winding temperatures
- Brake cylinder pressure
- Wheel flat acoustic signature (microphone, 4 kHz)
- Gearbox oil temperature
- Pantograph contact force

**Step 2 — LSTM Autoencoder (Unsupervised)**
The model is trained exclusively on data from healthy trains — no labeled fault data is required, which is a key advantage in a new system like Aqua Line where fault history is limited.

The LSTM Autoencoder learns to reconstruct 10-second sliding windows of all sensor channels. When a bearing begins to degrade, its vibration signature deviates from normal patterns. The reconstruction error (MSE) rises above a trained threshold, generating an anomaly score.

A separate 1D-CNN branch runs on high-frequency acoustic data to detect wheel flat events (short-duration impulse patterns that LSTM would average away).

**Step 3 — Health Scoring and Action**
Each train receives a rolling health score (0–100) refreshed every 30 seconds:
- Score 100–70: Normal operations
- Score 70–50: Maintenance advisory → CMMS notification
- Score 50–30: ATS flagged → depot inspection at next opportunity
- Score < 30: OCC alarm → train withdrawn from service at next terminus

### Technology Stack
```
Python · PyTorch / TensorFlow · Apache Kafka · InfluxDB (time-series DB) · 
Grafana (dashboard) · scikit-learn · RHEL 9
```

### Implementation Phases
| Phase | Duration | Activity |
|-------|----------|----------|
| 1 | Months 1–2 | Kafka pipeline from VOBC data bus to OCC InfluxDB |
| 2 | Months 3–5 | 3-month healthy-data collection period; autoencoder training |
| 3 | Months 6–7 | Threshold calibration; Grafana live dashboard deployment |
| 4 | Months 8–12 | Shadow operations alongside technicians; feedback loop refinement |

### Risk Assessment
| Risk | Level | Mitigation |
|------|-------|-----------|
| Integration safety | High | All VOBC taps must be strictly read-only; no write path; reviewed by Alstom |
| False positives | Medium | Threshold calibration; alert fatigue degrades technician trust — tune carefully |
| Data volume | Low | InfluxDB handles 1 kHz sensor data efficiently with compression |

---

## Application 3: Crowd Safety — Real-Time Platform Density Monitor

### Overview
**Type:** Computer Vision · **Model:** YOLOv8 + CSRNet density estimation · **Data Source:** Existing IP-CCTV feeds

Processes live HD camera feeds from all 27 stations to count passengers on platforms, detect safety-line zone violations, and trigger automated PIDS alerts and staff notifications when crowding thresholds are exceeded.

### Key Metrics
- Safety density threshold: 4 persons/m² (WHO crowd safety standard)
- Alert latency: <2 seconds from camera frame to OCC notification
- Hardware cost: Reuses existing CCTV infrastructure — only GPU server addition required

### How It Works

**Step 1 — RTSP Feed Integration**
All IP-CCTV cameras already stream H.264 video over RTSP/ONVIF on the FOTS backbone. The Crowd Safety application opens RTSP connections to each camera (read-only, no disruption to security recording) and assigns each feed to a GPU inference worker on the OCC server.

**Step 2 — Two-Model Computer Vision Stack**
- Model A — YOLOv8n (nano): Detects and counts individual passenger head bounding boxes per frame at 30 fps. Works well at densities below ~3 persons/m².
- Model B — CSRNet density regression: At high crowd densities where individual detection fails (bodies overlap, occlusion increases), a crowd density map CNN estimates local persons/m² across the platform area. The two models are combined: individual detection at low density, density regression at high density, with a smooth transition.

A homography transform (calibrated per camera using station CAD floor plans) converts pixel-space counts to real-world density values in persons/m².

**Step 3 — Zone-Based Safety Alerting**
A station admin GUI allows configuration of safety zones (polygons) per camera view:
- Platform edge zone (yellow line area)
- Escalator entrance zone
- Exit bottleneck zone

If any passenger bounding box enters the platform edge zone → immediate P1 alert to station master TETRA, automated PIDS audio announcement ("Please step back from the platform edge"), and OCC security console notification — all within 2 seconds.

If platform density exceeds 4/m² → P2 alert with recommendation to reverse escalator direction to reduce inflow.

### Technology Stack
```
Python · Ultralytics YOLOv8 · CSRNet (PyTorch) · TensorRT (optimized inference) · 
OpenCV · RTSP/ONVIF · Redis pub/sub (alert bus) · React (OCC dashboard)
```

### Implementation Phases
| Phase | Duration | Activity |
|-------|----------|----------|
| 1 | Months 1–2 | Camera inventory audit; RTSP stream integration test |
| 2 | Months 3–4 | Safety zone polygon configuration per station; model deployment |
| 3 | Months 5–6 | OCC dashboard build; PIDS + TETRA alert integration |
| 4 | Months 7–9 | Escalator direction control loop integration; full go-live |

### Risk Assessment
| Risk | Level | Mitigation |
|------|-------|-----------|
| Hardware cost | Low | Reuses all existing CCTV hardware |
| Lighting variance | Medium | Test model under emergency lighting states; underground stations have controlled lighting |
| Privacy / DPDP Act 2023 | High | Video analytics of passengers requires MMRCL legal review; faces must be blurred (anonymization preprocessing layer) before any storage or logging |

---

## Application 4: Eco-ATO — Reinforcement Learning Speed Profile Optimizer

### Overview
**Type:** Reinforcement Learning · **Model:** Deep Q-Network (DQN) · **Data Source:** ATS journey logs + track topology

A Deep Q-Network agent learns the optimal speed-time curve for every inter-station segment — when to accelerate hard, when to coast, and when to apply regenerative braking — to maximize energy recovery while meeting schedule adherence targets. Delivers 15–20% traction energy savings.

### Key Metrics
- Traction energy saving: 15–20% vs. standard ATO profile
- Decision frequency: 1 Hz (speed command updated every second)
- Training environment: Physics-accurate simulation of 33.5 km Aqua Line

### How It Works

**Step 1 — Build the Simulation Environment**
A physics simulator of the entire Aqua Line is constructed using:
- Track gradient profile for all segments (from civil engineering surveys)
- Speed limit profile per segment (from ATS configuration)
- Alstom train mass, traction curve, regenerative braking characteristics
- Station dwell time distributions (from ATS logs)
- Headway gap distributions (from ATS logs)

The simulator runs at 10,000× real-time on the OCC CPU cluster, allowing the agent to experience millions of virtual trips in hours.

**Step 2 — Deep Q-Network Agent**
State vector (per 1-second timestep):
```
[current_speed, distance_to_next_station, track_gradient_ahead_500m,
 headway_gap_to_train_ahead, schedule_slack_seconds, 
 regenerative_braking_capacity, current_segment_speed_limit]
```

Action space: {full_accelerate, partial_accelerate, cruise, coast, service_brake, emergency_brake}

Reward function:
```
reward = +α × energy_recovered_regenerative
       - β × |schedule_deviation_seconds|
       - γ × passenger_jerk_penalty (acceleration rate of change)
       - δ × headway_violation_penalty
```

The DQN learns a policy that arrives on-time, comfortably, with minimum net energy draw from the grid.

**Step 3 — Deployment as ATO Advisory Layer**
The trained DQN policy is exported as an ONNX model. It runs as a co-process alongside the ATO, receiving the state vector from the ATS data bus and outputting recommended speed setpoints. Crucially, it is advisory only — it does not replace ATP safety limits. This means no RDSO re-certification is required for the RL layer itself.

### Technology Stack
```
Python · Stable-Baselines3 (RL framework) · PyTorch · 
Custom OpenAI Gym environment · ONNX export · 
C++ inference wrapper (ATO integration) · PostgreSQL
```

### Implementation Phases
| Phase | Duration | Activity |
|-------|----------|----------|
| 1 | Months 1–3 | Build track physics simulation; collect 12-month ATS journey logs |
| 2 | Months 4–7 | DQN training + hyperparameter search in simulation |
| 3 | Months 8–10 | Shadow deployment alongside live ATO; energy measurement logging |
| 4 | Months 11–14 | A/B comparison trips; formal Alstom system integration agreement; go-live |

### Risk Assessment
| Risk | Level | Mitigation |
|------|-------|-----------|
| Safety | Low | RL layer is strictly advisory; ATP retains all safety authority |
| Simulation fidelity | Medium | Monsoon-season rail friction varies; sim must model wet rail conditions |
| Alstom interface access | Medium-High | ATO setpoint API requires formal integration agreement under Alstom Urbalis 400 protocols |

---

## Application 5: HVAC Optimizer — Predictive Station Cooling Controller

### Overview
**Type:** Time-Series LSTM · **Model:** Multi-variate LSTM + Model-Predictive Control · **Data Source:** SCADA ECS + AFC + Weather

Forecasts heat load for each of the 27 stations 60 minutes ahead and pre-conditions chillers and AHUs accordingly — avoiding the reactive, energy-wasteful approach of waiting for temperature deviation before adjusting cooling. Target: 25% reduction in ECS electricity consumption.

### Key Metrics
- ECS energy saving: ~25% vs. static chiller setpoint operation
- Forecast horizon: 60 minutes per station
- Update frequency: Every 5 minutes (re-forecast using latest AFC tap data)

### How It Works

**Input Features (per station, 5-minute intervals):**
1. Outdoor dry-bulb temperature + relative humidity (local weather station, stored offline)
2. Predicted incoming passenger volume (from Demand Predictor App 9)
3. Train arrival schedule from ATS (trains and passengers inject significant heat)
4. Current chiller duty cycle and return-air temperature from SCADA
5. Time-of-day embedding and day-of-week indicator
6. Monsoon season flag (affects outdoor air enthalpy)

**Model: 27 Individual LSTM Networks**
A separate LSTM model is trained per station because each has unique underground geometry, platform depth, and traffic pattern. Input: 60-minute rolling history of all features. Output: predicted station dry-bulb temperature at T+15, T+30, and T+60 minutes.

A Model-Predictive Control (MPC) layer uses the temperature forecast to solve for the minimum chiller load that maintains the station within comfort setpoint (24°C ± 1°C) without pre-heating the space unnecessarily.

**SCADA Write-Back**
The optimized chiller setpoints are written to the ECS SCADA PLC via BACnet/OPC-UA protocol. This is a closed-loop deployment. Station masters can override via HMI at any time. The system degrades gracefully to static setpoints if the LSTM inference server is unavailable.

### Technology Stack
```
Python · TensorFlow/Keras (LSTM) · scikit-learn · 
BACnet/OPC-UA adapter · InfluxDB · Grafana · 
SCADA integration middleware
```

### Implementation Phases
| Phase | Duration | Activity |
|-------|----------|----------|
| 1 | Months 1–3 | Pull 12-month SCADA historian data; ECS equipment audit |
| 2 | Months 4–6 | Train 27 LSTM models; cross-validation per station |
| 3 | Months 7–9 | MPC layer build; BACnet/OPC-UA SCADA write-back integration |
| 4 | Months 10–12 | Pilot at 3 stations; independent energy audit; phased full rollout |

---

## Application 6: SCADA Sentinel — Cyber & Electrical Anomaly Detector

### Overview
**Type:** Unsupervised + Supervised ML · **Model:** Isolation Forest + Random Forest · **Data Source:** SCADA historian + network SPAN tap

Two-module security system: Module A monitors traction substation electrical health to detect transformer faults and partial discharge before protection relay trips. Module B monitors air-gapped CBTC/SCADA network packets to detect unauthorized commands or intrusion activity.

### Key Metrics
- Electrical anomaly detection latency: <1 second from waveform anomaly
- Network intrusion detection latency: <500 ms from packet to alert
- SCADA channels monitored: 1000+ (voltage, current, frequency per substation)

### How It Works

**Module A — Traction Substation Health (Electrical)**
High-frequency voltage and current waveforms (10 kHz sampling) from all traction substations are ingested from the SCADA historian (OSIsoft PI or equivalent). An Isolation Forest is trained on 6 months of normal waveform data. It detects:
- Partial discharge events in power transformers (spiky high-frequency content)
- Harmonic distortion indicating transformer saturation (THD > threshold)
- Insulation resistance drops in gas-insulated switchgear
- Busbar overcurrent precursors before protection relay trip

**Module B — Network Intrusion Detection (Cyber)**
A passive SPAN port on the air-gapped CBTC/SCADA Ethernet switch mirrors all packets to the Sentinel server without any possibility of network injection from the monitoring system. A Random Forest classifier, trained on labeled normal Modbus/DNP3/IEC 61850 protocol traffic, flags:
- Unauthorized Modbus function codes (e.g., write to read-only coils)
- Unexpected source/destination device addresses
- Command timing anomalies (replay attack signatures)
- Unusual message rates (DoS precursors)

Since the network is air-gapped, any anomaly carries a very high confidence of either insider threat or compromised hardware. All alerts route to the CSOC (Cyber Security Operations Center).

### Technology Stack
```
Python · scikit-learn (Isolation Forest, Random Forest) · 
Zeek Network IDS · OSIsoft PI historian API · 
Elasticsearch + Kibana (alert management) · RHEL 9
```

### Implementation Phases
| Phase | Duration | Activity |
|-------|----------|----------|
| 1 | Months 1–2 | Passive SPAN tap physical installation; SCADA historian API connection |
| 2 | Months 3–5 | Baseline electrical data collection; Isolation Forest training |
| 3 | Months 6–7 | Network classifier training on labeled protocol capture logs |
| 4 | Months 8–10 | CSOC dashboard integration; alert escalation workflow; go-live |

---

## Application 7: Parts Forecaster — ERP Inventory Demand Predictor

### Overview
**Type:** Time-Series Forecasting · **Model:** Meta Prophet + LSTM · **Data Source:** Oracle ERP + CMMS

Predicts the quantity and timing of spare parts consumption for every SKU over a 90-day horizon and auto-populates draft purchase requisitions in Oracle ERP. Targets 30–40% reduction in excess inventory capital while eliminating critical stockout events.

### Key Metrics
- Forecast horizon: 90 days per SKU per asset class
- Target inventory reduction: 30–40%
- ERP integration: Oracle E-Business Suite via REST API

### How It Works

**Data Sources:**
- Oracle ERP: historical goods receipts, issue-to-maintenance transactions, supplier lead times, unit costs, existing stock levels
- CMMS: work orders, failure codes, asset age, preventive maintenance schedule (future demand signal)
- Bogie Diagnostics (App 2): predicted component failure probability → automatic demand uplift for relevant SKUs

**Model: Hierarchical Forecasting**
- Meta Prophet handles trend and seasonality decomposition for each SKU — capturing monsoon-season wear variations and annual maintenance cycles.
- For complex SKUs (brake pads, wheel flanges) where consumption is driven by operational intensity, an LSTM adds exogenous variables: total passenger-km run, heat season, and CMMS-predicted maintenance volume in the forecast window.
- A statistical safety stock formula using the model's own MAPE (forecast error) sets reorder points dynamically.

**Oracle ERP Integration**
Model outputs are written to Oracle iProcurement as draft purchase requisitions. A procurement officer reviews and approves. A forecast accuracy dashboard (MAPE per SKU, plotted over rolling 90-day windows) enables continuous quality monitoring and triggers automated re-training when accuracy drops below threshold.

### Technology Stack
```
Python · Meta Prophet · TensorFlow (LSTM) · 
Oracle EBS REST API · PostgreSQL · 
Apache Airflow (scheduling) · Streamlit (accuracy dashboard)
```

### Implementation Phases
| Phase | Duration | Activity |
|-------|----------|----------|
| 1 | Months 1–2 | Oracle ERP + CMMS data extraction; SKU taxonomy review |
| 2 | Months 3–5 | Prophet baseline trained per SKU family; accuracy benchmarking |
| 3 | Months 6–7 | LSTM layer for complex SKUs; accuracy tracking dashboard |
| 4 | Months 8–10 | Oracle write-back integration; procurement team UAT; go-live |

---

## Application 8: Digital Twin — Infrastructure Lifespan Simulation Engine

### Overview
**Type:** Survival Analysis + Ensemble ML · **Model:** Cox PH + XGBoost + Monte Carlo · **Data Source:** CAMS + CMMS + ATS + SCADA

Builds a probabilistic digital twin of every MMRCL infrastructure asset (10,000+ items) and simulates their degradation under real operating loads. Outputs a 10-year CAPEX replacement forecast with confidence intervals, replacing the current calendar-based replacement schedule.

### Key Metrics
- Assets modelled: 10,000+ (track sections, escalators, ventilation fans, transformers, signals)
- Planning horizon: 10-year CAPEX forecast
- Simulation runs: 10,000 Monte Carlo scenarios overnight on OCC server

### How It Works

**CAMS Data Integration**
Every CAMS asset record is enriched with operational telemetry:
- Track sections: train passages per day (ATS), rail temperature cycles, tonnage (from train weight × trips)
- Escalators: trip count, start/stop cycles, current draw (SCADA)
- Ventilation fans: run-hours, vibration signatures (if sensor-equipped)
- Traction transformers: load factor, temperature cycling, age

**Cox Proportional Hazards Survival Model**
Cox PH models the time-to-failure probability distribution for each asset class. The hazard function incorporates asset age, cumulative loading, and maintenance history. This is supplemented by an XGBoost model that adds non-linear interactions between operational variables — for example, transformer load factor × ambient temperature × age is a better predictor than any individual variable.

**Monte Carlo CAPEX Simulation**
10,000 scenario runs overnight on the OCC server cluster. Each run samples from failure probability distributions and simulates which assets fail in each of the next 10 years, computing total replacement cost. The output is a probability distribution of annual CAPEX spend — far more useful for finance planning than a deterministic schedule.

**Output: Prioritized Replacement List**
Assets are ranked by: P(failure before next scheduled maintenance) × replacement cost × passenger-impact severity. Finance teams see an interactive dashboard showing expected replacement spend ± confidence interval per year, broken down by asset class.

### Technology Stack
```
Python · lifelines (Cox PH survival analysis) · XGBoost · 
NumPy/SciPy (Monte Carlo) · Oracle CAMS DB · 
Apache Airflow · Apache Superset / Power BI (dashboards)
```

### Implementation Phases
| Phase | Duration | Activity |
|-------|----------|----------|
| 1 | Months 1–3 | CAMS + CMMS full data extraction; asset taxonomy clean-up |
| 2 | Months 4–6 | Survival models trained per asset class; cross-validation |
| 3 | Months 7–9 | Monte Carlo engine build; CAPEX dashboard |
| 4 | Months 10–12 | Finance team UAT; integration into annual budget planning cycle |

---

## Application 9: Demand Predictor — AFC-Based Passenger Flow Forecaster

### Overview
**Type:** Gradient Boosting + Graph Neural Network · **Model:** XGBoost + GNN ensemble · **Data Source:** AFC tap-in/out logs + weather + events calendar

Processes every NCMC AFC gate event to forecast passenger demand at each of the 27 stations, 30–60 minutes ahead. Feeds the OCC headway advisory system, the Crowd Safety app (App 3), and the HVAC Optimizer (App 5).

### Key Metrics
- Forecast horizon: 60 minutes per station per direction
- Re-forecast frequency: Every 5 minutes on rolling window
- Input features: 40+ per station per timestep

### How It Works

**Feature Engineering from AFC Data**
Every NCMC tap-in/out event is aggregated into 5-minute windows per station, per direction. Additional features:
- Day-of-week + public holiday flags
- Monsoon season indicator
- Local events calendar (IPL matches, concerts, exhibitions) — stored as a local JSON database, updated by staff
- Outdoor temperature and rainfall from local weather station (stored offline, no internet)
- Adjacent station demand (spatial spillover signal)

**XGBoost Baseline Model**
XGBoost handles the tabular, station-level features efficiently and serves as the production baseline. Trained on 2+ years of AFC history, it achieves strong accuracy for routine days.

**Graph Neural Network Extension**
A Graph Neural Network (PyTorch Geometric, running fully offline) represents the 27 stations as nodes and inter-station passenger flows as edges. It captures spatial dependencies that XGBoost cannot: if BKC station surges due to a cricket match at Wankhede, the GNN models the delayed secondary surge at neighboring stations as fans disperse. The XGBoost + GNN ensemble outperforms either model alone, particularly on event days.

**OCC Headway Advisory**
When forecast demand at any station exceeds 90% of platform capacity within 30 minutes, the system pushes a headway reduction recommendation to the ATS operator console. During planned events, the system runs in event-mode using pre-configured crowd ingress profiles.

### Technology Stack
```
Python · XGBoost · PyTorch Geometric (GNN) · 
Apache Kafka · PostgreSQL · FastAPI · 
React (OCC dashboard widget)
```

### Implementation Phases
| Phase | Duration | Activity |
|-------|----------|----------|
| 1 | Months 1–2 | AFC log full extraction; 2-year historical dataset construction |
| 2 | Months 3–4 | Feature engineering pipeline; XGBoost baseline training |
| 3 | Months 5–7 | Station graph construction; GNN training; ensemble validation |
| 4 | Months 8–10 | ATS OCC integration; event-mode profiles; App 3 & 5 feed; go-live |

---

## Application 10: Kiosk LLM — Offline Multilingual Passenger Assistant

### Overview
**Type:** Small Language Model + RAG · **Model:** Gemma 2B / Llama 3.2 3B (4-bit quantized) · **Data Source:** MMRCL knowledge base (timetables, fares, maps, tourism)

Deploys a fully offline conversational AI assistant on station kiosks. Passengers ask questions in Marathi, Hindi, or English via touchscreen or voice, and receive accurate grounded answers about timetables, fares, connections, lost & found, and local attractions — with zero internet dependency.

### Key Metrics
- Languages: Marathi, Hindi, English (auto-detected)
- Response time: <3 seconds on CPU-only mini-PC (no GPU needed)
- Internet requirement: Zero — completely air-gapped
- Kiosk hardware: Standard Intel Core i7 mini-PC (₹40,000–60,000 per unit)

### How It Works

**Model Selection**
Google Gemma 2B or Meta Llama 3.2 3B, quantized to 4-bit precision (GGUF format) using llama.cpp. This produces a ~1.5 GB model file that runs at 15–20 tokens/second on a standard CPU mini-PC — sufficient for smooth conversational responses. The model is fine-tuned offline on an MMRCL-specific question-answer dataset of ~5,000 pairs covering:
- Timetable and first/last train queries
- Fare calculation and card top-up procedures
- Lost & found filing process
- Accessible route guidance
- Multi-modal connections to BEST buses and local trains (WR/CR/Harbor)
- Tourist attractions near each of the 27 stations

**RAG Pipeline (Retrieval-Augmented Generation)**
A local ChromaDB vector database stores embeddings of all MMRCL source documents:
- Current timetables (updated nightly from OCC server push)
- Complete fare matrix
- Station maps and accessibility guides
- Local tourism data per station
- Emergency and safety procedures

When a passenger asks a question, the query is embedded using a local sentence-transformer model (all-MiniLM-L6-v2, 80 MB, runs on CPU), the top-3 relevant document chunks are retrieved, and injected into the LLM context window. This ensures every answer is grounded in real MMRCL data, not hallucinated.

**Multilingual Pipeline**
1. Input: Touchscreen keyboard (Devanagari + English) or voice (Whisper-tiny model, offline ASR, 39 MB)
2. Language detection: fastText language identification (3 MB model, <5 ms)
3. LLM inference: Response generated in detected language
4. Output: Text on screen + optional voice (Coqui TTS with Indian language phoneme support)
5. Escalation: Physical "Call Staff" button connects to nearest station master via TETRA radio

Timetable updates are pushed from the OCC server to each kiosk nightly via the local FOTS intranet — the vector DB is re-indexed automatically, keeping answers current without any internet connection.

### Technology Stack
```
llama.cpp · Gemma 2B / Llama 3.2 3B (GGUF 4-bit) · 
ChromaDB (vector DB) · sentence-transformers · 
Whisper-tiny (offline ASR) · Coqui TTS · 
fastText (language detection) · FastAPI · React (kiosk UI)
```

### Implementation Phases
| Phase | Duration | Activity |
|-------|----------|----------|
| 1 | Months 1–2 | Compile MMRCL knowledge base; create 5,000-pair QA fine-tune dataset |
| 2 | Months 3–4 | LLM fine-tuning + RAG pipeline build; multilingual accuracy testing |
| 3 | Months 5–6 | Kiosk hardware selection and procurement; ASR + TTS integration |
| 4 | Months 7–9 | Pilot at 3 stations; passenger feedback collection; refinement; full rollout |

### Risk Assessment
| Risk | Level | Mitigation |
|------|-------|-----------|
| Infrastructure cost | Low | No GPU needed; standard mini-PC per station |
| Hallucination | Medium | RAG grounding reduces errors significantly; mandatory staff escalation button |
| Content freshness | Medium | Nightly timetable push from OCC; stale data is the primary failure mode — monitor re-indexing success |

---

## Master Summary Matrix

| # | Application | AI Model Family | Primary Data Source | Estimated Savings / Benefit | Server Requirements |
|---|-------------|----------------|--------------------|-----------------------------|---------------------|
| 1 | Track Vision | CNN (YOLOv8 + ResNet) | Inspection cameras | Eliminates manual inspection; catches P1 defects | GPU (A100 / RTX 4090) |
| 2 | Bogie Diagnostics | LSTM Autoencoder | VOBC sensor streams | 3–14 day failure advance warning | CPU cluster + InfluxDB |
| 3 | Crowd Safety | YOLOv8 + CSRNet | Existing IP-CCTV | Prevents stampedes; <2s alert | GPU (same as App 1) |
| 4 | Eco-ATO | Deep Q-Network (RL) | ATS journey logs | 15–20% traction energy saving | CPU cluster (sim training) |
| 5 | HVAC Optimizer | LSTM + MPC | SCADA ECS + AFC | ~25% cooling energy saving | CPU server |
| 6 | SCADA Sentinel | Isolation Forest + RF | SCADA + network packets | Substation fault + cyber intrusion detection | CPU server |
| 7 | Parts Forecaster | Prophet + LSTM | Oracle ERP + CMMS | 30–40% excess inventory reduction | CPU server |
| 8 | Digital Twin | Cox PH + XGBoost | CAMS + CMMS + telemetry | 10-year CAPEX optimization | CPU cluster (Monte Carlo) |
| 9 | Demand Predictor | XGBoost + GNN | AFC gate logs | 60-min station demand forecast for OCC | CPU server |
| 10 | Kiosk LLM | Quantized LLM + RAG | MMRCL knowledge base | 24/7 multilingual passenger assistance | Mini-PC per station (no GPU) |

---

## Recommended Implementation Sequence

### Phase A — Quick Wins (Months 1–6)
Start with applications that reuse existing infrastructure and have no safety-critical integration:
- **App 3 (Crowd Safety):** Existing CCTV feeds; adds immediate passenger safety value
- **App 7 (Parts Forecaster):** Oracle ERP data already available; financial ROI is measurable
- **App 10 (Kiosk LLM):** Independent mini-PC; no SCADA or ATS integration needed

### Phase B — Operational Intelligence (Months 6–12)
- **App 2 (Bogie Diagnostics):** Read-only VOBC data tap; maintenance team training
- **App 9 (Demand Predictor):** AFC data pipeline; feeds into App 3 and App 5
- **App 6 (SCADA Sentinel):** Passive network tap; CSOC integration

### Phase C — Advanced Optimization (Months 12–18+)
- **App 1 (Track Vision):** Requires camera hardware procurement
- **App 5 (HVAC Optimizer):** Requires 12 months of baseline SCADA data first
- **App 8 (Digital Twin):** Requires CAMS data quality clean-up
- **App 4 (Eco-ATO):** Requires Alstom formal integration agreement

---

## Common Server Infrastructure for All Applications

All 10 applications can run on the following on-premise server configuration at the OCC (Aarey Depot) — no cloud dependency:

```
Primary AI Server Cluster (OCC, Aarey Depot):
- 2× GPU Compute Nodes: NVIDIA A100 40GB or 2× RTX 4090 per node
  (shared by Apps 1, 3; training workloads for Apps 2, 4, 5)
- 4× CPU Compute Nodes: Dual Intel Xeon Platinum, 256 GB RAM each
  (inference for Apps 2, 4, 5, 6, 7, 8, 9)
- Storage: All-flash NVMe array, 100 TB (CCTV buffer, sensor time-series, model artifacts)
- Database Tier: InfluxDB (time-series), PostgreSQL (structured), ChromaDB (vector)
- Orchestration: Apache Kafka (streaming), Apache Airflow (batch scheduling)
- OS: Red Hat Enterprise Linux 9 (consistent with existing ATS/OCC servers)

Station Kiosks (App 10 only):
- Intel Core i7 mini-PC, 32 GB RAM, 256 GB SSD
- No GPU required
- Connected to OCC via FOTS intranet (nightly update push only)
```

All servers are air-gapped from passenger Wi-Fi and external internet. Data flows only within the existing FOTS fiber backbone network.

---

*Prepared for MMRCL IT Department — Offline AI Implementation Assessment*
*Based on Mumbai Metro Line 3 (Aqua Line) Technical Systems Blueprint*
