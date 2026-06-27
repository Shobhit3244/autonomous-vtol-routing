# 🏆 Bhu-Rakshak: Autonomous VTOL & Drone Relief Dispatch Engine

An intelligent, client-side 3D flight trajectory planning system engineered to automate emergency medical and relief supply routing across challenging Indian terrains during monsoon crises and industrial disasters.

Live Demo: [View Live Flight Dashboard](https://<YOUR-GITHUB-USERNAME>.github.io/<YOUR-REPO-NAME>/)

---

## 🚀 The Real-World Problem
During extreme weather events or localized logistical failures, traditional delivery networks collapse. Deploying drone relief payloads manually is highly error-prone, requiring operators to calculate aerodynamic constraints, evaluate complex terrain altimetry, and dynamically route around moving weather hazards under extreme pressure.

**Bhu-Rakshak** automates this pipeline entirely at the edge, determining safe flight profiles instantly within the browser.

---

## 🧠 Key Architecture & Features

### 📡 1st-Party Indian Data Grounding (Simulated)
* **ISRO Bhuvan Terrain Matrix:** Feeds real-time topographical elevation data to define the baseline terrain model and run terrain segmentation to guarantee safe, flat landing zones.
* **IMD (India Meteorological Department) Alerts:** Provides dynamic wind-shear velocities and high-precipitation cellular anomaly spheres to establish active no-fly boundary zones.

### 🤖 Multi-Agent Kinematic Pathing
* **Agent 1 (Telemetry Ingestor):** Parses geographic inputs and fetches critical local parameters.
* **Agent 2 (Spatial Compliance Auditor):** Evaluates terrain heights against safe flight thresholds.
* **Agent 3 (Kinematic Routing Engine):** Automatically computes optimal 3D spline trajectories (X, Y, Z coordinates) to deflect cleanly around weather hazards while minimizing power usage.

### 🎨 Immersive 3D Telemetry Grid
* Powered by a client-side visualization engine (HTML5 Canvas / Three.js).
* Renders real-time, dynamic paths tracing waypoint bypass mechanisms.
* Visualizes atmospheric hazard threat bubbles and terrain altimetry alerts natively.

---

## 🛠️ Technology Stack
* **Frontend UI:** Tailwind CSS (Modern dark-mode tactical command center theme)
* **Visualization Engine:** HTML5 Canvas API / Client-Side Vanilla JS Component Architecture
* **Deployment Engine:** GitHub Pages (Static hosting at the edge)
* **Core SDK Integration Layer:** Google GenAI / Gemini API Integration Matrix

---

## 📦 Rapid Deployment Instructions

To run this project locally or fork it for your own space:

1. Clone the repository:
   ```bash
   git clone [https://github.com/](https://github.com/)<YOUR-GITHUB-USERNAME>/<YOUR-REPO-NAME>.git