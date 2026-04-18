# Code

## GitHub Repository

🔗 **https://github.com/angadsinghgupta13112002/auraboard**

The full source code for VocalIQ is hosted on GitHub at the link above.

---

## Repository Structure

```
vocaliq/
├── Dockerfile                    # Multi-stage Docker build (client build → server serve)
├── .dockerignore
├── .gitignore
│
├── client/                       # React 19 + Vite frontend
│   ├── index.html                # GA4 gtag.js snippet
│   ├── vite.config.js            # Vite config with /api proxy
│   ├── .env.production           # VITE_API_URL=/api for Cloud Run
│   └── src/
│       ├── App.jsx               # Routes + PageViewTracker
│       ├── main.jsx
│       ├── index.css             # Global CSS with custom properties
│       ├── components/
│       │   ├── Navbar.jsx
│       │   ├── VideoRecorder.jsx
│       │   ├── ScoreRing.jsx
│       │   └── TimestampedTranscript.jsx
│       ├── pages/
│       │   ├── LoginPage.jsx
│       │   ├── Dashboard.jsx
│       │   ├── SessionSetup.jsx
│       │   ├── CoachingSession.jsx
│       │   └── CoachingReport.jsx
│       ├── services/
│       │   └── api.js            # Axios instance + API helpers
│       └── utils/
│           └── analytics.js      # GA4 trackPageView / trackEvent
│
└── server/                       # Express 5 + Node.js 20 backend
    ├── app.js                    # Express app config, CORS, static serving
    ├── server.js                 # HTTP server entry
    ├── config/
    │   └── firebase.js           # Firebase Admin SDK (ADC + key file)
    ├── controllers/
    │   ├── authController.js     # OAuth + JWT + Firestore user upsert
    │   └── coachingController.js # Upload + Gemini chain + Firestore save
    ├── middleware/
    │   └── authMiddleware.js     # JWT verification
    ├── routes/
    │   ├── authRoutes.js
    │   └── coachingRoutes.js
    └── services/
        ├── geminiCoachingService.js  # Two-pass Gemini pipeline
        ├── storageService.js         # GCS upload with ADC
        ├── firestoreService.js       # Firestore helpers
        ├── oauthService.js           # Google OAuth helpers
        └── analyticsService.js       # GA4 Measurement Protocol
```

---

## Key Algorithms & Logic

### Two-Pass Gemini Coaching Pipeline
(`server/services/geminiCoachingService.js`)

**Pass 1** uploads the video/audio to the Gemini File API and runs a structured assessment prompt returning JSON with:
- Overall score + sub-scores + justification
- Detected vs needed emotion
- WPM estimate
- Timestamped transcript
- Top improvement tips

**Pass 2** feeds Pass 1's JSON output back into Gemini as context and requests a deeper coaching analysis:
- Detailed tip cards (title, explanation, exercise, better phrasing)
- Vocal control breakdown (pacing, tone, breath, pause)
- Strengths to keep
- 7-day practice plan

This chaining approach ensures Pass 2 is grounded in Pass 1's factual findings rather than hallucinating a fresh analysis.

### JWT Auth Middleware
(`server/middleware/authMiddleware.js`)

All `/api/coaching/*` and `/api/auth/me` routes require a valid JWT. The middleware:
1. Reads the `Authorization: Bearer <token>` header
2. Verifies the token against `JWT_SECRET`
3. Attaches `req.user = { uid, email, displayName }` for controllers to use

### Session ID Generation
Session IDs use `{uid}_{Date.now()}` — this makes them sortable by creation time and guarantees uniqueness per user.
