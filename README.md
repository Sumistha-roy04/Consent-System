<div align="center">

<img src="docs/screenshots/doctor-dashboard.png" alt="Doctor dashboard with a list of consent requests" width="100%" />

# Consent-System

**Digital medical consent for doctors and patients. The doctor sends a consent request, the patient reviews and approves it, and both see the status.**

[![Live demo](https://img.shields.io/badge/Live_demo-GitHub_Pages-0077b6?style=for-the-badge&logo=github&logoColor=white)](https://sumistha-roy04.github.io/Consent-System/)

![HTML5](https://img.shields.io/badge/HTML5-E34F26?logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?logo=css&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-ES6-F7DF1E?logo=javascript&logoColor=000)
![Storage](https://img.shields.io/badge/Storage-localStorage-0096c7)
![Dependencies](https://img.shields.io/badge/Dependencies-none-brightgreen)

<sub>Front-end prototype with sample accounts. Please don't enter real medical data.</sub>

</div>

## 📑 Table of contents

- [Overview](#-overview)
- [Features](#-features)
- [Screenshots](#-screenshots)
- [Tech stack](#️-tech-stack)
- [How it works](#️-how-it-works)
- [Getting started](#-getting-started)
- [Usage](#-usage)
- [Project structure](#-project-structure)
- [Deployment](#️-deployment)
- [Roadmap](#️-roadmap)
- [Team](#-team)
- [Contributing](#-contributing)

## 🎯 Overview

Consent for a medical procedure is often a paper form signed in a hurry. This project, built for the CAHO hackathon, explores a digital version for a sample hospital: a doctor raises a request for one of their own patients, and the patient approves it from their own dashboard.

It runs entirely in the browser, with no server and nothing to install.

## ✨ Features

| Area | What you get |
|---|---|
| **Role-based login** | Pick Doctor or Patient, then sign in. Each dashboard checks the role and sends anyone else back to the login page |
| **Doctor dashboard** | Create a consent request with a patient and a procedure. A doctor can only send requests to patients assigned to them |
| **Patient dashboard** | See your own requests with their status and approve pending ones. The table refreshes every 2 seconds |
| **Status tracking** | Requests move from Pending to Approved, and the doctor sees the change on their dashboard |
| **Sample data** | 5 doctors and 20 patients are created on the first visit, so the demo works straight away |
| **Consent form** | A page with the consent text, a signature pad, and room for a procedure video and audio in English, Odia and Hindi. Open it from **See Details** to read, sign and submit. The video and audio players appear only when a request has media |

## 📸 Screenshots

| Choose a role | Sign in |
|---|---|
| <img src="docs/screenshots/select-role.png" alt="Choosing between doctor and patient" /> | <img src="docs/screenshots/login.png" alt="Doctor login form" /> |
| **Doctor dashboard** | **Patient dashboard** |
| <img src="docs/screenshots/doctor-dashboard.png" alt="Doctor adding consent requests and tracking their status" /> | <img src="docs/screenshots/patient-dashboard.png" alt="Patient reviewing pending consent requests" /> |

## 🛠️ Tech stack

| Layer | Tools |
|---|---|
| Frontend | HTML5, CSS3 (gradients and animations), vanilla JavaScript |
| Data | Browser `localStorage` |
| Browser APIs | Canvas for the signature pad, HTML5 audio and video |
| Hosting | GitHub Pages |

## 🏗️ How it works

```mermaid
flowchart LR
    L[index.html<br/>role + login]
    D[doctor_dashboard.html]
    P[patient_dashboard.html]
    S[(localStorage)]

    L -- "doctor" --> D
    L -- "patient" --> P
    L -- "sample accounts, current user" --> S
    D -- "new request: Pending" --> S
    P -- "Pending to Approved" --> S
    S -- "status" --> D
    S -- "refresh every 2 s" --> P
```

| `localStorage` key | What it holds |
|---|---|
| `doctors`, `patients` | Sample accounts and which patients belong to which doctor |
| `currentUser` | Role and username of the person signed in |
| `consentRequests` | Every request: patient, doctor, procedure and status |
| `procedures` | Sample procedure descriptions, reserved for the consent form |

## 🚀 Getting started

### Prerequisites

A modern browser. Python 3 is only needed if you want a local server.

### Run locally

```bash
git clone https://github.com/Sumistha-roy04/Consent-System.git
cd Consent-System
python3 -m http.server 8000
```

Open http://localhost:8000. There are no environment variables or build steps.

## 💡 Usage

Doctor and patient share data through the browser, so use the **same browser** for both.

1. Choose **Doctor** and sign in as `dr_asharma` with the password `doc123`.
2. Enter the patient username `ananya` and a procedure, then press **Add Consent Request**.
3. Log out, choose **Patient** and sign in as `ananya` with the password `pat123`.
4. Press **Approve**, or open **See Details** to sign the form and submit it. Sign in as the doctor again to see the status change to Approved.

| Doctor | Patients |
|---|---|
| `dr_asharma` | `ananya`, `rohit`, `sneha`, `karan` |
| `dr_bverma` | `tanya`, `arjun`, `ishita`, `raj` |
| `dr_cdas` | `simran`, `ritika`, `aditya`, `mehul` |
| `dr_dreddy` | `priya`, `kavya`, `deepak`, `ira` |
| `dr_enair` | `aryan`, `meera`, `harshit`, `anvi` |

Every sample doctor uses `doc123` and every sample patient uses `pat123`. To start again, clear the site data in your browser.

## 📁 Project structure

```
Consent-System/
├── index.html               # role selection, login and sample data
├── doctor_dashboard.html    # create and track consent requests
├── patient_dashboard.html   # review and approve requests
├── consent.html             # consent form: text, signature pad, optional video and audio
├── register.html            # sign-up page design (not saved yet)
└── docs/screenshots/
```

## ☁️ Deployment

The site is static and hosted on GitHub Pages from the `main` branch. To host your own copy, fork the repo and turn on Pages under **Settings > Pages**.

## 🗺️ Roadmap

**Done**
- ✅ Doctor and patient login with role checks
- ✅ Consent requests limited to a doctor's own patients
- ✅ Patient approval and status tracking
- ✅ Consent form with a saved signature, opened from **See Details**

**Planned**
- 🔲 Real procedure videos and audio in the consent form
- 🔲 Give every request its own ID instead of using its position in the list
- 🔲 Let patients decline a request or ask a question
- 🔲 Working registration
- 🔲 A backend with a database, hashed passwords and an audit trail

## 👥 Team

- [Tanisha Ghosh](https://github.com/tanishaghosh7)
- [Sumistha Roy](https://github.com/Sumistha-roy04)

## 🤝 Contributing

1. Fork the repository
2. Create a branch: `git checkout -b feature/your-feature`
3. Try the [usage steps](#-usage) as both roles
4. Commit your changes, push the branch and open a pull request

Found a bug or have an idea? [Open an issue](https://github.com/Sumistha-roy04/Consent-System/issues).

---

<div align="center">

⭐ Star this repo if you found it useful!

</div>
