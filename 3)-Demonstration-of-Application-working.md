# Demonstration of Application Working

## Live Application
🌐 **https://vocaliq-956080638663.us-central1.run.app**

## Demo Video
📺 See the YouTube demo video linked on the [Presentation & Video page](7\)-Presentaton-\(pdf\)-+-YouTube-Video-\(must-be-unlisted-not-private\))

---

## Application Flow

### 1. Login Page
The user lands on the VocalIQ login screen and signs in with their Google account via OAuth 2.0.

- Google OAuth consent screen is shown
- After consent, the server exchanges the code for user info, upserts the user in Firestore, and issues a JWT
- The JWT is stored in `localStorage` and used for all subsequent API requests

---

### 2. Session Setup
After login, the user is taken to the Session Setup page where they configure their coaching session:

- **Scenario** — e.g., "Job Interview", "Sales Pitch", "Class Presentation"
- **Audience** — e.g., "Hiring Manager", "Technical Team", "General Public"
- **Goal** — e.g., "Sound more confident", "Improve pacing", "Communicate clearly"
- **Mode** — Video (webcam), Audio only, or Upload existing file

---

### 3. Recording / Upload
On the Coaching Session page:

- **Video mode**: Live webcam feed with record/stop controls
- **Audio mode**: Audio-only recording
- **Upload mode**: Drag-and-drop or file picker for existing video/audio files

Once recording is complete, the user clicks **Analyze My Speech**.

---

### 4. AI Analysis in Progress
A progress overlay shows the two-pass Gemini pipeline steps:
1. Uploading to Gemini File API
2. Gemini processing the video
3. Pass 1: Analyzing speech, emotions, delivery
4. Pass 2: Building personalized coaching plan
5. Saving session to Firestore

This typically takes 30–90 seconds depending on video length.

---

### 5. Coaching Report
The full report appears with four tabs:

**Overview Tab**
- Animated score ring (0–10 overall score)
- Score justification paragraph from Gemini
- Five sub-scores with color-coded bars
- Top improvement tips summary
- Strengths to keep section

**Transcript & Timestamps Tab**
- Full speech transcript segmented by timestamp
- Each segment shows the time offset and spoken text

**Improvement Tips Tab**
- Detailed tip cards (up to 5) with title, explanation, exercise, and better phrasing
- Color-coded by priority
- 7-day practice plan at the bottom

**Vocal Control Tab**
- Pacing: current WPM vs target WPM with technique advice
- Vocal tone feedback
- Breath control guidance
- Pause technique tips

---

### 6. Dashboard
The Dashboard shows all past sessions sorted newest-first:
- Session date, scenario, mode (video/audio)
- Overall score with color indicator
- Click any session to re-open its coaching report

---

## Key Technical Demonstration Points

| Feature | Technology |
|---------|-----------|
| Google Sign-In | OAuth 2.0 + JWT |
| Video recording | MediaRecorder API (WebM) |
| AI analysis | Gemini 2.5 Flash — File API + two-pass prompting |
| Data storage | Firestore (sessions) + GCS (media files) |
| Deployment | Google Cloud Run (containerized, auto-scaling) |
| Analytics | GA4 frontend (gtag.js) + backend (Measurement Protocol) |
