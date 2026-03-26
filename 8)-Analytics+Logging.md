# 8) Analytics+Logging

## Analytics & Logging Report

> 📎 **[Analytics_Logging_Report.pdf](https://github.com/angadsinghgupta13112002/auraboard/blob/main/Analytics_Logging_Report.pdf)** ← *Will be uploaded by April 30*

---

## Overview

AuraBoard implements comprehensive API analytics logging as required by the CS651 Project 2 Analytics requirement (50 points). Every external API call made by the application is logged to the `analytics_logs` Firestore collection with full metadata.

---

## What Is Logged

Every request passing through `/api/*` routes is intercepted by `server/middleware/analyticsLogger.js` and the following data is stored in Firestore:

| Field | Example Value | Description |
|---|---|---|
| `userId` | `"abc123"` | Firebase UID of the user making the request |
| `method` | `"POST"` | HTTP method |
| `endpoint` | `"/api/analyze/photo"` | Full API endpoint path |
| `statusCode` | `200` | HTTP response status code |
| `latencyMs` | `1243` | Response time in milliseconds |
| `timestamp` | `2026-03-26T21:00:00Z` | When the call was made |

---

## APIs Being Logged

| API | Endpoint | Avg Latency | Notes |
|---|---|---|---|
| Google OAuth Token Exchange | `/api/auth/google/callback` | ~800ms | Runs once per login |
| Google Photos Library API | `/api/photos` | ~600ms | Fetches user photo list |
| Gemini Vision API | `/api/analyze/photo` | ~2000ms | Per new photo analyzed |
| Google Cloud Storage Upload | `/api/audio/upload` | ~500ms | Per voice recording |
| Gemini Audio API | `/api/analyze/audio` | ~3000ms | Per voice recording analyzed |
| Gemini Cross-Modal API | `/api/analyze/aura` | ~2500ms | Weekly Aura Report generation |
| Firestore Dashboard Read | `/api/dashboard` | ~300ms | Each dashboard load |
| Firestore Analytics Read | `/api/dashboard/analytics` | ~250ms | Each analytics tab load |

---

## Analytics Dashboard (In-App)

The Analytics tab in the AuraBoard SPA (`client/src/pages/Analytics.jsx`) displays:

1. **API Call Log Table** — all logged calls with method, endpoint, status, latency, timestamp
2. **Latency Bar Chart** — average response time per API endpoint (Recharts BarChart)
3. **Call Volume Chart** — number of calls per endpoint over time (Recharts LineChart)
4. **Summary Stats** — total calls, average latency, error rate, most-used endpoint

---

## Implementation

```js
// server/middleware/analyticsLogger.js
const analyticsLogger = async (req, res, next) => {
  const startTime = Date.now();

  // Log after the response is sent (non-blocking)
  res.on("finish", async () => {
    const latencyMs = Date.now() - startTime;
    await db.collection("analytics_logs").add({
      userId:     req.user?.uid || "anonymous",
      method:     req.method,
      endpoint:   req.originalUrl,
      statusCode: res.statusCode,
      latencyMs,
      timestamp:  new Date(),
    });
  });

  next();
};
```

---

## Full Analytics Report

> The complete PDF Analytics & Logging Report will be posted here before April 30.
> It will include:
> - All API call logs from testing sessions
> - Latency comparison charts
> - Error rate analysis
> - Gemini API cost estimates (tokens used per call)
> - Recommendations for optimization

📎 **[Analytics_Logging_Report.pdf](https://github.com/angadsinghgupta13112002/auraboard/blob/main/Analytics_Logging_Report.pdf)**
