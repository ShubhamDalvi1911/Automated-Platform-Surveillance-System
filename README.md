# 🖥️ Automated Platform Surveillance System

An automated system monitoring tool built in Python that periodically captures system health metrics and detailed process information, storing them in timestamped log files.

This project demonstrates system programming, automation, scheduling, and process monitoring using Python.

---

## 🚀 Features

- CPU usage monitoring
- RAM usage tracking
- Disk usage report for all mounted partitions
- Network usage statistics (data sent and received)
- Detailed running process scan
  - PID
  - Process name
  - Username
  - Status
  - Start time
  - CPU usage percentage
  - Memory usage percentage
- Automated periodic execution
- Timestamped log files
- Graceful shutdown using Ctrl + C

---

## 🛠️ Technologies Used

- Python 3
- psutil
- schedule
- os, sys, time (standard libraries)

---

## 📂 Project Structure

```
Automated-Platform-Surveillance/
│
├── SurveillanceSystem.py
├── Logs/
│ ├── Marvellous_YYYY-MM-DD_HH-MM-SS.log
│
└── README.md
```


---

## ⚙️ Installation

1. Clone the repository
```bash
git clone https://github.com/your-username/Automated-Platform-Surveillance.git
cd Automated-Platform-Surveillance
```

2. Install dependencies
```
pip install psutil schedule
```

## ▶️ Usage
### Help
```
python SurveillanceSystem.py --h
```

### Usage Instructions
```
python SurveillanceSystem.py --u
```

### Run the Surveillance System
```
python SurveillanceSystem.py <TimeIntervalInMinutes> <LogDirectoryName>
```

### Example
```
python SurveillanceSystem.py 5 Logs
```
This will generate system logs every 5 minutes inside the specified directory.

## 📝 Log Details

### Each log file contains:

- Log creation timestamp

- CPU usage percentage

- RAM usage percentage

- Disk usage statistics

- Network usage details

- Information about all running processes

## 🛑 Stopping the Program

### Press Ctrl + C to safely stop the scheduler.

## 🎯 Use Cases

- System and server monitoring

- Automation using Python

- Process management practice

## 🔮 Future Enhancements

- Email alerts with log attachments

- Log rotation and cleanup

- Export logs to CSV or JSON

- Background service support

## 👨‍💻 Author

Shubham Dalvi

B.Sc. Computer Science

Python Developer | Automation Enthusiast


### ⭐ Support If you find this project useful, consider giving it a star ⭐