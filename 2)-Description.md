# 2) Description

## Commit History
> 📸 *Screenshot of commit history to be added here as work progresses*

<!-- SCREENSHOT 1: Add screenshot of GitHub commit history here -->

## Issue Board Progress (5 Screenshots Over Time)

> These screenshots are taken at key milestones throughout the project to show active use of GitHub Issues.

| Milestone | Screenshot |
|---|---|
| Screenshot 1 — Project Setup (All issues open) | *(Add screenshot here)* |
| Screenshot 2 — Backend Complete (~15 issues closed) | *(Add screenshot here)* |
| Screenshot 3 — Gemini Integration Complete (~25 issues closed) | *(Add screenshot here)* |
| Screenshot 4 — Frontend Complete (~38 issues closed) | *(Add screenshot here)* |
| Screenshot 5 — Final Submission (All issues closed) | *(Add screenshot here)* |

---

## Major Code Files & Their Functions

### 🖥️ Backend — `server/`

| File | Function |
|---|---|
| `server/server.js` | Entry point. Loads `.env`, imports Express app, starts HTTP server on `PORT` |
| `server/app.js` | Configures all Express middleware (CORS, helmet, morgan, rate limiter) and mounts all API routes |
| `server/config/firebase.js` | Initializes Firebase Admin SDK using service account credentials. Exports Firestore `db` instance |
| `server/routes/authRoutes.js` | Defines OAuth endpoints: `/api/auth/google`, `/google/callback`, `/instagram`, `/me`, `/logout` |
| `server/routes/photoRoutes.js` | Defines photo endpoints: `GET /api/photos` (STEP 1+2), `POST /api/photos/process` (STEP 3a) |
| `server/routes/audioRoutes.js` | Defines audio endpoints: `POST /api/audio/upload` (STEP 4a), `GET /api/audio` |
| `server/routes/analyzeRoutes.js` | Defines Gemini endpoints: `/analyze/photo` (STEP 3b), `/analyze/audio` (STEP 4b), `/analyze/aura` (STEP 5) |
| `server/routes/dashboardRoutes.js` | Defines dashboard endpoints: `GET /api/dashboard` (STEP 7), `GET /api/dashboard/analytics` |
| `server/controllers/authController.js` | Handles Google/Instagram OAuth code exchange, JWT issuance, Firestore user upsert |
| `server/controllers/photoController.js` | Fetches user photos from Google Photos/Instagram API; filters already-processed photos (STEP 3a) |
| `server/controllers/audioController.js` | Receives audio blob from browser MediaRecorder, uploads to Google Cloud Storage (STEP 4a) |
| `server/controllers/analyzeController.js` | Calls Gemini Vision (outputXXX), Gemini Audio (outputYYY), Cross-modal report (outputZZZ) |
| `server/controllers/dashboardController.js` | Aggregates Firestore data (aura_reports, photo_analysis, audio_analysis) for the Aura Timeline |
| `server/middleware/authMiddleware.js` | Verifies JWT Bearer token on every protected route; attaches decoded user to `req.user` |
| `server/middleware/analyticsLogger.js` | Logs every API call (method, endpoint, statusCode, latencyMs) to `analytics_logs` Firestore collection |
| `server/middleware/errorHandler.js` | Global Express error handler; returns structured JSON error responses |
| `server/services/geminiService.js` | Wraps all three Google Gemini API calls: Vision (photo), Audio (voice), Cross-modal (Aura Report) |
| `server/services/storageService.js` | Uploads audio WebM blobs to Google Cloud Storage bucket; returns public HTTPS URL |
| `server/services/oauthService.js` | Builds OAuth authorization URLs; handles token exchange for Google Photos and Instagram |
| `server/services/firestoreService.js` | CRUD abstraction layer for all 5 Firestore collections |
| `server/utils/hashHelper.js` | Generates SHA256 hash from `userId + photoUrl` or `userId + audioUrl` for deduplication keys |

### ⚛️ Frontend — `client/src/`

| File | Function |
|---|---|
| `client/src/App.jsx` | Root React component; sets up BrowserRouter with all 6 SPA routes; wraps app in `AuthProvider` |
| `client/src/main.jsx` | React DOM entry point; renders `<App />` into the HTML root element |
| `client/src/pages/LoginPage.jsx` | OAuth login screen with Google Photos and Instagram buttons; handles token from callback URL |
| `client/src/pages/Dashboard.jsx` | Main Aura Timeline view; fetches and displays heatmap, Aura Report cards, and quick actions |
| `client/src/pages/PhotoView.jsx` | Fetches user photos, triggers Gemini analysis, displays grid of PhotoCards with emotion overlays |
| `client/src/pages/VoiceCheckIn.jsx` | Browser MediaRecorder-based voice recorder with 60s limit; uploads blob and triggers Gemini Audio |
| `client/src/pages/AuraReport.jsx` | Displays outputZZZ: auraScore gauge, narrative paragraph, correlation insights |
| `client/src/pages/Analytics.jsx` | Displays API call logs, latency charts, and call counts from `analytics_logs` Firestore collection |
| `client/src/components/Navbar.jsx` | Top navigation bar with logo, page links, and user logout button |
| `client/src/components/AuraCard.jsx` | Displays one Aura Report: auraScore, narrativeParagraph, correlationInsights as pills |
| `client/src/components/PhotoCard.jsx` | Photo thumbnail with emotionalTone badge and colorMood indicator overlaid |
| `client/src/components/VoiceRecorder.jsx` | Animated record button, live waveform using Web Audio API AnalyserNode, countdown timer |
| `client/src/components/AuraHeatmap.jsx` | 7-day emotion heatmap built with Recharts; color-coded by mood type |
| `client/src/components/AnalyticsChart.jsx` | Recharts BarChart (latency per call) and LineChart (calls per endpoint over time) |
| `client/src/context/AuthContext.jsx` | Global auth state provider; manages JWT token and user info across the entire SPA |
| `client/src/services/api.js` | Axios instance with base URL, request interceptor (JWT injection), response interceptor (401 handling) |
| `client/src/utils/constants.js` | App-wide constants: `API_BASE_URL`, `TOKEN_KEY`, `MOOD_LABELS`, `MAX_RECORDING_SECONDS` |

### ⚙️ Infrastructure

| File | Function |
|---|---|
| `Dockerfile` | Multi-stage Docker build: Stage 1 builds React client, Stage 2 runs Express and serves built React |
| `.env` | Environment variables template (never committed — real values set in Cloud Run) |
| `.gitignore` | Excludes `node_modules`, `.env`, `service-account-key.json`, build artifacts |
| `.dockerignore` | Excludes unnecessary files from Docker build context |
