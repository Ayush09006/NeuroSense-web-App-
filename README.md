# NeuroSense 🧠🔬⚙️

> **The NeuroSense Ecosystem**: A unified platform for objective, real-time Parkinson's Disease tremor assessment, multi-modal diagnostic screening, and clinical patient monitoring.

---

## 🌐 System Architecture & Components

The NeuroSense ecosystem integrates hardware, mobile, and web components into a cohesive clinical tool:

```
                               ┌────────────────────────────────────────┐
                               │       ESP32 Wearable Glove Node        │
                               │  • MPU6050 IMU (Accel + Gyro)          │
                               │  • Analog EMG Muscle Sensor            │
                               │  • 50 Hz Sampling, 5 Hz WiFi Stream    │
                               └────────────────────────────────────────┘
                                                    │
                                         WiFi HTTP POST (JSON)
                                                    │
                                                    ▼
                               ┌────────────────────────────────────────┐
                               │      Django Biosensor API Backend      │
                               │        (NeuroSense-Hardware)           │
                               │  • live-streams sensor telemetry       │
                               │  • stores SQLite database records      │
                               └────────────────────────────────────────┘
                                         │                    │
                               Live Chart.js telemetry   REST API Endpoints
                                         │                    │
                                         ▼                    ▼
     ┌───────────────────────────────────────┐   ┌───────────────────────────────────────┐
     │      Live Doctor Dashboard (HTML)     │   │      React Native Mobile App (src/)   │
     │  • Real-time FFT Power Spectral charts│   │  • Companion patient app              │
     │  • UPDRS Tremor Severity Classifier   │   │  • Framework skeleton for diagnostic  │
     │  • Automated PDF report generator     │   │    voice, spiral, & MRI uploads       │
     └───────────────────────────────────────┘   └───────────────────────────────────────┘
                                                              │
                                                        REST API (JWT)
                                                              │
                                                              ▼
                               ┌────────────────────────────────────────┐
                               │   Multi-Modal Parkinson's Web App      │
                               │    (Neurosense-parkinson-only-web)     │
                               │  • Dual web & API secure interfaces    │
                               │  • 4 AI/ML screening diagnostic modules│
                               │  • Specialist locator (Leaflet.js)     │
                               └────────────────────────────────────────┘
```

The system is split into three main workspaces:
1. **[NeuroSense-Hardware-main](file:///c:/Users/Lenovo/OneDrive/Desktop/New%20folder/NeuroSense-Hardware-main)**: Hardware firmware (ESP32) and the clinician-facing real-time sensor API + dashboard.
2. **[Neurosense-parkinson-only-web](file:///c:/Users/Lenovo/OneDrive/Desktop/New%20folder/Neurosense-parkinson-only-web)**: Patient screening platform with ML models for Voice, Spiral Drawing, MRI, and Symptom Quiz diagnostics.
3. **[Neurosense-main-app](file:///c:/Users/Lenovo/OneDrive/Desktop/New%20folder/Neurosense-main-app)**: Mobile companion application boilerplate structured for React Native.

---

## 📂 Consolidated File Structure

```text
.
├── NeuroSense-Hardware-main/     # Biosensor Glove & Clinician Backend
│   ├── biosensor_api/            # Django app for live sensor data
│   │   ├── templates/            # Clinician dashboard & patient logs
│   │   └── serializers.py        # Serializers for incoming hardware JSON
│   ├── biosensor_backend/        # Project settings & URL routing
│   ├── manage.py                 # Django management CLI
│   ├── simulate_esp32.py         # Mock script sending biosensor payloads
│   ├── update_templates.py       # Helper utility for dashboard styling
│   └── README.md                 # Detailed hardware API documentation
│
├── Neurosense-parkinson-only-web/# AI Diagnostics Web Application
│   ├── detection_app/            # Deep learning & ML routing
│   │   ├── api/                  # JWT authenticated REST API endpoints
│   │   ├── models/               # Loaded VGG16/CNN models
│   │   ├── templates/            # Web interface (Quiz, Spiral, MRI pages)
│   │   └── ...                   # Trained weights (.pkl, .joblib)
│   ├── parkinson_detection_system/# Django configurations
│   ├── db.sqlite3                # Web local database
│   ├── requirements.txt          # Python packages for ML & signal processing
│   ├── verify_system_script.py   # System verification utility
│   ├── interactive_api_test.py   # CLI tool to test REST API endpoints
│   └── README.md                 # Deep-dive web diagnostics documentation
│
└── Neurosense-main-app/          # Mobile Companion Application
    ├── android/                  # Native Android configuration files
    ├── ios/                      # Native iOS configuration files
    ├── src/                      # React Native source folders
    │   ├── api/                  # API communication layer
    │   ├── components/           # Reusable UI controls
    │   ├── screens/              # Auth, Home, and Assessment screens
    │   └── modules/              # Speech & Spiral processing hooks
    └── __tests__/                # Testing suites
```

---

## ⚙️ Module 1: Wearable Biosensor Glove (`NeuroSense-Hardware-main`)

Designed to capture physical and electrical manifestations of Parkinsonian tremors.

### Hardware Configuration & Wiring
- **Microcontroller**: ESP32 Dev Board (Dual-core, WiFi enabled).
- **IMU**: MPU6050 6-axis Accelerometer & Gyroscope (sampling at 50 Hz, wired via I²C).
- **EMG**: Muscle activation electrode (analog signal processed via GPIO 32).

```
MPU6050 VCC  → ESP32 3.3V
MPU6050 GND  → ESP32 GND
MPU6050 SDA  → ESP32 GPIO 25
MPU6050 SCL  → ESP32 GPIO 26

EMG Signal   → ESP32 GPIO 32
EMG GND      → ESP32 GND
```

### Firmware Signal Pipeline
The ESP32 firmware applies a non-blocking 3-stage pipeline to the raw muscle activity:
1. **32-tap Moving Average Filter**: Smooths high-frequency ADC noise.
2. **IIR High-Pass Filter** ($\alpha=0.9274$): Eliminates baseline DC drift and motion artifacts.
3. **RMS Envelope Calculation**: Formulates muscle contraction intensity over a 1-second rolling buffer.

Data packets are transmitted every 200 ms (5 Hz transmission rate) to the Django ingestion API.

### Live Doctor Dashboard
- Renders live charts of Gyroscope, Accelerometer, and EMG signals using Chart.js.
- Computes Fast Fourier Transform (FFT) in the browser to isolate peak tremor frequency.
- Classifies tremors under the UPDRS (Unified Parkinson's Disease Rating Scale) scale:
  - **Grade 0**: No tremor ($<0.15\text{ m/s}^2$).
  - **Grade 1**: Slight ($0.15 - 0.50\text{ m/s}^2$).
  - **Grade 2**: Moderate ($0.50 - 2.00\text{ m/s}^2$).
  - **Grade 3/4**: Severe ($>2.00\text{ m/s}^2$).

---

## 🧠 Module 2: Multi-Modal Diagnostics (`Neurosense-parkinson-only-web`)

Provides comprehensive clinical assessments across four key diagnostic modes:

| Modality | Input Type | Model Architecture | Description |
| :--- | :--- | :--- | :--- |
| **Screening Quiz** | Questionnaire | Random Forest Classifier | Assesses 20 symptoms, demographic inputs, and lifestyle metrics. |
| **Spiral Handwriting** | Spiral Image (`.jpg`/`.png`) | VGG16 Transfer Learning (CNN) | Evaluates fine-motor tremors using drawing images. |
| **Acoustic Speech** | Audio File (`.wav`) | MFCC + Random Forest | Measures vocal tremor, shimmer, jitter, and frequency variables. |
| **Brain MRI Scan** | Brain Scan (`.jpg`) | Custom Deep CNN | Detects neurodegenerative patterns and structural changes. |

### Diagnostic Output & Specialist Finder
The system aggregates the four assessments to generate a **Unified Risk Score**. Patients with high risk scores are directed to the **Specialist Locator**, which uses Leaflet.js to pinpoint neurologists within a 15km radius using local coordinates.

---

## 📱 Module 3: Mobile Companion App (`Neurosense-main-app`)

The React Native mobile folder outlines the architecture for a cross-platform app to:
- Authenticate patients and sync histories using JWT.
- Provide step-by-step diagnostic modules:
  - **Voice Assessment**: Captures raw audio via native microphone modules.
  - **Spiral Drawing**: Allows patients to draw directly on the screen canvas.
  - **MRI Upload**: Takes photos of physical scans using the camera.
  - **Quiz Screen**: Delivers a mobile-optimized symptom survey.
- Connects directly to the consolidated backend API endpoints.

---

## 🚀 Setup & Running Locally

### Prerequisites
- Python 3.10+
- Node.js (for React Native mobile development)
- FFmpeg (required for voice audio processing)

### Part A: Running the Parkinson's Web App

1. Navigate to the directory:
   ```bash
   cd Neurosense-parkinson-only-web
   ```
2. Create and activate a virtual environment:
   ```bash
   python -m venv .venv
   # Windows:
   .venv\Scripts\activate
   # macOS/Linux:
   source .venv/bin/activate
   ```
3. Install dependencies:
   ```bash
   pip install -r requirements.txt
   ```
4. Perform database migrations:
   ```bash
   python manage.py migrate
   ```
5. Launch the local web server:
   ```bash
   python manage.py runserver 8000
   ```
   Access the dashboard at [http://127.0.0.1:8000](http://127.0.0.1:8000).

### Part B: Running the Hardware Backend

1. Open a new terminal and navigate to the directory:
   ```bash
   cd NeuroSense-Hardware-main
   ```
2. Activate your Python environment and install Django if necessary.
3. Run migrations and start the hardware API server:
   ```bash
   python manage.py migrate
   ```
   Since the Web App is on port `8000`, run this server on port `8080`:
   ```bash
   python manage.py runserver 8080
   ```
4. **Mocking ESP32 Telemetry**: If you do not have physical hardware wired, run the mock script to stream fake sensor payloads to the backend API:
   ```bash
   python simulate_esp32.py
   ```
