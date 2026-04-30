# Analytics + Logging

## 📄 Analytics Report (PDF)
**[Download Analytics_Logging_Report.pdf](https://github.com/angadsinghgupta13112002/vocaliq/blob/main/Analytics_Logging_Report.pdf)**

---

## Google Analytics 4 (GA4) — Frontend

VocalIQ uses **Google Analytics 4** for client-side event tracking via the gtag.js library.

**Measurement ID:** `G-SN3LE9Y5RT`

### Setup
The gtag.js snippet is loaded in `client/index.html`:

```html
<script async src="https://www.googletagmanager.com/gtag/js?id=G-SN3LE9Y5RT"></script>
<script>
  window.dataLayer = window.dataLayer || [];
  function gtag(){dataLayer.push(arguments);}
  gtag('js', new Date());
  gtag('config', 'G-SN3LE9Y5RT');
</script>
```

### Events Tracked (Frontend)

| Event | Trigger | Parameters |
|---|---|---|
| `page_view` | Every React route change | `page_path` |
| `login` | After JWT stored in localStorage | `method: "google"` |
| `session_submitted` | User clicks Analyze My Speech | `mode`, `scenario` |
| `session_complete` | After AI results returned | `mode`, `scenario` |
| `report_tab_viewed` | Each tab click in coaching report | `tab` |

---

## Google Analytics 4 — Backend (Measurement Protocol)

Server-side events are sent via the GA4 Measurement Protocol — captured even if the browser closes before results load.

**Service:** `server/services/analyticsService.js`

```js
const sendServerEvent = async (clientId, eventName, params = {}) => {
  await axios.post(
    `https://www.google-analytics.com/mp/collect?measurement_id=G-SN3LE9Y5RT&api_secret=${process.env.GA_API_SECRET}`,
    { client_id: clientId, events: [{ name: eventName, params }] }
  );
};
```

### Events Tracked (Backend)

| Event | Trigger | Parameters |
|---|---|---|
| `login` | After JWT issued in `authController.js` | `method: "google"` |
| `session_analyzed` | After Firestore save in `coachingController.js` | `mode`, `score`, `emotion`, `source` |

**Screenshot — GA4 Events dashboard showing tracked events:**

<img width="800"  alt="image" src="https://github.com/user-attachments/assets/59c23a7e-db79-4221-9e06-2cd5cf5ad459" />

---

## Cloud Run Logging

All server events stream to **Google Cloud Logging** via stdout. Every log line uses a bracketed prefix for easy filtering.

**View logs:** https://console.cloud.google.com/run/detail/us-central1/vocaliq/logs?project=auraboard-492122

### Log Prefixes

| Prefix | Source |
|---|---|
| `[coaching]` | coachingController.js — session start, Drive download, session save |
| `[gemini]` | geminiCoachingService.js — upload, Pass 1/2/3, scores |
| `[vision]` | visionService.js — Cloud Vision frame batches, emotion mapping |
| `[storage]` | storageService.js — GCS upload confirmation |
| `[photos]` | googlePhotosService.js — Drive video list, token validation |
| `[oauth]` | oauthService.js — token exchange, refresh |
| `[analytics]` | analyticsService.js — Measurement Protocol sends |
| `[frameExtractor]` | serverFrameExtractor.js — ffmpeg frame count |

### Example Log Output (Drive session)
```
[photos] Drive video list: 8 videos fetched for uid=116305...
[coaching] Starting Drive analysis: file=presentation.mp4
[frameExtractor] Extracted 12 frames server-side (3s interval)
[gemini] Uploading video to Gemini File API...
[gemini] Video active. Running Pass 1...
[gemini] Pass 1 complete. Score: 7.2 Running Pass 2...
[gemini] Pass 2 complete.
[gemini] Running Pass 3: gesture analysis...
[gemini] Pass 3 complete: 12 gesture entries
[vision] Analyzing 12 frames via Cloud Vision...
[vision] Frame analysis complete: dominant=confident eyeContact=73%
[storage] Video uploaded: https://storage.googleapis.com/vocaliq-media/...
[coaching] Drive session saved: 116305439069711589801_1745000123456
[analytics] Server event sent: session_analyzed score=7.2 source=drive
```

**Screenshot — Cloud Run logs showing Gemini API calls and session pipeline:**

<img width="800" alt="Cloud Run logs showing Gemini API calls" src="https://github.com/user-attachments/assets/43cd9d70-e74c-4381-acc7-bf27c00952f8" />