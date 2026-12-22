# Isharary — Two-Way PSL & ASL Sign Language Bridge

**Built for:** NETRONiX Hack n Connect (GIKI) — 12 December 2026  
**Leader:** Javeria Adil  
**Teammates:** Saher Fatima, Aeman Rehman, Hania Hussain  
**Status:** Prototype complete (source code kept **private** while in development)

> A browser-based, two-way communication bridge designed for **Urdu & English** speakers and **PSL (Pakistan Sign Language) / ASL (American Sign Language)** signers.

---

## Live Demo & Screenshots
- **Live App (Vercel):** [Try Isharary](https://isharay.vercel.app)
- **Official Hackathon Submission (Devpost):** [View Isharary on Devpost](https://devpost.com/software/finger-movement)
- **LinkedIn Announcement:** [Read about Isharary on LinkedIn](https://lnkd.in/p/dCZf5RCH)

### 1. Live Two-Way Interface (MediaPipe Hand Tracking + Sign Cards)
<img width="1024" height="462" alt="Isharary Live Hand Tracking and Sign Cards" src="https://github.com/user-attachments/assets/7658bf03-0074-4fa3-8838-892f3f309a02" />

### 2. Urdu-to-English Bridge & PSL Fingerspelling Sequence
<img width="1910" height="871" alt="Urdu to English Backend Translation and Fingerspelling Cards" src="https://github.com/user-attachments/assets/2ab240e4-d4c4-415a-b348-add08c6cfd3a" />

### 3. Custom Sign Trainer (30-Sample Recording & JSON Export/Import)
<img width="1920" height="220" alt="Train Custom PSL Signs Drawer" src="https://github.com/user-attachments/assets/2ed7f669-5ae3-4e98-be02-1d1691913e4d" />

### 4. Timestamped Conversation History
<img width="1186" height="215" alt="Conversation History Log" src="https://github.com/user-attachments/assets/9832603c-78a6-4910-bd5a-7af92242a314" />

---

## What It Does

### 1. Signer → Listener (Webcam to Spoken Urdu / English)
- Tracks hand landmarks in real time in the browser using **MediaPipe Hands**.
- Includes **6 built-in demo gesture phrases** (`HELLO`, `DOCTOR`, `PHARMACY`, `COST`, `WRITE`, `THANKS`).
- Supports **custom sign training** directly via webcam using a client-side **k-NN classifier** (30 samples per sign, saved locally with JSON export/import).
- Speaks detected phrases aloud in **Urdu (`ur-PK`)** or **English (`en-US`)** with adjustable speed, auto-speak, and voice fallback.

### 2. Listener → Deaf User (Speech / Text to Visual Sign Cards)
- Accepts **Urdu or English** via microphone speech recognition or text input.
- Automatically translates Urdu input into English in the backend (with an offline Urdu-to-English lexicon fallback) before mapping keywords.
- Displays **visual SVG handshape cards**, fingerspelling sequences, or reconstructed 3D landmark diagrams for custom-trained signs.

---

## Tech Stack
- **Frontend:** HTML, CSS, JavaScript, React 18, htm, Tailwind CSS
- **Computer Vision & ML:** MediaPipe Hands, client-side k-NN classifier (`localStorage`)
- **Speech & Localization:** Web Speech API (STT & TTS), Noto Nastaliq Urdu & Inter fonts

---

## Source Code & Rights
The source code for **Isharary** is hosted in a **private repository** to protect the project while it is actively being developed and prepared for future showcases.

**All rights reserved © 2026 Javeria Adil.**  
No part of this project, its UI design, documentation, or associated media may be copied, redistributed, published, or submitted for academic, commercial, or competition credit without explicit prior written permission.
