# 5) Code Styling and Comments

## Coding Standards

All code in AuraBoard follows two strict conventions required for CS651:

---

## 1. Consistent camelCase Naming

Every variable, function, parameter, and file export uses **camelCase** throughout the entire codebase.

### ✅ Correct Examples

```js
// Variables — camelCase
const accessToken      = tokenRes.data.access_token;
const hashKey          = generateHash(userId + photoUrl);
const audioUrl         = await storageService.uploadAudio(audioFile, userId);
const dashboardData    = await api.get("/dashboard");

// Functions — camelCase
const analyzePhoto         = async (req, res) => { ... };
const generateAuraReport   = async (photoSummaries, audioSummaries) => { ... };
const uploadAudio          = async (audioFile, userId) => { ... };
const loginWithToken       = (token) => { ... };

// React components — PascalCase (industry standard for components)
const LoginPage    = () => { ... };
const AuraCard     = ({ report }) => { ... };
const VoiceRecorder = (props) => { ... };

// React hooks — camelCase with 'use' prefix
const useAuth  = () => useContext(AuthContext);
const { user, loading, loginWithToken, logout } = useAuth();
```

### ❌ Incorrect (never used)
```js
// No snake_case
const access_token = ...;
const user_photos  = ...;

// No PascalCase for regular functions/variables
const AnalyzePhoto = ...;
const HashKey      = ...;
```

---

## 2. Full Code Comments

Every file, every function, and every non-obvious line is commented.

### File Header Comment (every file has this)
```js
/**
 * services/geminiService.js - Google Gemini API Wrapper
 * Provides abstraction for all three Gemini API calls:
 *   1. analyzePhotoWithGemini  - Vision API (STEP 3b) --> outputXXX
 *   2. analyzeAudioWithGemini  - Audio API  (STEP 4b) --> outputYYY
 *   3. generateAuraReport      - Cross-modal (STEP 5) --> outputZZZ
 * Author: Abhinay Konuri | CS651 Project 2
 */
```

### JSDoc Function Comments (every function has this)
```js
/**
 * analyzePhotoWithGemini - STEP 3b
 * Sends a photo URL to Gemini Vision and extracts emotional metadata.
 * @param {string} photoUrl - Public URL of the photo to analyze
 * @returns {Object} outputXXX - { emotionalTone, colorMood, socialContext,
 *                                 activityType, sceneType, confidenceScore }
 */
const analyzePhotoWithGemini = async (photoUrl) => {
  // Build the Gemini prompt requesting specific JSON fields
  const prompt = `Analyze this photo and return a JSON object...`;

  // Fetch the image and convert to base64 for Gemini inline data
  const imageResponse = await fetch(photoUrl);
  const imageBuffer   = await imageResponse.arrayBuffer();
  const base64Image   = Buffer.from(imageBuffer).toString("base64");

  // Send image + prompt to Gemini Vision model
  const result = await model.generateContent([prompt, { inlineData: { data: base64Image, mimeType } }]);

  // Clean potential markdown code fences Gemini sometimes adds
  const text  = result.response.text().trim();
  const clean = text.replace(/```json|```/g, "").trim();

  return JSON.parse(clean);
};
```

### Inline Comments (for non-obvious logic)
```js
// Generate hash key: SHA256(userId + photoUrl) — used as Firestore document ID
// This prevents re-processing photos already analyzed (deduplication - STEP 3a)
const hashKey = generateHash(userId + photo.url);

// Check if this photo has already been processed and stored in Firestore
const existing = await db.collection("photo_analysis").doc(hashKey).get();

// Only add to newPhotos[] if not already in the database
if (!existing.exists) {
  newPhotos.push(photo);
}
```

### React Component Comments
```jsx
/**
 * components/VoiceRecorder.jsx - MediaRecorder Voice Recording UI
 * Handles browser-based audio recording using the MediaRecorder API.
 * Captures up to 60 seconds of audio, displays live waveform animation,
 * and POSTs the recorded WebM blob to /api/audio/upload (STEP 4a).
 * Author: Samuel Paul Chetty | CS651 Project 2
 */
const VoiceRecorder = ({ onRecordingComplete }) => {
  // mediaRecorder — holds the active MediaRecorder instance
  const [mediaRecorder, setMediaRecorder] = useState(null);
  // isRecording — controls waveform animation and button state
  const [isRecording, setIsRecording]     = useState(false);
  // timeLeft — countdown timer displayed to user (starts at 60)
  const [timeLeft, setTimeLeft]           = useState(60);

  // startRecording — requests microphone access and begins recording
  const startRecording = async () => {
    // Request microphone permission from browser
    const stream = await navigator.mediaDevices.getUserMedia({ audio: true });
    ...
  };
```

---

## Summary Checklist

| Standard | Status |
|---|---|
| ✅ camelCase for all variables and functions | Applied throughout |
| ✅ PascalCase for React components | Applied throughout |
| ✅ File header JSDoc comment on every file | Applied throughout |
| ✅ JSDoc `@param` / `@returns` on every function | Applied throughout |
| ✅ Inline comments on all non-obvious logic | Applied throughout |
| ✅ Author name on every file | Applied throughout |
| ✅ Step references (STEP 3b, STEP 4a, etc.) in relevant code | Applied throughout |
