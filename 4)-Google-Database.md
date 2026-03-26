# 4) "Google Database"

## Part 1 — Database Setup & Data Structure

### Chosen Database
**Google Cloud Firestore** (Native Mode) — a NoSQL document database provided as part of Google Firebase.

### Why Firestore?
- Real-time data sync capability for live dashboard updates
- Flexible document model suits the varied output structures of Gemini API responses
- Native integration with Firebase Admin SDK used in the Node/Express backend
- Free tier generous enough for development; scales automatically in production

### Setup Steps
1. Create a Firebase project at [console.firebase.google.com](https://console.firebase.google.com)
2. Enable Firestore in **Native Mode** (not Datastore mode)
3. Create a **Service Account** → download the JSON key file
4. Set `GOOGLE_APPLICATION_CREDENTIALS=./service-account-key.json` in `.env`
5. Initialize in `server/config/firebase.js` using `firebase-admin` SDK

### Collections Structure (5 Collections)

---

#### 📁 `users`
Stores authenticated user profile and OAuth access tokens.

| Field | Type | Description |
|---|---|---|
| `uid` | string | Firebase/Google unique user ID (document key) |
| `displayName` | string | Full name from OAuth provider |
| `email` | string | User email address |
| `photoURL` | string | Profile picture URL |
| `provider` | string | `"google"` or `"instagram"` |
| `accessToken` | string | OAuth access token for photo API calls |
| `updatedAt` | timestamp | Last login/update time |

**Document Key:** `{uid}` (Google OAuth `sub` value)

---

#### 📁 `photo_analysis` — outputXXX
Stores Gemini Vision emotional analysis for each user photo (STEP 3b).

| Field | Type | Description |
|---|---|---|
| `userId` | string | Reference to `users/{uid}` |
| `photoUrl` | string | Original CDN URL from Instagram/Google Photos |
| `emotionalTone` | string | e.g. `"Joyful"`, `"Calm"`, `"Melancholic"` |
| `colorMood` | string | e.g. `"Warm"`, `"Cool"`, `"Vibrant"` |
| `socialContext` | string | `"Solo"` or `"Group"` |
| `activityType` | string | e.g. `"Outdoor"`, `"Indoor"`, `"Travel"` |
| `sceneType` | string | e.g. `"Nature"`, `"Urban"`, `"Home"` |
| `confidenceScore` | number | 0.0 – 1.0 confidence of analysis |
| `processedAt` | timestamp | When Gemini processed this photo |

**Document Key:** `SHA256(userId + photoUrl)` — ensures each photo is only processed once

---

#### 📁 `audio_analysis` — outputYYY
Stores Gemini Audio transcription and mood analysis for each voice recording (STEP 4b).

| Field | Type | Description |
|---|---|---|
| `userId` | string | Reference to `users/{uid}` |
| `audioUrl` | string | Public GCS URL: `https://storage.googleapis.com/auraboard-audio/{uid}/{timestamp}.webm` |
| `transcription` | string | Full speech-to-text transcript |
| `sentiment` | string | `"Positive"`, `"Neutral"`, or `"Negative"` |
| `energyLevel` | number | 1–10 scale |
| `stressSignals` | boolean | Whether stress markers detected in speech |
| `topicTags` | array | Key topics mentioned e.g. `["work", "family", "exercise"]` |
| `processedAt` | timestamp | When Gemini processed this audio |

**Document Key:** `SHA256(userId + audioUrl)`

---

#### 📁 `aura_reports` — outputZZZ
Stores the weekly cross-modal Gemini synthesis report (STEP 5).

| Field | Type | Description |
|---|---|---|
| `userId` | string | Reference to `users/{uid}` |
| `weekStart` | string | ISO date string e.g. `"2026-03-24"` |
| `auraScore` | number | 1–10 overall emotional wellbeing score |
| `narrativeParagraph` | string | 150-word Gemini-generated insight narrative |
| `correlationInsights` | array | List of cross-modal pattern strings |
| `photoSummary` | string | 2-sentence photo trend summary |
| `audioSummary` | string | 2-sentence audio mood summary |
| `generatedAt` | timestamp | When this report was generated |

**Document Key:** `{userId}_{weekStart}` e.g. `abc123_2026-03-24`

---

#### 📁 `analytics_logs`
Logs every API call made by the app — required for the 50-point Analytics requirement.

| Field | Type | Description |
|---|---|---|
| `userId` | string | UID of the user making the request (or `"anonymous"`) |
| `method` | string | HTTP method: `GET`, `POST`, etc. |
| `endpoint` | string | API path e.g. `/api/analyze/photo` |
| `statusCode` | number | HTTP response status code |
| `latencyMs` | number | Response time in milliseconds |
| `timestamp` | timestamp | When the API call was made |

**Document Key:** Auto-generated ID (Firestore `add()`)

---

## Part 2 — Data Operations While Using the App

### Data Added

| Operation | When | Code Location |
|---|---|---|
| User document created/updated | On OAuth login | `authController.js → db.collection("users").doc(uid).set()` |
| Photo analysis stored | After Gemini Vision call (STEP 3b) | `analyzeController.js → db.collection("photo_analysis").doc(hashKey).set()` |
| Audio analysis stored | After Gemini Audio call (STEP 4b) | `analyzeController.js → db.collection("audio_analysis").doc(hashKey).set()` |
| Aura Report stored | After cross-modal Gemini call (STEP 5) | `analyzeController.js → db.collection("aura_reports").doc(key).set()` |
| Analytics log stored | After every API call | `analyticsLogger.js → db.collection("analytics_logs").add()` |

### Data Read (Queries)

| Query | Purpose | Code Location |
|---|---|---|
| `users/{uid}.get()` | Get current user's OAuth token and profile | `photoController.js`, `authController.js` |
| `photo_analysis.where("userId","==",uid).get()` | Check if photo already processed (dedup) | `photoController.js` |
| `audio_analysis.where("userId","==",uid).orderBy("processedAt","desc").limit(7)` | Get last 7 audio logs for Aura Report | `analyzeController.js` |
| `photo_analysis.where("userId","==",uid).orderBy("processedAt","desc").limit(7)` | Get last 7 photo analyses for Aura Report | `analyzeController.js` |
| `aura_reports.where("userId","==",uid).orderBy("generatedAt","desc").limit(10)` | Fetch Aura Timeline data | `dashboardController.js` |
| `analytics_logs.where("userId","==",uid).orderBy("timestamp","desc").limit(50)` | Fetch API call logs for Analytics tab | `dashboardController.js` |

### Data Updated
| Operation | When |
|---|---|
| `users/{uid}.set({...}, { merge: true })` | Every login — updates `accessToken` and `updatedAt` |

### Data Removed
| Operation | When |
|---|---|
| Old audio files from GCS | When user deletes a recording |
| `firestoreService.deleteDocument()` | Available for admin cleanup if needed |
