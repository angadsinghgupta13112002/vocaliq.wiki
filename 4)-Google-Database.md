# Google Database — Firestore

## Database: Cloud Firestore (Firebase)

VocalIQ uses **Google Cloud Firestore** (via Firebase Admin SDK) as its primary database. Firestore is a NoSQL document database that stores data in collections of documents.

**Firebase Project:** `vocaliq-456009`
**Firestore Mode:** Native mode
**Region:** `us-central1`

---

## Collections

### `users`
Stores one document per authenticated user.

**Document ID:** Firebase Auth UID (from Google OAuth)

```json
{
  "uid": "abc123xyz",
  "displayName": "Angaddeep Singh Gupta",
  "email": "user@example.com",
  "photoURL": "https://lh3.googleusercontent.com/...",
  "provider": "google",
  "updatedAt": "2025-04-15T10:30:00Z"
}
```

**Notes:**
- Created/updated on every Google OAuth login via `db.collection("users").doc(uid).set({ ... }, { merge: true })`
- Google access token is intentionally **not stored** — VocalIQ has no server-side Google API calls that require it after login

---

### `coaching_sessions`
Stores one document per coaching session analysis.

**Document ID:** `{uid}_{timestamp}` (e.g., `abc123xyz_1744000000000`)

```json
{
  "userId": "abc123xyz",
  "sessionId": "abc123xyz_1744000000000",
  "mediaUrl": "https://storage.googleapis.com/vocaliq-media/abc123xyz/video_1744000000000.webm",
  "mode": "video",
  "context": {
    "scenario": "Job Interview",
    "audience": "Hiring Manager",
    "goal": "Sound more confident"
  },
  "language": "English",
  "overallScore": 7.2,
  "scoreBreakdown": {
    "contentClarity": 7.5,
    "emotionalDelivery": 6.8,
    "vocalConfidence": 7.0,
    "pacing": 7.5,
    "audienceEngagement": 6.8
  },
  "scoreJustification": "Your delivery showed clear structure and good pacing...",
  "emotionDetected": "nervousness",
  "emotionNeeded": "confidence",
  "wpm": 142,
  "transcript": [
    { "time": "0:00", "text": "Good morning, my name is..." },
    { "time": "0:15", "text": "Today I want to talk about..." }
  ],
  "improvementTips": [
    "Slow down during key points for emphasis",
    "Maintain eye contact with the camera"
  ],
  "detailedTips": [
    {
      "issue": "pacing",
      "title": "Vary Your Speaking Speed",
      "explanation": "You spoke at a consistent pace throughout...",
      "exercise": "Practice the 3-2-1 technique...",
      "rephrasing": null
    }
  ],
  "vocalControl": {
    "pacing": { "current": 142, "target": 130, "technique": "Pause after each key point..." },
    "tone": "Your tone was mostly flat — try adding rising inflection...",
    "breath": "Take a breath before each new paragraph...",
    "pause": "Strategic pauses of 1–2 seconds emphasize key ideas..."
  },
  "strengthsToKeep": [
    "Clear introduction with your name and topic",
    "Good vocabulary and sentence structure"
  ],
  "practicePlan": "Day 1–2: Record yourself reading a newspaper article...",
  "createdAt": "2025-04-15T10:35:00Z"
}
```

---

## Firestore Security Rules

Firestore access is **exclusively through the Firebase Admin SDK on the server** — the client never connects to Firestore directly. All reads and writes happen via authenticated Express API endpoints protected by JWT middleware.

The default Firestore security rules deny all direct client access, which is appropriate since all data access is server-mediated.

---

## How Data Flows

```
User records video
      ↓
POST /api/coaching/analyze  (multipart form)
      ↓
Server uploads video → Google Cloud Storage
      ↓
Server calls Gemini File API (Pass 1 + Pass 2)
      ↓
Server saves session document → Firestore coaching_sessions
      ↓
Server returns full session JSON to client
      ↓
Client displays Coaching Report
```

---

## Firebase Admin SDK Initialization

The server uses Application Default Credentials (ADC) on Cloud Run, with a fallback to a local service account key file for development:

```js
// server/config/firebase.js
if (process.env.GOOGLE_APPLICATION_CREDENTIALS) {
  const keyPath = path.join(__dirname, "../", process.env.GOOGLE_APPLICATION_CREDENTIALS);
  const serviceAccount = require(keyPath);
  credential = admin.credential.cert(serviceAccount);
} else {
  credential = admin.credential.applicationDefault();
}
admin.initializeApp({ credential, projectId: process.env.GOOGLE_CLOUD_PROJECT_ID });
```

This ensures the app works both locally (with a key file) and on Cloud Run (with ADC via the service account attached to the Cloud Run service).
