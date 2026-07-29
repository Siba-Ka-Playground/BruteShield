<div align="center">
  
  # 🛡️ BruteShield
  **A Password Strength Checker & Secure Vault**

  [![Python Version](https://img.shields.io/badge/Python-3.x-blue.svg)](https://python.org)
  [![Flask](https://img.shields.io/badge/Flask-Web%20GUI-lightgrey.svg)](https://flask.palletsprojects.com/)
  [![License: GPL v3](https://img.shields.io/badge/License-GPLv3-green.svg)](https://www.gnu.org/licenses/gpl-3.0)
  [![Open Source](https://img.shields.io/badge/Open%20Source-Yes-orange.svg)]()

  *An elegant, Flask-driven security utility designed to analyze password complexity, securely encrypt credentials, and store them in an encrypted database vault.*
  
</div>

---

## 📖 Overview

**BruteShield** is a comprehensive credential management and evaluation tool. Built with Python and powered by a Flask graphical user interface, it provides a seamless experience for testing password strength against brute-force resistance. 

If a password meets the required strength thresholds, BruteShield encrypts the plaintext using strong cryptographic standards and safely commits the ciphertext to a secure database vault.

---

## ✨ Key Features

- **🔍 Deep Password Analysis:** Evaluates passwords based on length, complexity, and entropy to ensure they can withstand modern cracking attempts.
- **🔐 Robust Encryption:** Converts plain-text passwords into secure ciphertext before they ever touch the storage layer.
- **🗄️ Secure Database Vault:** Only passwords that pass the rigorous strength check are allowed into the vault, stored strictly as encrypted values.
- **🌐 Flask-Powered GUI:** A clean, intuitive web interface to interact with the backend security engine smoothly.

---

## 🎥 Demo & Visuals

### See it in Action
Check out the full working demonstration of BruteShield on YouTube:

[![BruteShield Demo](https://img.shields.io/badge/YouTube-Watch%20Demo-red?style=for-the-badge&logo=youtube)](https://youtu.be/eKFR-L-D5FA?si=1ZKFFU8FWIQnUa6K)

### Screenshots

<div align="center">
  <img src="images/Interface.png" alt="Analyzer Dashboard">
  <p><i>Password Analysis Interface</i></p>
</div>  

## 🚀 Getting Started

### Prerequisites
Ensure you have the following installed in your local environment:
- `Python 3.8+`
- `pip`

### Installation

1. **Clone the repository:**
   ```bash
   git clone https://github.com/Siba-Ka-Playground/BruteShield.git
   cd BruteShield
   ```

2. **Set up a virtual environment (Recommended):**
   ```bash
   python -m venv venv
   source venv/bin/activate  # On Windows use: venv\Scripts\activate
   ```

3. **Install dependencies:**
   ```bash
   pip install -r requirements.txt
   ```
   *(Ensure your requirements.txt includes `Flask`, your database driver, and your encryption library like `cryptography`)*

4. **Initialize the Database & Run the Application:**
   ```bash
   python app.py
   ```
5. **Access the GUI:**
   Open your browser and navigate to `http://127.0.0.1:5000/`.

---

## ⚠️ Disclaimer

**For Educational and Defensive Purposes Only.** 
BruteShield is designed as a proof-of-concept for secure credential handling, encryption implementations, and defensive security research. The creator is not responsible for any misuse of this tool or data loss resulting from its usage. Always ensure you are following proper security operations security (OpSec) guidelines when deploying vault solutions in production environments.

---

## 📜 License

This project is licensed under the **GNU General Public License v3.0 (GPL-3.0)**. 

You are free to use, modify, and distribute this software, provided that any derivative works are also open-source and licensed under the same GPL-3.0 terms. See the [LICENSE](LICENSE) file for more details.

Copyright © 2026 Sibasundar Barik
---
<div align="center">
  <i>Built with security in mind. Contributions, issues, and feature requests are welcome!</i>
</div>
