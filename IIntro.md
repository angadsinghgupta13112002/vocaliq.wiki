# AuraBoard — AI Emotional Intelligence Mirror

## Application Name
**AuraBoard**

## Description
AuraBoard is a Single Page Application (SPA) built with the AERN stack 
(Express, React, NodeJS) that acts as a personal emotional intelligence mirror. 
It connects to a user's social media account (Google Photos / Instagram) to pull 
their photos, and simultaneously records a short daily voice check-in. Both the 
photos and audio are processed by Google Gemini — Gemini Vision analyzes visual 
emotional signals, while Gemini Audio transcribes the voice check-in and performs 
sentiment and mood extraction. Results are stored in Google Firestore and used to 
build an ever-evolving 'Aura Timeline' dashboard.

## Team Members
| Name | Role |
|---|---|
| Angaddeep Singh Gupta | Full-Stack Lead & DevOps |
| Abhinay Konuri | AI Integration Engineer |
| Samuel Paul Chetty | Frontend & UX Engineer |
| Lasya Uma Sri Lingala | Data & Analytics Engineer |

## Course
**CS651 — Web Systems | Project 2 | Spring 2026**

## Deployed Application URL
> 🔗 [Launch AuraBoard](https://your-cloudrun-url.run.app) ← *Update this link once deployed on Cloud Run*

## Tech Stack
- **Frontend:** React + Vite + React Router
- **Backend:** Node.js + Express
- **Database:** Google Firestore
- **AI:** Google Gemini API (Vision + Audio + Cross-Modal)
- **Storage:** Google Cloud Storage
- **Auth:** OAuth 2.0 (Google Photos / Instagram)
- **Deployment:** Google Cloud Run (Docker)

## GitHub Repository
🔗 [https://github.com/angadsinghgupta13112002/auraboard](https://github.com/angadsinghgupta13112002/auraboard)
