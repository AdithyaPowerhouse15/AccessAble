# AI & Development Log
## Project: AccessAble — To make the Disabled, Able

### 1. Project Overview

AccessAble is a browser-based accessibility toolkit built for the Atlas Hackathon under **TC3 — Accessible Everything**, designed to make digital information easier to read, hear, and understand[cite: 5, 6].

The project supports users who experience challenges with reading, understanding dense text, listening to content, or accessing visual information[cite: 5, 6].

The application brings multiple accessibility tools together in a single, responsive interface with no account registration required[cite: 5].

### 2. Problem Identification

People with visual or hearing impairments—as well as readers dealing with complex text or low-contrast layouts—often face barriers when accessing digital content[cite: 5, 6].

Key problems identified:
- Written content can be difficult to consume without audio support.
- Long or dense paragraphs can be hard to scan and understand.
- Images often lack descriptive alt text.
- Spoken audio or presentations benefit from real-time captions.
- Low text-to-background contrast reduces readability.

### 3. Features Developed

**A. Read Aloud**
Uses the browser's built-in Speech Synthesis API to read text aloud, with a voice selector populated from available system/browser voices, a playback speed slider (`0.6x`–`1.6x`), and pause/resume and stop controls[cite: 5].

**B. Live Captions**
Uses browser speech recognition (`SpeechRecognition` / `webkitSpeechRecognition`) to turn microphone speech into text, with language selection, separate final and interim transcript handling so interim guesses do not duplicate text, and a clear button[cite: 4, 5].

**C. Colour Contrast Checker**
Computes contrast ratios from foreground and background hex colours using relative luminance and checks readability against WCAG AA and AAA criteria with a live preview[cite: 5].

**D. Image Alt-Text Generator**
Generates editable draft descriptions for uploaded images locally in the browser using `@xenova/transformers`, configured with `Xenova/blip-image-captioning-base` (and automatic fallback to `Xenova/vit-gpt2-image-captioning`) using beam search (`num_beams: 3`, `max_new_tokens: 64`)[cite: 3, 5].

**E. Clear Writing**
Uses deterministic JavaScript text rules to replace selected complex words/phrases and format sentences, automatically generating a simplified draft when the input has more than three non-empty lines[cite: 5].

**F. Translator**
Translates text between supported languages with auto-detect, language swap, copy, and read-aloud support using a public translation endpoint (requires internet).

### 4. AI Usage and Development

AI assistance was used throughout development to:
- Draft and refine HTML, CSS, and JavaScript across iterative versions (`v3` through `v7`)[cite: 1, 2, 3, 4, 5].
- Debug browser APIs (asynchronous `speechSynthesis` voice loading and interim speech caption duplication)[cite: 2, 4].
- Select and configure browser-compatible captioning models and decoding settings[cite: 2, 3].
- Structure UI controls, status messages, and accessibility notes[cite: 5].

Image captioning runs locally in the browser after downloading model files, without sending images to an external AI API[cite: 5]. Clear Writing uses deterministic rules rather than a generative language model[cite: 5].

### 5. Technology Stack

| Technology | Purpose |
|---|---|
| HTML5 | Page structure and accessible controls |
| CSS3 | Layout, responsive grid, and visual styling |
| JavaScript (ES Modules) | Tool logic, DOM state, and text simplification |
| Web Speech Synthesis API | Read-aloud speech, voice list, and rate control |
| Web Speech Recognition API | Live microphone captioning and language selection |
| `@xenova/transformers` | In-browser image-to-text pipeline execution |
| BLIP Base / ViT-GPT2 | Local image captioning and fallback support |

### 6. Development Challenges & Resolutions

- **Model File Access:** An attempt to load `Xenova/blip-image-captioning-large` failed with an unauthorized error on `tokenizer.json`, so the app was updated to use `Xenova/blip-image-captioning-base` with a fallback to `Xenova/vit-gpt2-image-captioning`[cite: 3, 5].
- **Initial Download & Inference Time:** Downloading model weights and running local inference depends on network speed, browser cache, and device hardware (WebGPU/WASM)[cite: 2, 5].
- **Captioning Accuracy Limits:** Local captioning models can still miss fine details in charts, diagrams, or embedded text, so generated alt text remains editable for human review[cite: 5].
- **Interim Transcript Duplication:** Streaming interim results initially appended repeated words until finalized text was tracked separately from live interim text[cite: 4, 5].
- **Browser & Rule Limitations:** Available voices, speech recognition support, and rule-based text simplification vary across browsers and sentence contexts, requiring user review[cite: 5].

### 7. Privacy and Accessibility Considerations

- No account or login is required[cite: 5].
- Uploaded images are processed locally in the browser rather than sent to an external captioning API[cite: 5].
- Generated alt text and simplified drafts are editable and include reminders to verify accuracy and meaning[cite: 5].
- Status regions use `aria-live="polite"` and controls are keyboard-accessible[cite: 5].

### 8. Current Development Status

All five core tools are implemented in `accessable_tc3_v7.html`, including voice and speed selection in Read Aloud, language selection and transcript clearing in Live Captions, WCAG contrast checks, local BLIP Base captioning with fallback, and rule-based Clear Writing[cite: 5].

### 9. Future Scope

- Test across additional browsers, operating systems, and screen readers/keyboard workflows.
- Improve handling of charts, diagrams, and text-heavy images.
- Explore more context-aware text simplification while keeping fast, offline-friendly behavior.
- Expand language options and test microphone/speech behavior across locales.

### 10. Conclusion

AccessAble shows how standard web APIs and local browser models can deliver practical accessibility tools—reading text aloud, providing live captions, checking contrast, drafting image descriptions, and simplifying text—without accounts or paid AI APIs[cite: 5]. As a prototype, it remains subject to browser differences and model limitations and benefits from human review and further testing[cite: 5].
