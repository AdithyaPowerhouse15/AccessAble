# AI & Development Log
## Project: AccessAble — To make the Disabled, Able

### 1. Project Overview

AccessAble is a single-file, browser-based accessibility toolkit (`accessable_tc3_v12.html`) built for the **Atlas Hackathon** under **TC3 — Accessible Everything** (Technology).

The project helps people who experience visual, hearing, reading, or communication barriers access digital information more easily—combining 10 practical tools into a responsive, tabbed interface with no account registration required.

### 2. Problem Identification

People with visual or hearing impairments—as well as readers dealing with dense text, low-contrast layouts, or language barriers—frequently face obstacles online.

Key challenges addressed:
- Written content can be hard to consume without audio support.
- Long or dense paragraphs are difficult to scan and understand.
- Images often lack meaningful alternative text.
- Spoken audio, lectures, and face-to-face demos benefit from live captions.
- Poor colour contrast and colour-vision deficiencies reduce readability.
- Language and sign-language barriers limit communication.

### 3. Features Developed (10 Tools Across 5 Grouped Tabs)

A sticky top navigation bar organizes tools into a **Home** dashboard and five focused tabs so users do not have to scroll endlessly.

**Global Accessibility Presets & Shortcuts**
- **Low Vision:** Larger base font size, higher contrast, and thicker borders.
- **Reading Focus:** Dyslexia-friendly spacing, taller line height, and a warm cream background tint.
- **Reading Ruler:** Horizontal highlighted guide that follows the mouse cursor (`Ctrl+Shift+L`).
- **Visual Alerts:** Pulsing bordered status notifications for Deaf and hard-of-hearing users.
- **Keyboard Shortcuts Modal:** `Ctrl+Shift+R` (Read aloud), `Ctrl+Shift+S` (Stop speech), `Ctrl+Shift+C` (Toggle Live Captions), `Ctrl+Shift+L` (Toggle Reading Ruler), and `Esc` (Close dialog).

**Tab 1: Reading & Speech**
- **01. Read Aloud:** Uses the Web Speech Synthesis API with a dropdown of all available browser/system voices, playback speed slider (`0.6x`–`1.6x`), and pause/resume/stop controls.
- **05. Clear Writing:** Rule-based text simplifier that replaces selected complex words/phrases and breaks up dense sentences; triggers automatically when more than three non-empty lines are entered, with **Read simplified aloud** and **Download `.txt`**.

**Tab 2: Captions & Translate**
- **02. Live Captions:** Uses browser speech recognition (`SpeechRecognition` / `webkitSpeechRecognition`) with language selection, separated final and interim transcript handling, a clear button, **Download `.txt`**, and **Send to Translator →**.
- **06. Translator:** Translates text across 25+ languages with **Auto-detect**, language swap, copy, **Read aloud**, and **Download `.txt`** using the public MyMemory translation endpoint.

**Tab 3: Vision & Color**
- **03. Colour Contrast & Vision Simulator:** Computes WCAG AA/AAA contrast ratios with a live preview alongside inline SVG `<feColorMatrix>` simulations for **Protanopia**, **Deuteranopia**, and **Tritanopia**.
- **04. Image Alt-Text Generator:** Generates editable first-draft descriptions locally in the browser using `@xenova/transformers` (`Xenova/blip-image-captioning-base` with automatic fallback to `Xenova/vit-gpt2-image-captioning`) and beam search (`num_beams: 3`, `max_new_tokens: 64`), plus **Read aloud**.

**Tab 4: Camera Studio**
- **07. Camera Speech-to-Text:** Live camera preview (front/rear) combined with microphone speech capture, **Read aloud**, **Send to Read Aloud →**, and **Download `.txt`**.
- **08. Expression Reader & Read Aloud:** Detects facial expressions locally via `@vladmandic/face-api` (`tinyFaceDetector` + `faceExpressionNet`) with a bounding-box overlay, confidence scores, and optional **Auto-announce changes**.

**Tab 5: Sign Language**
- **09. Sign Language Guide:** Filterable visual/text reference (`All`, `Everyday phrases`, `Alphabet basics`, `Camera-detectable`) for common starter signs and handshapes.
- **10. Sign Recognising Camera:** Uses **MediaPipe Hands** locally in the browser to track 21 hand landmarks and recognise starter gestures (*Hello / Open Palm*, *Thumbs Up / Yes*, *Thumbs Down / No*, *Peace / V*, *One / Point*, *I Love You*, *Fist / Letter A*, *Letter L*, and *OK*), with an editable sign log, **Auto-speak new signs**, and **Download `.txt`**.

**Connected Pipelines**
- Live Captions → Send to Translator → Read Aloud
- Image Alt-Text → Read Aloud
- Clear Writing → Read simplified aloud
- Camera Speech-to-Text → Send to Read Aloud

### 4. AI Usage and Development Process

AI tools were used as development assistants throughout iterative versions (`v3` → `v12`) to:
- Draft, refactor, and style HTML5, CSS3, and modular JavaScript.
- Debug asynchronous Web Speech voice loading and duplicate interim speech transcripts.
- Explore browser-compatible machine learning models for image captioning, facial expression detection, and hand-landmark tracking.
- Design the tabbed navigation, accessibility presets, connected pipelines, and export features.

All vision and media analysis (image captioning, expression reading, and hand-landmark tracking) runs **locally in the browser** after initial model downloads, with no custom backend or paid AI API required. Clear Writing uses deterministic JavaScript rules rather than a generative language model.

### 5. Technology Stack

| Technology | Purpose |
|---|---|
| HTML5 & CSS3 | Structure, responsive layout, presets, and accessible controls |
| JavaScript (ES Modules) | Application state, tab navigation, text simplification, and exports |
| Web Speech Synthesis API | Read-aloud speech, voice list, and playback speed control |
| Web Speech Recognition API | Live microphone captions and language selection |
| `@xenova/transformers` | In-browser image-to-text pipeline (`BLIP Base` / `ViT-GPT2`) |
| `@vladmandic/face-api` | Local facial expression detection (`tinyFaceDetector` + `faceExpressionNet`) |
| `@mediapipe/hands` | Local 21-point hand-landmark tracking for starter sign recognition |
| MyMemory REST API | Public endpoint for multi-language text translation |
| Inline SVG Filters | Real-time colour-blindness simulations (`<feColorMatrix>`) |

### 6. Development Challenges & Resolutions

- **Image Model Access Error:** Attempting to load `Xenova/blip-image-captioning-large` returned an unauthorized error on `tokenizer.json`. Switching back to `@xenova/transformers@2.17.2` with `Xenova/blip-image-captioning-base` and an automatic fallback to `Xenova/vit-gpt2-image-captioning` resolved the failure.
- **Interim Caption Duplication:** Streaming interim speech results initially appended repeated words to the transcript textarea. Tracking `finalTranscript` separately from live `interim` text fixed duplication.
- **Browser & Hardware Variability:** Speech recognition support, available TTS voices, and local ML inference speeds vary across browsers and devices.
- **Model Accuracy Limits:** Quantized local captioning models, lighting-sensitive expression/hand detection, and rule-based text simplification can miss nuance or context, so all generated outputs remain editable for human review.
- **Object URL Cleanup:** Moved `URL.revokeObjectURL()` into `finally` blocks to prevent memory leaks during image analysis errors.

### 7. Privacy and Accessibility Considerations

- No account registration or login required.
- Images and camera streams are processed locally on the user's device after model downloads.
- The **Translator** is the only feature that sends user text to an external public endpoint (MyMemory).
- Status updates use `aria-live="polite"`, and interactive controls support keyboard navigation and global shortcuts.
- Users are reminded to verify automated captions, translations, expressions, sign detections, and descriptions.

### 8. Current Development Status

All 10 tools, grouped tabs, accessibility presets, connected pipelines, `.txt` downloads, and keyboard shortcuts are implemented in `accessable_tc3_v12.html`.

### 9. Future Scope

- Expand sign recognition beyond starter handshapes toward dynamic gestures and regional sign languages (e.g., fuller ISL/ASL sets).
- Improve accuracy on charts, diagrams, and text-heavy images.
- Explore more context-aware text simplification while preserving fast, offline-friendly performance.
- Conduct broader cross-browser, mobile, and screen-reader usability testing.

### 10. Conclusion

AccessAble demonstrates how modern web APIs and browser-based machine learning can deliver a comprehensive, zero-account accessibility toolkit inside a single HTML file. While it remains a prototype that benefits from human review and further testing, it shows a practical path toward making digital content more inclusive without paid AI services or complex setup.
