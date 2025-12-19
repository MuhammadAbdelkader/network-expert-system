# 🌐 Network Troubleshooting Expert System

## 📋 Project Overview

Network Troubleshooting Expert System is an intelligent rule-based diagnostic system designed to identify and resolve common network connectivity issues. Built using Python's Experta framework for forward-chaining inference with advanced conflict resolution, this system provides AI-powered network diagnostics through both command-line and graphical user interfaces.

## 🎯 Academic Context

**Course:** Intelligent Information Systems
**Department:** Information Systems
**Faculty:** Computers and Artificial Intelligence, Benha University
**Instructor:** Yousef Nader
**Doctor:** Mona Mohamed

## 👥 Development Team

- Mohamed Abdelkader
- Mohamed Ashraf
- Mohamed Fathy
- Osama Nasser
- Mohamed Abdallah

## ✨ Key Features

### 🔍 Intelligent Diagnosis
- **Advanced Rule-Based Expert System:** 10 comprehensive diagnosis rules with salience-based priority (10-100)
- **Conflict Resolution Mechanism:** Ensures only the highest-priority matching rule executes
- **Symptom Database:** 9 predefined network problem patterns with 8-parameter coverage
- **Real-time Analysis:** Instant diagnosis with guaranteed single diagnosis per session
- **Detailed Solutions:** Step-by-step troubleshooting guides with unique problem IDs

### 🖥️ User Interface
- **Modern Scrollable GUI:** Professional Tkinter-based interface
- **Dual Interface:** Command-line testing and full GUI diagnostic modes
- **Quick Test Feature:** Load predefined problem symptoms with one click
- **Professional Styling:** Color-coded status indicators and real-time feedback

### 📊 Technical Features
- **8 Symptom Parameters:** WiFi, Internet, DNS, Ping, Speed, Cable, IP Conflict, Router Lights
- **Input Validation:** Ensures all required fields are completed
- **JSON Export:** Diagnostic reports with timestamps and symptom data
- **Automated Testing:** Built-in test suite with pass/fail reporting
- **Modular Architecture:** Clean separation of Knowledge Base, Inference Engine, and Presentation

## 🏗️ System Architecture

### Core Components

**Knowledge Base Layer**
- **NetworkSymptom:** Fact class defining 8 network parameters
- **NetworkProblemDatabase:** Repository of 9 predefined problems

**Inference Engine Layer**
- **NetworkExpertSystem:** Rule-based inference using Experta framework
- 10 diagnosis rules with priority-based execution (salience 10-100)
- Conflict resolution using `NOT(Fact(diagnosed=True))` pattern
- Forward-chaining with dynamic fact matching

**Presentation Layer**
- **NetworkTroubleshootingGUI:** Tkinter interface with scrollable canvas
- Real-time validation and status updates
- Result visualization and JSON export
- Integrated help system

### Rule Priority Hierarchy

| Priority | Problem | ID | Key Symptom |
|----------|---------|-----|-------------|
| 100 | Router Power Failure | NET005 | router_lights='off' |
| 95 | IP Address Conflict | NET004 | ip_conflict='yes' |
| 90 | Ethernet Cable Issue | NET003 | cable_connected='no' |
| 85 | WiFi Disconnection | NET001 | wifi_connected='no' |
| 80 | Router Malfunction | NET006 | router_lights='blinking' |
| 75 | ISP Outage | NET007 | ping_high='yes' + internet='no' |
| 70 | DNS Failure | NET002 | dns='no' |
| 60 | Network Congestion | NET008 | slow_speed='yes' + ping_high='yes' |
| 50 | Normal Operation | NET000 | All systems nominal |
| 10 | Unknown Issue | NET999 | Catch-all |

## 🔧 Technology Stack

- **Python 3.9+** - Core language
- **Experta 1.9.4** - Expert system framework
- **Tkinter** - GUI framework (built-in)
- **JSON** - Data export
- **Datetime** - Timestamps
- **Jupyter Notebook** - Development environment

## 📦 Installation

### Prerequisites
```bash
Python 3.9+
pip package manager
```

### Quick Install
```bash
# Clone repository
git clone https://github.com/your-username/network-expert-system.git
cd network-expert-system

# Create virtual environment (optional)
python -m venv venv
source venv/bin/activate  # On Windows: venv\Scripts\activate

# Install dependencies
pip install experta
```

### Requirements File
```txt
experta==1.9.4
```

## 🚀 Usage Guide

### Running the Application

**Jupyter Notebook (Recommended)**
```bash
jupyter notebook network_expert_system.ipynb
```

Execute cells in order:
1. Import libraries
2. Define knowledge base (NetworkSymptom)
3. Load problem database (NetworkProblemDatabase)
4. Initialize expert system (NetworkExpertSystem)
5. Launch GUI (NetworkTroubleshootingGUI)

### Using the System

**Step 1: Input Symptoms**
Answer all 8 questions:
- WiFi connected? (Yes/No)
- Internet connectivity? (Yes/No)
- DNS working? (Yes/No)
- High ping/latency? (Yes/No)
- Slow internet speed? (Yes/No)
- Ethernet cable connected? (Yes/No)
- IP address conflict? (Yes/No)
- Router lights status? (Normal/Blinking/Off)

**Step 2: Diagnose**
- Click "🔍 Diagnose Network"
- Receive problem ID and detailed solution

**Step 3: Export (Optional)**
- Click "📋 Export Results"
- Save JSON report with timestamp

### Quick Test Feature

Load predefined problems:
1. Select from dropdown menu
2. Click "Load Problem Symptoms"
3. Click "Diagnose Network"

## 🧪 Testing & Validation

### Automated Tests

The system includes built-in tests for all 9 problem patterns:

```
============================================================
TESTING RULE MATCHING
============================================================
✓ PASS | WiFi Disconnection: Expected NET001, Got NET001
✓ PASS | Ethernet Cable: Expected NET003, Got NET003
✓ PASS | DNS Failure: Expected NET002, Got NET002
✓ PASS | IP Conflict: Expected NET004, Got NET004
✓ PASS | Router Power: Expected NET005, Got NET005
✓ PASS | Router Malfunction: Expected NET006, Got NET006
✓ PASS | ISP Outage: Expected NET007, Got NET007
✓ PASS | Network Congestion: Expected NET008, Got NET008
✓ PASS | Normal Operation: Expected NET000, Got NET000
============================================================
```

### Test Coverage
- ✅ Rule matching accuracy (9/9 patterns)
- ✅ Conflict resolution (single diagnosis guarantee)
- ✅ Input validation (all 8 fields)
- ✅ Export functionality
- ✅ Error handling

## 📊 Performance Metrics

- **Diagnosis Time:** < 0.5 seconds
- **Accuracy:** 100% (9/9 patterns)
- **Memory Usage:** < 30MB
- **GUI Response:** < 100ms
- **Test Success Rate:** 100%

## 📁 Project Structure

```
network-expert-system/
├── notebooks/
│   └── network_expert_system.ipynb
├── report/
│   └── project_report.pdf
├── README.md
└── requirements.txt
```

## 🎓 Academic Contributions

### Learning Outcomes
- Rule-based expert systems with forward-chaining inference
- Conflict resolution in inference engines
- Knowledge representation and fact encoding
- GUI design and user interaction
- Software testing and validation

### Technical Innovations
- Dual-layer conflict resolution (salience + diagnosed flag)
- 8-parameter diagnostic space for comprehensive coverage
- Dynamic fact declaration from GUI inputs
- Hierarchical 10-level priority system

## 🔮 Future Enhancements

- Machine learning integration for predictive diagnostics
- Real-time network monitoring
- Multi-language support (Arabic, English)
- Web-based platform with REST API
- Mobile applications (iOS/Android)
- Integration with network analysis tools

## 📄 License

This project is developed for academic purposes as part of the "Intelligent Information Systems" course at Benha University.

### Academic Use
- Educational purposes
- Research and study
- Non-commercial demonstrations

### Citation
```
Abdelkader, M., Ashraf, M., Fathy, M., Nasser, O., & Abdallah, M. (2025).
Network Troubleshooting Expert System: A Rule-Based Approach.
Intelligent Information Systems, Benha University.
```

## 🙏 Acknowledgments

- **Benha University** - Academic platform
- **Faculty of Computers and Artificial Intelligence** - Resources and support
- **Information Systems Department** - Technical guidance
- **Instructor Yousef Nader** - Project supervision
- **Dr. Mona Mohamed** - Academic oversight

---

**Last Updated:** December 2025
**Version:** 1.0.0
**Status:** Complete ✅
**Test Success:** 100% (9/9)

<div align="center">

🏆 **Benha University**
🎓 **Intelligent Information Systems**
🌟 **AI-Powered Network Diagnostics**

</div>
