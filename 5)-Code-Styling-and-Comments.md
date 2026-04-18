# Code Styling and Comments

## Code Style Conventions

VocalIQ follows consistent style conventions across the entire codebase.

---

## JavaScript / Node.js (Backend)

### File Header Comments
Every server file starts with a JSDoc-style header block identifying the file's purpose:

```js
/**
 * controllers/authController.js - Authentication Controller
 * Handles OAuth 2.0 authorization URL generation, token exchange,
 * JWT issuance, and Firestore user upsert for Google Photos and Instagram.
 * Author: Angaddeep Singh Gupta | CS651 Project 2
 */
```

### Inline Comments
- Section headers use `// ─── SECTION NAME ───` ASCII art dividers for visual separation
- Each function has a comment explaining what it does before the function definition
- Non-obvious decisions are explained with `// NOTE:` comments

```js
// Upsert user document in Firestore users collection
// NOTE: accessToken intentionally NOT stored — VocalIQ has no API that needs it
await db.collection("users").doc(userInfo.uid).set({ ... }, { merge: true });
```

### Naming Conventions
- **Variables & functions**: `camelCase`
- **Constants**: `UPPER_SNAKE_CASE` for env-sourced config (e.g., `GA_MEASUREMENT_ID`, `JWT_SECRET`)
- **Files**: `camelCase` for services/controllers, `PascalCase` for React components

### Error Handling
All async route handlers use `try/catch` with consistent error response shape:
```js
} catch (err) {
  console.error("[coaching] analyzeSession error:", err.message);
  res.status(500).json({ success: false, error: err.message });
}
```

---

## React / JSX (Frontend)

### Component Files
Each component file exports a single default component matching the filename:
```jsx
// components/ScoreRing.jsx
const ScoreRing = ({ score, size = 120 }) => { ... };
export default ScoreRing;
```

### Prop Comments
Complex components document their props inline:
```jsx
// ScoreBar - renders a labeled horizontal score bar (0–10)
const ScoreBar = ({ label, value }) => { ... };
```

### Inline Logic Comments
Significant logic blocks include explanatory comments:
```jsx
// Fake progress steps (each ~15 seconds) while API runs in background
stepTimer.current = setInterval(() => {
  setStepIdx(i => (i < STEPS.length - 1 ? i + 1 : i));
}, 15000);
```

---

## Logging

The server uses prefixed console logs throughout for easy filtering in Cloud Run:

```
[coaching] Starting video analysis for user abc123xyz
[coaching] Session saved: abc123xyz_1744000000000
[analytics] session_analyzed { clientId: 'abc123xyz', mode: 'video', ... }
[gemini] Starting two-pass video analysis
[gemini] Pass 1 complete
[gemini] Pass 2 complete
[storage] Video uploaded: https://storage.googleapis.com/...
```

Prefixes used:
- `[coaching]` — coaching controller events
- `[gemini]` — Gemini service calls
- `[storage]` — GCS upload events
- `[analytics]` — GA4 Measurement Protocol events
- `[auth]` — authentication events

---

## Environment Variable Handling

All secrets and config come from environment variables (never hardcoded in source):

```js
const jwtToken = jwt.sign(
  { uid: userInfo.uid, email: userInfo.email },
  process.env.JWT_SECRET,           // from .env / Cloud Run secret
  { expiresIn: process.env.JWT_EXPIRES_IN || "7d" }
);
```

---

## CSS / Styling

The frontend uses a single global CSS file (`client/src/index.css`) with:
- CSS custom properties (`--brand`, `--green`, `--red`, `--muted`, etc.) for consistent theming
- BEM-inspired class naming (`.score-bar-wrap`, `.score-bar-fill`, `.tip-card-header`)
- No CSS frameworks — all styles are hand-written for full control

```css
:root {
  --brand:  #4f6ef7;
  --green:  #22c55e;
  --red:    #ef4444;
  --yellow: #eab308;
  --orange: #f97316;
  --purple: #a855f7;
  --bg:     #0f1117;
  --card:   #1a1d27;
  --text:   #f0f2ff;
  --muted:  #8b8fa8;
}
```
