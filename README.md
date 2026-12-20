# AccessAble — To make the Disabled, Able

Built for the **Atlas Hackathon** under **TC3 — Accessible Everything** (Technology), addressing the challenge that people with visual or hearing impairments face when accessing digital content[cite: 6, 12].

**AccessAble** is a single-file, no-account browser toolkit (`accessable_tc3_v12.html`) designed to make information easier to read, hear, and understand right on the user's device[cite: 12].

---

## Navigation & Accessibility Presets

* **Tabbed Home Hub:** Jump straight to **Reading & Speech**, **Captions & Translate**, **Vision & Color**, **Camera Studio**, or **Sign Language** from the sticky top bar without scrolling[cite: 12].
* **One-Click Presets (Top Bar):**
  * **Low Vision:** Scales up text size, increases contrast, and thickens borders[cite: 12].
  * **Reading Focus:** Applies dyslexia-friendly spacing, taller line height, and a warm cream background tint[cite: 12].
  * **Ruler:** Toggles a horizontal reading ruler that follows your mouse cursor (`Ctrl+Shift+L`)[cite: 12].
  * **Visual Alerts:** Adds pulsing bordered status notifications for Deaf/hard-of-hearing users[cite: 12].
* **Keyboard Shortcuts:** Press **Shortcuts** in the top bar for quick controls (`Ctrl+Shift+R` Read aloud, `Ctrl+Shift+S` Stop speech, `Ctrl+Shift+C` Toggle Live Captions, `Ctrl+Shift+L` Toggle Reading Ruler)[cite: 12].

---

## Included Tools (10 Total)

### 1. Reading & Speech Tab
* **01. Read Aloud (Text-to-Speech):** Reads pasted or typed text aloud with a dropdown of available browser/system voices, playback speed slider (`0.6x`–`1.6x`), and pause/resume/stop controls[cite: 12].
* **05. Clear Writing:** Rule-based text simplifier that replaces selected complex words/phrases and breaks up dense sentences; triggers automatically when more than three non-empty lines are entered, with **Read simplified aloud** and **Download `.txt`**[cite: 12].

### 2. Captions & Translate Tab
* **02. Live Captions:** Converts supported microphone speech into live text with language selection, separated final/interim transcript handling, a clear button, **Download `.txt`**, and **Send to Translator →**[cite: 12].
* **06. Translator:** Translates text across 25+ languages with **Auto-detect**, language swap, copy, **Read aloud**, and **Download `.txt`** using the public MyMemory translation endpoint[cite: 12].

### 3. Vision & Color Tab
* **03. Colour Contrast & Vision Simulator:** Computes WCAG AA/AAA contrast ratios with a live preview alongside SVG color-matrix simulations for **Protanopia**, **Deuteranopia**, and **Tritanopia**[cite: 12].
* **04. Image Alt-Text Generator:** Generates editable first-draft image descriptions locally in the browser using `@xenova/transformers` (`Xenova/blip-image-captioning-base` with automatic fallback to `Xenova/vit-gpt2-image-captioning` and beam search), plus **Read aloud**[cite: 12].

### 4. Camera Studio Tab
* **07. Camera Speech-to-Text:** Live camera preview (front/rear) combined with microphone speech capture, **Read aloud**, **Send to Read Aloud →**, and **Download `.txt`**[cite: 12].
* **08. Expression Reader & Read Aloud:** Detects facial expressions locally via `@vladmandic/face-api` (`tinyFaceDetector` + `faceExpressionNet`) with a bounding-box overlay, confidence scores, and optional **Auto-announce changes**[cite: 12].

### 5. Sign Language Tab
* **09. Sign Language Guide:** Filterable visual/text reference (`All`, `Everyday phrases`, `Alphabet basics`, `Camera-detectable`) for common starter signs and handshapes[cite: 12].
* **10. Sign Recognising Camera:** Uses **MediaPipe Hands** locally in the browser to track 21 hand landmarks and recognise starter gestures (*Hello / Open Palm*, *Thumbs Up / Yes*, *Thumbs Down / No*, *Peace / V*, *One / Point*, *I Love You*, *Fist / Letter A*, *Letter L*, and *OK*), with an editable sign log, **Auto-speak new signs**, and **Download `.txt`**[cite: 12]
