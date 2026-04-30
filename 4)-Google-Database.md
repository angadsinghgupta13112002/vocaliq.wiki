# Google Database — Firestore

## Database: Cloud Firestore (Firebase)

VocalIQ uses **Google Cloud Firestore** (via Firebase Admin SDK) as its primary database. Firestore is a NoSQL document database that stores data in collections of documents.

**Firebase Project:** `auraboard-492122`
**Firestore Mode:** Native mode
**Region:** `us-central1`

---

## Collections

### `users`
Stores one document per authenticated user.

**Document ID:** Google OAuth `uid` (the `sub` field from Google's userinfo endpoint)

```json
{
  "uid":                "116305439069711589801",
  "displayName":        "Angaddeep Singh Gupta",
  "email":              "user@example.com",
  "photoURL":           "https://lh3.googleusercontent.com/...",
  "provider":           "google",
  "photosAccessToken":  "ya29.a0AfH6...",
  "photosRefreshToken": "1//0gBcD...",
  "photosConnectedAt":  "Timestamp",
  "updatedAt":          "Timestamp"
}
```

**Notes:**
- Created/updated on every Google OAuth login via `setDocument("users", uid, data, merge: true)`
- `photosAccessToken` and `photosRefreshToken` are only present after user connects Google Drive
- Auto-refreshed on 401 — new token written back to Firestore transparently

**Screenshot — `users` collection:**

<img width="800" alt="users collection in Firestore" src="https://github.com/user-attachments/assets/5580a23e-da12-43b7-87d6-265b83f65121" />

---

### `coaching_sessions`
Stores one document per coaching session analysis.

**Document ID:** `{uid}_{Date.now()}` (e.g., `116305439069711589801_1777078756266`)

```json
{
  "sessionId":   "116305439069711589801_1777078756266",
  "userId":      "116305439069711589801",
  "mode":        "video",
  "mediaUrl":    "https://storage.googleapis.com/vocaliq-media/videos/uid/timestamp.webm",
  "language":    "English",
  "overallScore": 7.2,
  "wpm":         142,

  "context": {
    "scenario": "Job Interview",
    "audience": "Hiring Manager",
    "goal":     "Sound more confident"
  },

  "scoreBreakdown": {
    "contentClarity":     7,
    "emotionalDelivery":  6,
    "vocalConfidence":    7,
    "pacing":             8,
    "audienceEngagement": 8
  },

  "scoreJustification": "Your delivery showed clear structure and good pacing...",
  "emotionDetected":    "nervous",
  "emotionNeeded":      "confident",

  "transcript": [
    {
      "start": "0:00", "end": "0:08",
      "text": "Good morning, my name is...",
      "issues": ["nervousness"],
      "fix": "Take a breath before speaking."
    }
  ],

  "improvementTips": ["Slow down during key points", "Maintain eye contact"],

  "detailedTips": [
    {
      "issue":       "nervousness",
      "title":       "Calm Your Opening",
      "explanation": "Nervousness in the first 10 seconds sets a weak impression.",
      "exercise":    "Practice a 3-second pause after greeting.",
      "rephrasing":  "Instead of rushing, try: 'I'd like to share what makes me a strong fit.'"
    }
  ],

  "vocalControl": {
    "pacing": { "current": 142, "target": 130, "technique": "Pause after each key point" },
    "tone":   "Add warmth by raising pitch slightly on positive words",
    "breath": "Breathe at natural punctuation marks",
    "pause":  "Use deliberate 2-second pauses before answering"
  },

  "strengthsToKeep": ["Clear introduction", "Good vocabulary"],
  "practicePlan":    "Day 1-2: Focus on pace. Day 3-4: Eye contact. Day 5-7: Full mock interview.",

  "emotionTimeline": [
    { "second": 0,  "emotion": "nervous",   "confidence": 0.72, "eyeContact": "direct",       "panAngle": -4,  "tiltAngle": 2 },
    { "second": 3,  "emotion": "neutral",   "confidence": 0.61, "eyeContact": "looking_away", "panAngle": 22,  "tiltAngle": -5 },
    { "second": 6,  "emotion": "confident", "confidence": 0.85, "eyeContact": "direct",       "panAngle": 1,   "tiltAngle": 3 }
  ],

  "emotionSummary": {
    "dominantEmotion":    "confident",
    "emotionCounts":      { "confident": 6, "nervous": 3, "neutral": 2 },
    "nervousSeconds":     [0, 3],
    "confidentSeconds":   [6, 9, 12, 15],
    "eyeContactPercent":  73,
    "eyeContactRating":   "good",
    "lookingAwaySeconds": [3]
  },

  "gestureTimeline": [
    { "second": 0,  "gesture": "neutral_hand", "handsCount": 0 },
    { "second": 3,  "gesture": "open_hand",    "handsCount": 2 },
    { "second": 6,  "gesture": "pointing",     "handsCount": 1 }
  ],

  "gestureSummary": {
    "dominantGesture":     "open_hand",
    "gestureCounts":       { "open_hand": 5, "pointing": 2, "neutral_hand": 3 },
    "expressiveSeconds":   [3, 6, 9],
    "handsVisiblePercent": 82,
    "expressivenessScore": 68
  },

  "createdAt": "Timestamp"
}
```

**Screenshot — `coaching_sessions` collection list:**

<img width="2870" height="1554" alt="ss2_firestore" src="https://github.com/user-attachments/assets/d66db5ea-6056-414d-a6b2-031d07e142e6" />

**Screenshot — expanded session document (all fields):**
<img width="1144" height="1134" alt="ss3a_firestore" src="https://github.com/user-attachments/assets/0346ea38-9a39-4c49-aff9-35bee3bedb33" />
<img width="1112" height="1058" alt="ss3b_firestore" src="https://github.com/user-attachments/assets/421f42a7-a393-4c68-b2bb-4fa8cf79b285" />
<img width="1102" height="1128" alt="ss3c_firestore" src="https://github.com/user-attachments/assets/0998adf9-f252-4d08-87bc-efbac34d3d6b" />
<img width="1102" height="1092" alt="ss3d_firestore" src="https://github.com/user-attachments/assets/5a307f11-3c6d-497d-8fb2-7f52a6f6c736" />
<img width="1108" height="1084" alt="ss3e_firestore" src="https://github.com/user-attachments/assets/56c88bfd-b25e-4978-8038-00bd2a238635" />
<img width="1106" height="1078" alt="ss3f_firestore" src="https://github.com/user-attachments/assets/af11a431-7184-4e1f-bb6c-8c389a82960a" />
<img width="1120" height="1054" alt="ss3g_firestore" src="https://github.com/user-attachments/assets/0c365975-46ef-4793-8c75-f8d4563a5d22" />
<img width="1120" height="1036" alt="ss3h_firestore" src="https://github.com/user-attachments/assets/8dd9b857-3c75-4820-b66a-0da2eb557754" />
<img width="1108" height="1094" alt="ss3i_firestore" src="https://github.com/user-attachments/assets/63c5254b-c6dd-4d66-9e20-8be91e691a98" />
<img width="1106" height="1092" alt="ss3j_firestore" src="https://github.com/user-attachments/assets/4956b612-4e6e-4e7b-bbe8-905b30a75502" />



---

## How Data is Added, Updated, and Removed

### Adding Data

**New user on first login:**
```js
await setDocument("users", uid, {
  uid, displayName, email, photoURL,
  provider: "google",
  updatedAt: admin.firestore.FieldValue.serverTimestamp(),
}, true); // merge: true — won't overwrite existing fields
```

**New coaching session after analysis:**
```js
await setDocument("coaching_sessions", sessionId, {
  sessionId, userId, mode, mediaUrl,
  ...pass1, ...pass2,
  emotionTimeline, emotionSummary,
  gestureTimeline, gestureSummary,
  createdAt: admin.firestore.FieldValue.serverTimestamp(),
});
```

**Drive OAuth tokens when user connects Google Drive:**
```js
await setDocument("users", uid, {
  photosAccessToken, photosRefreshToken,
  photosConnectedAt: admin.firestore.FieldValue.serverTimestamp(),
}, true);
```

### Updating Data

**Auto-refreshing an expired Drive access token:**
```js
const newToken = await refreshGoogleToken(refreshToken);
await setDocument("users", uid, { photosAccessToken: newToken }, true);
```

### Queries

**Get all sessions for a user, most recent first:**
```js
const sessions = await queryCollection(
  "coaching_sessions", "userId", uid, 50, "createdAt", "desc"
);
```
Requires a composite index on `userId ASC + createdAt DESC` — created via `gcloud firestore indexes composite create`.

**Get a single session (report page):**
```js
const session = await getDocument("coaching_sessions", sessionId);
```

**Get user profile:**
```js
const user = await getDocument("users", uid);
```

---

## Firestore Security Rules

Firestore access is **exclusively through the Firebase Admin SDK on the server** — the React client never connects to Firestore directly. All reads and writes go through authenticated Express API endpoints protected by JWT middleware.

---

## How Data Flows

```
User records or uploads video
         ↓
POST /api/coaching/analyze  (multipart form)
         ↓
Server uploads video → Google Cloud Storage
         ↓
Server runs Gemini File API (Pass 1 + Pass 2 + optional Pass 3)
Server runs Cloud Vision face detection (emotion timeline)
Server runs MediaPipe gestures (client-side) or Gemini Pass 3 (Drive)
         ↓
Server saves full session document → Firestore coaching_sessions
         ↓
Server returns sessionId to client → client navigates to /report/:id
```
