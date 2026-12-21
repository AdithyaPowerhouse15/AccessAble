# AI and Developmental Log — AccessAble

**Project:** AccessAble — *"To make the Disabled, Able"*\
**Challenge:** ATLAS Hackathon — TC3 (Accessible Everything)\
**Repository:** \https://github.com/AdithyaPowerhouse15/AccessAble\
**Live Prototype:** \https://adithyapowerhouse15.github.io/AccessAble/\
**Author:** Adithya Ganesh

---

## 1. Purpose & Privacy Model

AccessAble is a browser-based accessibility toolkit requiring no account or login. It groups 11 assistive tools across focused tabs (**Reading & Speech**, **Captions & Translate**, **Vision & Color**, **Camera Studio**, **Sign Language**, **About Project**, and **About Me**).

| Feature Area | Technology / Service | Data Handling |
| :--- | :--- | :--- |
| Read Aloud & AAC Board | Browser `speechSynthesis` API | Processed locally in the browser |
| Clear Writing Simplifier | Local JavaScript regex/rules | Processed locally in the browser |
| `.txt` / `.md` File Import | Browser `File.text()` API | Read locally; never uploaded |
| Colour Contrast & Vision Sim | Local WCAG math + SVG filters | Processed locally in the browser |
| Image Alt-Text Generator | Transformers.js (`Xenova/blip-image-captioning-base`, fallback `vit-gpt2`) | Model downloaded once & cached; images stay on device |
| Expression Reader | `@vladmandic/face-api` (`tinyFaceDetector` + `faceExpressionNet`) | Processed locally on live video stream |
| Sign Recognising Camera | MediaPipe Hands (`@mediapipe/hands`) | Hand landmarks processed locally on live video stream |
| Live Captions / Camera STT | Browser `SpeechRecognition` / `webkitSpeechRecognition` | Browser-dependent; may require internet |
| Translator | MyMemory public API (`api.mymemory.translated.net`) | **External call** — text entered is sent to MyMemory; avoid personal/sensitive data |

> **Demo consent note:** Camera, microphone, expression, and sign-language demos should only be run with consenting participants.

---

## 2. Development Timeline & Iterations

### Entry 1 — Initial Prototype & Core Accessibility Tools

* **Goal:** Build a single-file, no-login HTML/CSS/JS toolkit for reading, hearing, and vision barriers.
* **What was built:** Read Aloud (Tool 01), Live Captions (Tool 02), Colour Contrast Checker (Tool 03), and Clear Writing Simplifier (Tool 05).
* **Prompt used:** *"Create a single-file HTML, CSS, and JavaScript accessibility web app called AccessAble. Include four core browser-based tools: a Read Aloud tool using speechSynthesis with voice and speed controls, a Live Captions tool using the Web Speech API, a WCAG Colour Contrast checker with live preview, and a rule-based text simplifier."*

### Entry 2 — Navigation, Presets & Connected Pipelines

* **Goal:** Replace long scrolling with tabbed navigation and top-bar accessibility presets (**Low Vision**, **Reading Focus**, **Ruler**, **Visual Alerts**, **Shortcuts**).
* **What was built:** Sticky tab bar, connected tool flows (**Captions → Translate → Read Aloud**, **Alt-Text → Read Aloud**), `.txt` export buttons, and keyboard shortcuts (`Ctrl+Shift+R/S/C/L`).
* **Prompt used:** *"Refactor the AccessAble layout into a clean tabbed interface with a sticky top navigation bar. Add quick accessibility presets for Low Vision (high contrast/larger text), Reading Focus (dyslexia-friendly spacing), a horizontal Reading Ruler overlay, and Visual Alerts. Also add keyboard shortcuts and buttons to download outputs as .txt files."*

### Entry 3 — Local Browser AI & Vision Features

* **Goal:** Add AI-powered features that keep image and camera inputs local.
* **What was built:** Image Alt-Text Generator (Tool 04), Translator (Tool 06), Camera Speech-to-Text (Tool 07), Facial Expression Reader (Tool 08), Sign Language Guide (Tool 09), and Sign Recognising Camera (Tool 10).
* **Prompt used:** *"Add browser-based AI and camera tools to AccessAble: integrate @xenova/transformers (BLIP Base with ViT-GPT2 fallback) for local image alt-text generation, add a 25+ language Translator connected to Live Captions, and create Camera Studio and Sign Language tabs using @vladmandic/face-api for expression reading and MediaPipe Hands for real-time starter gesture recognition with auto-speak."*

### Entry 4 — Profile Section & Image Path Debugging

* **Goal:** Add **About Project** and **About Me** tabs with creator photo (`adithya.jpg`).
* **Bug encountered:** Relative image path `src="adithya.jpg"` did not render when viewing raw HTML in GitHub's `blob` view or from mismatched folders.
* **Resolution:** Verified exact lowercase filename (`adithya.jpg`) alongside the HTML file and hosted via **GitHub Pages** so relative assets resolve properly. Also tested a base64-embedded build (`accessable_tc3_v16_embedded.html`) as a standalone offline option, noting the larger file size (\~440 KB).
* **Prompt used:** *"Add an About Project tab explaining the ATLAS Hackathon TC3 mission and privacy boundaries, and an About Me tab with my bio, aerospace/robotics projects, achievements, and a photo using src='adithya.jpg'. Help troubleshoot why the relative image only renders alt text on GitHub."*

### Entry 5 — Feature Expansion (v16): File Import & AAC Board

* **Goal:** Reduce manual copy-pasting and add direct speech output for non-speaking users.
* **What was built:**
  * **Client-side `.txt` / `.md` import** in **Tool 01 (Read Aloud)** and **Tool 05 (Clear Writing)** (auto-simplifies if more than 3 non-empty lines).
  * **Tool 11 — Quick-Phrase Communication Board (AAC):** 12 tap-to-speak preset phrases plus a custom phrase input and **Add button** control using local `speechSynthesis`.
* **Prompt used:** *"Update AccessAble to add two new features: (1) a client-side .txt and .md file importer inside Read Aloud and Clear Writing so users don't have to copy-paste long text, and (2) a Quick-Phrase Communication Board (AAC) in the Sign Language tab with 12 tap-to-speak buttons and an option to speak or add custom phrases locally."*

---

## 3. Verification & Quality Checks

| Check | How It Was Verified | Result / Notes |
| :--- | :--- | :--- |
| Public access (no login) | Opened live GitHub Pages URL without signing in | Passes — loads directly |
| Colour contrast math | Tested dark/light hex pairs against WCAG AA (4.5:1 normal, 3:1 large) & AAA (7:1) | Passes — preview updates live with Protanopia/Deuteranopia/Tritanopia filters |
| Read Aloud & AAC Board | Tested voice dropdown, speed slider, pause/stop, and tap-to-speak buttons | Works locally via `speechSynthesis` |
| File import (`.txt` / `.md`) | Loaded local text files into Tools 01 and 05 | Text populates without server upload |
| Image rendering | Checked `About Me` tab on GitHub Pages | Renders `adithya.jpg` when placed in the same directory |
| Local AI models | Tested loading and fallback messages for BLIP/ViT-GPT2, face-api, and MediaPipe Hands | Progress bar & status messages update clearly |

---

## 4. Error Handling & Edge Cases

* **Unsupported browser APIs:** Displays clear inline status warnings if `speechSynthesis`, `SpeechRecognition`, or `navigator.mediaDevices.getUserMedia` is unavailable.
* **Microphone / Camera permission denied:** `try/catch` blocks stop active tracks, reset buttons, and show actionable error text instead of freezing the UI.
* **Image model load failure:** Falls back from `Xenova/blip-image-captioning-base` to `Xenova/vit-gpt2-image-captioning`; if both fail, re-enables the **Load image model** button with the error message.
* **Translator network / HTTP errors:** Checks `res.ok` and `responseData.translatedText`, disables the button while in flight, and reports errors cleanly.
* **File read errors:** `wireTextFileInput` catches unreadable files, displays a `.txt`/`.md` error status, and resets `input.value` so the same file can be re-selected.
* **Empty inputs:** Copy, download, translate, speak, and custom AAC buttons guard against empty strings and prompt the user via `aria-live="polite"` status regions.

---

## 5. Known Limitations

* Automated captions, translations, expression labels, hand-sign detections, and image descriptions can make mistakes and should always be reviewed for important use.
* **Sign Recognising Camera (Tool 10)** supports a starter set of handshapes rather than full regional sign languages (ASL/ISL grammar).
* **Translator (Tool 06)** depends on an external public endpoint (`MyMemory`) and requires an internet connection.
* **Live Captions / Camera STT** depend on browser support for the Web Speech API.

---

## 6. AI-Assisted Development Reflection

AI tools were used to accelerate HTML/CSS/JS prototyping, refactor tools into tabs, debug image loading paths, and expand documentation. All features, UI flows, and error states were reviewed and tested manually before submission.
