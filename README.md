# Mohanagar 🇧🇩

### AI-Powered Urban Intelligence for Bangladesh

![Status](https://img.shields.io/badge/Status-In%20Development-yellow)
![Python](https://img.shields.io/badge/Python-3.x-blue)
![License](https://img.shields.io/badge/License-MIT-green)

---

## 🌆 About Mohanagar

**Mohanagar (মহানগর)** is an AI-powered urban intelligence platform designed to address real-world urban challenges in Dhaka, Bangladesh.

The name *Mohanagar* means "Metropolis" in Bengali, reflecting the ambition to build a smarter, safer, and more sustainable urban environment through artificial intelligence.

The project leverages Computer Vision, Machine Learning, and Deep Learning to develop practical solutions for contemporary urban problems.

## 🎯 Project Vision

To build an intelligent and scalable AI ecosystem that contributes to solving urban challenges in Bangladesh.

## 🚀 Project Objectives

- Develop AI-powered solutions for real-world urban problems.
- Automate urban monitoring using Computer Vision.
- Provide data-driven insights for urban management.
- Support smarter infrastructure and transportation planning.
- Build scalable and production-ready AI systems.

## 🧩 Planned Modules

### 1. Smart Traffic Intelligence

- [ ] Vehicle detection and classification
- [ ] Multi-object tracking
- [ ] Vehicle counting
- [ ] Traffic congestion detection
- [ ] Vehicle speed estimation
- [ ] Lane-wise traffic analysis

### 2. Road Damage Detection

- [ ] Pothole detection
- [ ] Road crack detection
- [ ] Damage severity classification
- [ ] GPS-based damage mapping

### 3. Waterlogging Detection

- [ ] Waterlogging detection
- [ ] Water level estimation
- [ ] Risk level classification
- [ ] Affected area mapping

### 4. Smart Waste Management

- [ ] Garbage detection
- [ ] Waste classification
- [ ] Waste accumulation monitoring
- [ ] Cleaning priority estimation

### 5. Urban Safety Monitoring

- [ ] Illegal parking detection
- [ ] Pedestrian safety monitoring
- [ ] Restricted zone detection
- [ ] Automated incident alerts

## 🛠️ Proposed Tech Stack

| Category | Technology |
|---|---|
| Programming Language | Python |
| Computer Vision | OpenCV |
| Deep Learning | PyTorch |
| Object Detection | YOLO |
| Object Tracking | ByteTrack |
| Data Processing | NumPy, Pandas |
| Backend | FastAPI |
| Dashboard | Streamlit |
| Database | PostgreSQL |
| Experiment Tracking | MLflow |
| Containerization | Docker |
| Version Control | Git & GitHub |

## 🏗️ System Architecture

```text
       CCTV / Video / Image Input
                  |
                  v
        OpenCV Preprocessing
                  |
                  v
       AI Detection & Classification
                  |
                  v
          Object Tracking
                  |
                  v
        Intelligent Analytics
                  |
          +-------+-------+
          |               |
          v               v
       Database       FastAPI
                          |
                          v
                  Analytics Dashboard
```

## 📂 Proposed Project Structure

```text
Mohanagar/
│
├── data/
│   ├── raw/
│   └── processed/
│
├── models/
│
├── src/
│   ├── preprocessing/
│   ├── detection/
│   ├── tracking/
│   ├── analytics/
│   └── utilities/
│
├── notebooks/
├── api/
├── dashboard/
├── tests/
├── outputs/
│
├── requirements.txt
├── Dockerfile
├── .gitignore
├── LICENSE
└── README.md
```

## 🗺️ Development Roadmap

### Phase 1 — Computer Vision Fundamentals

- [ ] OpenCV video processing
- [ ] Image preprocessing
- [ ] Frame extraction
- [ ] Motion detection
- [ ] Contour detection
- [ ] Region of Interest (ROI)

### Phase 2 — Object Detection

- [ ] YOLO integration
- [ ] Vehicle detection
- [ ] Vehicle classification
- [ ] Custom dataset preparation
- [ ] Custom model training
- [ ] Model evaluation

### Phase 3 — Traffic Intelligence

- [ ] Multi-object tracking
- [ ] Vehicle counting
- [ ] Speed estimation
- [ ] Traffic density estimation
- [ ] Congestion classification
- [ ] Lane-wise analytics

### Phase 4 — Urban Problem Detection

- [ ] Road damage detection
- [ ] Waterlogging detection
- [ ] Garbage detection
- [ ] Illegal parking detection
- [ ] Geospatial analytics

### Phase 5 — Backend & Dashboard

- [ ] FastAPI integration
- [ ] PostgreSQL integration
- [ ] Interactive dashboard
- [ ] Real-time analytics
- [ ] Incident reporting system

### Phase 6 — MLOps & Deployment

- [ ] Docker containerization
- [ ] MLflow integration
- [ ] Dataset versioning with DVC
- [ ] CI/CD pipeline
- [ ] Cloud deployment
- [ ] Model monitoring

## 📊 Current Progress

**Status:** 🟡 In Development

**Current Focus:** Computer Vision fundamentals and initial traffic intelligence pipeline.

The project is being developed incrementally, starting with offline video processing before progressing toward real-time urban monitoring.

## 📈 Evaluation Metrics

The system will be evaluated using:

- Precision
- Recall
- F1-Score
- Mean Average Precision (mAP)
- Tracking Accuracy
- Vehicle Counting Accuracy
- Frames Per Second (FPS)
- Inference Latency

## 🌍 Expected Impact

Mohanagar aims to contribute to:

- Traffic congestion monitoring
- Urban infrastructure management
- Road safety improvement
- Environmental monitoring
- Smart city development
- Data-driven urban decision-making

## ⚙️ Installation

### 1. Clone the Repository

```bash
git clone https://github.com/vl-Arafat/Mohanagar.git
cd Mohanagar
```

### 2. Create a Virtual Environment

```bash
python -m venv venv
```

### 3. Activate the Environment

**Windows**

```bash
venv\Scripts\activate
```

**Linux / macOS**

```bash
source venv/bin/activate
```

### 4. Install Dependencies

```bash
pip install -r requirements.txt
```

*Installation and execution instructions will be updated as development progresses.*

## 🤝 Contributing

Contributions, suggestions, and feature requests are welcome.

1. Fork the repository.
2. Create a new feature branch.
3. Commit your changes.
4. Push your branch.
5. Open a Pull Request.

## ⚠️ Disclaimer

Mohanagar is an educational and research-oriented project.

The system's predictions are intended to support human decision-making and should not be treated as authoritative safety or traffic management decisions.

All third-party datasets and pretrained models remain subject to their respective licenses.

## 📜 License

This project is licensed under the MIT License. See the [LICENSE](LICENSE) file for details.

## 👨‍💻 Author

**Arafat Hosen**

AI/ML Enthusiast | Software Engineer @ IUT

- GitHub: [vl-Arafat](https://github.com/vl-Arafat)
- LinkedIn: [Arafat Hosen](https://www.linkedin.com/in/alarafathosen/)

---

<p align="center">

**Mohanagar - Intelligence for a Smarter Bangladesh. 🇧🇩**

*Inspired by 71 & 24.*

</p>
