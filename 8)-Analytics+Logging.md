# Analytics + Logging

## Google Analytics 4 (GA4) — Frontend

VocalIQ uses **Google Analytics 4** for client-side event tracking via the gtag.js library.

**Measurement ID:** `G-SN3LE9Y5RT`

### Setup
The gtag.js snippet is loaded in `client/index.html`:

```html
<!-- Google Analytics GA4 -->
<script async src="https://www.googletagmanager.com/gtag/js?id=G-SN3LE9Y5RT"></script>
<script>
  window.dataLayer = window.dataLayer || [];
  function gtag(){dataLayer.push(arguments);}
  gtag('js', new Date());
  gtag('config', 'G-SN3LE9Y5RT');
</script>
```

### Page View Tracking
A `PageViewTracker` component in `App.jsx` fires a `page_view` event on every React Router navigation:

```js
// client/src/utils/analytics.js
export const trackPageView = (path) => {
  if (typeof window.gtag !== "function") return;
  window.gtag("config", "G-SN3LE9Y5RT", { page_path: path });
};

export const trackEvent = (eventName, eventParams = {}) => {
  if (typeof window.gtag !== "function") return;
  window.gtag("event", eventName, eventParams);
};
```

### Events Tracked (Frontend)

| Event | Where | Parameters |
|-------|-------|-----------|
| `page_view` | Every route change | `page_path` |
| `login` | LoginPage — when user authenticated | `method: "google"` |
| `session_submitted` | CoachingSession — on Analyze click | `mode`, `scenario` |
| `session_complete` | CoachingSession — on success | `mode`, `scenario` |
| `report_tab_viewed` | CoachingReport — on tab click | `tab` |

---

## Google Analytics 4 — Backend (Measurement Protocol)

VocalIQ also sends **server-side events** to GA4 using the Measurement Protocol API. This ensures key backend events are tracked independently of browser behavior.

**Service file:** `server/services/analyticsService.js`

```js
const GA_MP_ENDPOINT = `https://www.google-analytics.com/mp/collect
  ?measurement_id=G-SN3LE9Y5RT
  &api_secret=${process.env.GA_API_SECRET}`;

const sendServerEvent = async (clientId, eventName, params = {}) => {
  try {
    await axios.post(GA_MP_ENDPOINT, {
      client_id: clientId || "server",
      events: [{
        name: eventName,
        params: { ...params, engagement_time_msec: "1" },
      }],
    });
  } catch (err) {
    console.warn("[analytics] Measurement Protocol error:", err.message);
  }
};
```

Analytics failures are silently swallowed — they never affect the main API response.

### Events Tracked (Backend)

| Event | Where | Parameters |
|-------|-------|-----------|
| `login` | `authController.js` — after JWT issued | `method: "google"` |
| `session_analyzed` | `coachingController.js` — after Firestore save | `mode`, `scenario`, `language`, `overall_score` |

---

## Cloud Run Logging

VocalIQ uses **Google Cloud Run's built-in logging** (stdout → Cloud Logging) for all server-side events.

**Cloud Run Service:** `vocaliq`
**Region:** `us-central1`
**Project:** `vocaliq-456009`

View logs at:
🔗 https://console.cloud.google.com/run/detail/us-central1/vocaliq/logs

### Log Format

All server logs use a consistent `[prefix]` format for easy filtering:

```
[coaching] Starting video analysis for user abc123xyz
[gemini] Starting two-pass video analysis
[gemini] Pass 1 complete
[gemini] Pass 2 complete
[storage] Video uploaded: https://storage.googleapis.com/vocaliq-media/...
[coaching] Session saved: abc123xyz_1744000000000
[analytics] session_analyzed { clientId: 'abc123xyz', mode: 'video', overall_score: 7.2 }
```

### Log Prefixes

| Prefix | Source |
|--------|--------|
| `[coaching]` | `coachingController.js` |
| `[gemini]` | `geminiCoachingService.js` |
| `[storage]` | `storageService.js` |
| `[analytics]` | `analyticsService.js` |
| `[auth]` | `authController.js` |

### Error Logging

Errors in all controllers follow the pattern:

```js
} catch (err) {
  console.error("[coaching] analyzeSession error:", err.message);
  res.status(500).json({ success: false, error: err.message });
}
```

This ensures all errors appear in Cloud Run logs with enough context to diagnose issues, while also returning a clean error message to the client.

---

## GA4 Real-Time Dashboard

GA4 shows real-time users, page views, and custom events at:
🔗 https://analytics.google.com/analytics/web/#/p{PROPERTY_ID}/reports/realtime

The Measurement ID `G-SN3LE9Y5RT` connects both the frontend gtag.js events and the backend Measurement Protocol events to the same GA4 property, giving a unified view of user activity from both client and server.
