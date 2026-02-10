# Cyber-Security-Monitor
# 🛡️ Secure-OT: Industrial Cyber-Physical Security Monitor

### 🚀 Project Overview
**Secure-OT** is a real-time monitoring system designed to protect Industrial Control Systems (ICS) from data spoofing and "Man-in-the-Middle" attacks. It functions as a Digital Twin, monitoring system integrity using cryptographic verification.

### 🔑 Key Features
* **Real-Time Monitoring:** Tracks live CPU and System performance using `psutil`.
* **Blockchain Integrity:** Every data point is cryptographically signed using **SHA-256** hashing.
* **Attack Simulation:** Includes a "Red Team" mode to simulate Rootkit/Malware injection attacks.
* **Immutable Ledger:** displays a tamper-proof log of all sensor transactions.
* **Instant Alert System:** Automatically flags data anomalies where the hash signature does not match the payload.

### 🛠️ Tech Stack
* **Language:** Python 3.9+
* **Dashboard:** Streamlit
* **System Interface:** psutil (Process Utilities)
* **Security:** SHA-256 Hashing Algorithm (hashlib)

### 📸 Screenshots
*(Upload your screenshots here)*

### ⚙️ How to Run Locally
1. **Clone the Repository**
   ```bash
   git clone [https://github.com/YourUsername/Your-Repo-Name.git](https://github.com/YourUsername/Your-Repo-Name.git)
