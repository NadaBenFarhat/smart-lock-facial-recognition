<div align="center">

# 🔐 Smart Lock — Facial Recognition

### A dual-mode smart door lock combining facial recognition with card-based access

<p>
<img src="https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white" />
<img src="https://img.shields.io/badge/OpenCV-5C3EE8?style=for-the-badge&logo=opencv&logoColor=white" />
<img src="https://img.shields.io/badge/Arduino-00979D?style=for-the-badge&logo=arduino&logoColor=white" />
<img src="https://img.shields.io/badge/Embedded_Systems-blue?style=for-the-badge" />
</p>

</div>

---

## 📖 Overview

This project is a **smart door lock system** that combines two access methods for secure, flexible entry:
- 👤 **Facial recognition** — for keyless, automatic unlocking
- 💳 **Card-based access** — as a reliable backup/alternative unlocking method

The dual-mode design ensures the system stays usable even if one access method fails (e.g. poor lighting for facial recognition), making it more practical for real-world deployment.

---

## ⚙️ How It Works

1. A camera captures the face of the person requesting access
2. The facial recognition model compares the captured face against a database of authorized users
3. If a match is found, the lock opens automatically
4. As an alternative, users can unlock the door using an authorized **access card**
5. The embedded controller manages the physical lock mechanism based on either successful authentication method

---

## 🧩 Tech Stack

| Component | Role |
|---|---|
| Camera | Face capture |
| Facial recognition (Python/OpenCV) | Identity verification |
| Card reader module | Alternative authentication |
| Microcontroller | Lock actuation & system control |
| Electronic lock mechanism | Physical door control |

---

## 🎯 Key Features

- ✅ Keyless entry via facial recognition
- ✅ Card-based backup access for reliability
- ✅ Real-time face matching against authorized users
- ✅ Low-cost, standalone embedded security system

---

## 📌 Context

Developed as an academic embedded systems project at **ISSAT Sousse**, exploring the integration of computer vision with embedded access-control hardware.

---

<div align="center">
💬 Questions or interested in collaborating? <a href="mailto:nadafarhat396@gmail.com">Reach out!</a>
</div>
