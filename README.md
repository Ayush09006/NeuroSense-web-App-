# NeuroSense: Multi-Modal Parkinson's Detection System 🧠🔬

[![Version](https://img.shields.io/badge/version-2.1-blue.svg)](https://github.com/Ayush09006/NeuroSense-web-App-)
[![Django](https://img.shields.io/badge/Framework-Django%205.0-green.svg)](https://www.djangoproject.com/)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)

NeuroSense is an advanced, AI-powered diagnostic platform designed for the early detection and monitoring of Parkinson’s Disease. By leveraging deep learning and classical machine learning across four distinct diagnostic modalities, it provides a comprehensive assessment through both a web-based interface and a secure REST API.

---

## 🌟 Key Features

### 🖥️ Dual-Interface Access
- **Web Dashboard:** A responsive, user-friendly interface for patients and clinicians.
- **REST API:** Secure endpoints (JWT) for integration with mobile apps or third-party services.

### 🧪 Diagnostic Modalities
| Module | Technology | Input Type | Description |
| :--- | :--- | :--- | :--- |
| **Screening Quiz** | Random Forest | Questionnaire | 20-question clinical assessment for early symptoms. |
| **Spiral Analysis** | VGG16 (CNN) | Image (.png/jpg) | Analysis of handwriting tremors in spiral drawings. |
| **Voice Analysis** | MFCC + Random Forest | Audio (.wav) | Acoustic feature extraction to detect vocal impairment. |
| **Brain MRI Scan** | Custom CNN | MRI Scan (.jpg) | Deep learning analysis of structural brain changes. |

### 📈 Clinical Insights
- **Unified Risk Score:** A cumulative percentage calculated from all available assessments.
- **Specialist Locator:** Integrated Leaflet.js map to find neurologists within a 15km radius.
- **Secure Profiles:** JWT-based authentication with token blacklisting for enhanced security.

---

## 🛠️ Technology Stack

- **Backend:** Django 5.0, Django REST Framework (DRF)
- **Machine Learning:** TensorFlow/Keras, Scikit-learn, Joblib
- **Signal Processing:** Librosa (Audio), OpenCV (Image)
- **Frontend:** Vanilla JS, CSS3, HTML5, Leaflet.js (Maps)
- **Database:** SQLite (Development)
- **Security:** SimpleJWT (Stateless Auth)

---

## 📂 Project Structure

```text
.
├── detection_app/              # Core application logic
│   ├── api/                    # REST API serializers and views
│   ├── models/                 # Neural Network models (.h5)
│   ├── static/                 # CSS, JS, and Images
│   ├── templates/              # HTML dashboards and result pages
│   └── ...                     # ML models (.joblib, .pkl)
├── parkinson_detection_system/ # Project-wide settings and URLs
├── media/                      # User-uploaded files (excluded from Git)
├── manage.py                   # Django management script
├── requirements.txt            # Dependency list
├── rf_model_parkinson.pkl      # Voice analysis model
├── verify_system_script.py     # Automated system health check
└── interactive_api_test.py     # Interactive manual testing tool
```

---

## 🚀 Installation & Setup

### Prerequisites
- Python 3.10+
- FFmpeg (for audio processing)

### 1. Clone & Setup Environment
```bash
git clone https://github.com/Ayush09006/NeuroSense-web-App-
cd NeuroSense-web-App-
python -m venv .venv
source .venv/bin/activate  # Windows: .venv\Scripts\activate
```

### 2. Install Dependencies
```bash
pip install -r requirements.txt
```

### 3. Database Initialization
```bash
python manage.py migrate
```

### 4. Run the Application
```bash
python manage.py runserver
```
Access the dashboard at `http://127.0.0.1:8000/`.

---

## 🧪 Testing & Verification

We provide automated tools to ensure the system is fully operational.

- **System Health Check:**
  ```bash
  python verify_system_script.py
  ```
- **Interactive API Testing:**
  ```bash
  python interactive_api_test.py
  ```

---

## 📄 License
This project is licensed under the MIT License - see the LICENSE file for details.

## 🤝 Contributing
Contributions are welcome! Please open an issue or submit a pull request for any improvements.
 uploads are validated before processing.
*   **Media Isolation:** User files are stored in a dedicated `media/` directory.
