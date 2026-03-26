# 3) Demonstration of Application Working

> 📌 **Note:** All screenshots below will be added once the application is fully built and deployed. This page documents what each screenshot must show.

---

## Team Member Demonstrations (Minimum 2 Required)

### 👤 User 1 — Angaddeep Singh Gupta
> Connect Instagram/Google Photos account → show personalized Aura Timeline

<!-- SCREENSHOT: Add screenshot of app running with Angaddeep's account here -->

---

### 👤 User 2 — Abhinay Konuri
> Connect own Google Photos account → show different Aura Report generated from different photos

<!-- SCREENSHOT: Add screenshot of app running with Abhinay's account here -->

---

### 👤 User 3 — Samuel Paul Chetty *(bonus)*
<!-- SCREENSHOT: Add screenshot here if available -->

---

### 👤 User 4 — Lasya Uma Sri Lingala *(bonus)*
<!-- SCREENSHOT: Add screenshot here -->

---

## Adding a New Image to Social Network → Output Change

> Shows that AuraBoard detects new photos and updates the Aura Timeline in real-time.

**Steps demonstrated:**
1. User adds a new photo to their Instagram / Google Photos account
2. User opens AuraBoard and clicks "Analyze Photos"
3. AuraBoard detects the new photo (not in Firestore) via STEP 3a deduplication
4. Gemini Vision analyzes the new photo → generates new outputXXX
5. Dashboard Aura Timeline updates with the new emotional data

<!-- SCREENSHOT BEFORE: App state before adding new image -->
<!-- SCREENSHOT AFTER: App state after adding new image showing updated output -->

---

## Audio Gathered → Output Change

> Shows the complete voice check-in flow from recording to Aura Timeline update.

**Steps demonstrated:**
1. User navigates to Voice Check-In screen
2. User clicks "Start Recording" — browser MediaRecorder API captures audio
3. User speaks for ~30 seconds and clicks Stop
4. App uploads WebM blob to Google Cloud Storage (STEP 4a)
5. Gemini Audio analyzes the recording → generates outputYYY (sentiment, energyLevel, topicTags)
6. Dashboard updates with new audio mood data

<!-- SCREENSHOT: Voice recorder screen during recording (waveform visible) -->
<!-- SCREENSHOT: Resulting change in Aura Timeline after audio analysis -->

---

## Data Stored in Google Firestore

> Screenshots showing all 5 Firestore collections populated with real data.

### `users` Collection
<!-- SCREENSHOT: Firestore console showing users collection with user documents -->

### `photo_analysis` Collection (outputXXX)
<!-- SCREENSHOT: Firestore console showing photo_analysis documents with emotionalTone, colorMood, etc. -->

### `audio_analysis` Collection (outputYYY)
<!-- SCREENSHOT: Firestore console showing audio_analysis documents with transcription, sentiment, energyLevel -->

### `aura_reports` Collection (outputZZZ)
<!-- SCREENSHOT: Firestore console showing aura_reports documents with auraScore and narrativeParagraph -->

### `analytics_logs` Collection
<!-- SCREENSHOT: Firestore console showing analytics_logs with API call records -->

---

## Gemini API Usage — Calls Made & Results Returned

### Photo Analysis — Gemini Vision (STEP 3b)

**API Called:** `POST /api/analyze/photo`

**Gemini Prompt sent:**
```
Analyze this photo and return a JSON object with these exact fields:
{ emotionalTone, colorMood, socialContext, activityType, sceneType, confidenceScore }
```

**Example outputXXX returned:**
```json
{
  "emotionalTone": "Joyful",
  "colorMood": "Warm",
  "socialContext": "Group",
  "activityType": "Outdoor",
  "sceneType": "Nature",
  "confidenceScore": 0.92
}
```
<!-- SCREENSHOT: App showing Gemini Vision API call being made and result displayed -->

---

### Audio Analysis — Gemini Audio (STEP 4b)

**API Called:** `POST /api/analyze/audio`

**Example outputYYY returned:**
```json
{
  "transcription": "Today was a really great day, I went hiking with friends...",
  "sentiment": "Positive",
  "energyLevel": 8,
  "stressSignals": false,
  "topicTags": ["outdoor", "friends", "exercise", "happiness"]
}
```
<!-- SCREENSHOT: App showing Gemini Audio API call result -->

---

### Cross-Modal Aura Report — Gemini (STEP 5)

**API Called:** `POST /api/analyze/aura`

**Example outputZZZ returned:**
```json
{
  "auraScore": 8.4,
  "narrativeParagraph": "Your photos this week radiate warmth and social energy...",
  "correlationInsights": ["Outdoor photos correlate with positive voice sentiment", "Group activities boost energy levels"],
  "photoSummary": "Predominantly warm, outdoor group settings",
  "audioSummary": "High energy, positive sentiment with social themes"
}
```
<!-- SCREENSHOT: Weekly Aura Report displayed in the app -->
