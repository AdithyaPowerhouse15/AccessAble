# AccessAble — To make the Disabled, Able

Built for the **Atlas Hackathon** under **TC3 — Accessible Everything** (Technology), addressing the challenge that people with visual or hearing impairments face when accessing digital content.

**AccessAble** is a lightweight, no-account browser toolkit designed to make information easier to read, hear, and understand directly on the user's device.

## Features

1. **Read Aloud (Text-to-Speech):** Reads pasted or typed text aloud with browser/system voice selection, adjustable playback speed (`0.6x`–`1.6x`), pause/resume, and stop controls.
2. **Live Captions:** Converts supported microphone speech into live text with multi-language selection, separate final/interim transcript handling (preventing duplicate text), and a clear button.
3. **Colour Contrast Checker:** Compares text and background colors with live preview and contrast ratio feedback against WCAG AA and AAA readability benchmarks.
4. **Image Alt-Text Generator:** Generates editable first-draft image descriptions locally in the browser using `@xenova/transformers` (`Xenova/blip-image-captioning-base` with automatic fallback to `Xenova/vit-gpt2-image-captioning` and beam search decoding), keeping images local after model download.
5. **Clear Writing:** Simplifies dense or wordy passages into clearer, easier-to-scan text using rule-based JavaScript replacements, with automatic simplification when more than three non-empty lines are entered.
6. **Translator:** Translates text between 25+ languages (including auto-detect, Indian languages, and major global languages) with language swap, copy, and read-aloud support using a public translation endpoint (`MyMemory`).
7. **Camera Speech-to-Text & Read Aloud:** Combines a live front/rear camera preview with microphone speech-to-text capture, read-aloud playback, copy/clear controls, and direct handoff to Read Aloud (`01`).
8. **Camera Expression Reader & Read Aloud:** Detects facial expressions (`neutral`, `happy`, `sad`, `angry`, `fearful`, `disgusted`, `surprised`) locally in the browser using `@vladmandic/face-api` (`tinyFaceDetector` + `faceExpressionNet`), draws a live overlay with confidence scores, and reads expressions aloud manually or automatically when they change.

## How to Run

1. Download or clone the repository.
2. Open `accessable_tc3_v10.html` in a modern browser (Chrome or Edge recommended for full speech recognition support).
3. Allow microphone and/or camera permissions when using Live Captions, Camera Speech-to-Text, or the Camera Expression Reader.

## Privacy & Limitations

* **No account required:** Runs in a single HTML file (`accessable_tc3_v10.html`).
* **Local vision & expression models:** Both image captioning and facial expression detection run locally in the browser after downloading model files; no images or video frames are sent to an external server.
* **Online translator:** The Translator tool sends text to the public MyMemory API when translating and requires an internet connection.
* **Browser support & accuracy:** Live captions and speech synthesis depend on browser APIs and available system voices. Automated captions, translations, descriptions, and expression predictions can make mistakes and should be reviewed.

## Tech Stack

* **HTML5, CSS3, JavaScript (ES Modules)**
* **Web Speech API** (`SpeechSynthesis` & `SpeechRecognition`)
* **MediaDevices API** (`getUserMedia` for camera & microphone)
* **Transformers.js** (`@xenova/transformers`) — BLIP Base / ViT-GPT2
* **face-api** (`@vladmandic/face-api`) — Tiny Face Detector & Face Expression Net
* **MyMemory Translation API**
