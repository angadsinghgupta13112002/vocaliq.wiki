# 6) Code

## GitHub Repository

🔗 **[https://github.com/angadsinghgupta13112002/auraboard](https://github.com/angadsinghgupta13112002/auraboard)**

---

## Repository Contents

The repository contains **all** source code, configuration files, and supporting assets for AuraBoard. It is publicly accessible and includes:

### Backend (`server/`)
- All Express route, controller, middleware, and service files
- Firebase/Firestore configuration
- Google Cloud Storage and Gemini API service wrappers
- OAuth 2.0 flow implementation for Google Photos and Instagram

### Frontend (`client/`)
- Complete React SPA with Vite build tooling
- All pages, components, context providers, and services
- Recharts-based analytics and mood heatmap visualizations
- MediaRecorder-based voice check-in interface

### Infrastructure
- `Dockerfile` — multi-stage build for Google Cloud Run deployment
- `.gitignore` — excludes secrets, build artifacts, and `node_modules`
- `.dockerignore` — optimizes Docker build context
- `.env` — template with all required environment variable names (values set in Cloud Run)

---

## File Structure

```
auraboard/
├── client/
│   ├── src/
│   │   ├── pages/
│   │   │   ├── LoginPage.jsx
│   │   │   ├── Dashboard.jsx
│   │   │   ├── PhotoView.jsx
│   │   │   ├── VoiceCheckIn.jsx
│   │   │   ├── AuraReport.jsx
│   │   │   └── Analytics.jsx
│   │   ├── components/
│   │   │   ├── Navbar.jsx
│   │   │   ├── AuraCard.jsx
│   │   │   ├── PhotoCard.jsx
│   │   │   ├── VoiceRecorder.jsx
│   │   │   ├── AuraHeatmap.jsx
│   │   │   └── AnalyticsChart.jsx
│   │   ├── context/
│   │   │   └── AuthContext.jsx
│   │   ├── services/
│   │   │   └── api.js
│   │   ├── utils/
│   │   │   └── constants.js
│   │   └── App.jsx
│   └── package.json
├── server/
│   ├── config/
│   │   └── firebase.js
│   ├── routes/
│   │   ├── authRoutes.js
│   │   ├── photoRoutes.js
│   │   ├── audioRoutes.js
│   │   ├── analyzeRoutes.js
│   │   └── dashboardRoutes.js
│   ├── controllers/
│   │   ├── authController.js
│   │   ├── photoController.js
│   │   ├── audioController.js
│   │   ├── analyzeController.js
│   │   └── dashboardController.js
│   ├── middleware/
│   │   ├── authMiddleware.js
│   │   ├── analyticsLogger.js
│   │   └── errorHandler.js
│   ├── services/
│   │   ├── geminiService.js
│   │   ├── storageService.js
│   │   ├── oauthService.js
│   │   └── firestoreService.js
│   ├── utils/
│   │   └── hashHelper.js
│   ├── app.js
│   └── server.js
├── Dockerfile
├── .env
└── .gitignore
```

> **Note:** `node_modules/`, `client/dist/`, `.env` (with real values), and `service-account-key.json` are excluded from the repository via `.gitignore` as required for security.
