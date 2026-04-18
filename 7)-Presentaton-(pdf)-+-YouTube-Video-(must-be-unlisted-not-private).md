# Presentation (PDF) + YouTube Video

## YouTube Demo Videos

### Video 1 — Application Demo
📺 **[Link to be added after recording]**

This video demonstrates the complete VocalIQ application flow:
1. Login with Google OAuth
2. Session setup (scenario, audience, goal, mode selection)
3. Recording a speech with the in-browser recorder
4. Watching the two-pass Gemini analysis progress overlay
5. Exploring the full coaching report (all four tabs)
6. Viewing session history on the Dashboard

### Video 2 — Technical Walkthrough
📺 **[Link to be added after recording]**

This video walks through the technical implementation:
1. Project architecture overview (React + Express + Firestore + GCS + Gemini)
2. Google OAuth 2.0 flow and JWT issuance
3. Two-pass Gemini coaching pipeline (code walkthrough)
4. Firestore data model (users + coaching_sessions)
5. Google Analytics integration (frontend gtag.js + backend Measurement Protocol)
6. Cloud Run deployment and ADC credentials

---

## Presentation Slides (PDF)

📄 **[Link to be added]**

The slide deck covers:
1. **Introduction** — Problem statement: most people have no way to get personalized speaking feedback without a human coach
2. **Solution** — VocalIQ: AI-powered speaking coach using Gemini 2.5 Flash
3. **Architecture** — System diagram (React → Express → Gemini + Firestore + GCS)
4. **Key Feature: Two-Pass AI Pipeline** — How Pass 1 grounds Pass 2 for better coaching
5. **Google Services Used** — OAuth, Firestore, GCS, Gemini, Cloud Run, GA4
6. **Demo Screenshot Highlights** — Login, recording, report
7. **Analytics & Logging** — GA4 dashboard + Cloud Run logs
8. **Lessons Learned & Next Steps**

---

## Application Live Link
🌐 **https://vocaliq-956080638663.us-central1.run.app**

## GitHub Repository
🔗 **https://github.com/angadsinghgupta13112002/auraboard**
