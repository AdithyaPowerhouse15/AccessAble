# AccessAble — To make the Disabled, Able

Built for the **Atlas Hackathon** under **TC3 — Accessible Everything** (Technology), addressing the challenge that people with visual or hearing impairments face when accessing digital content[cite: 5, 6].

**AccessAble** is a lightweight, no-account browser toolkit designed to make information easier to read, hear, and understand directly on the user's device[cite: 5].

## Features

1. **Read Aloud (Text-to-Speech):** Reads pasted or typed text aloud with browser/system voice selection, adjustable playback speed (`0.6x`–`1.6x`), pause/resume, and stop controls[cite: 5].
2. **Live Captions:** Converts supported microphone speech into live text with multi-language selection, separate final/interim transcript handling, and a clear button[cite: 5].
3. **Colour Contrast Checker:** Compares text and background colors with live preview and contrast ratio feedback against WCAG AA/AAA readability benchmarks[cite: 5].
4. **Image Alt-Text Generator:** Generates editable first-draft image descriptions locally in the browser using `@xenova/transformers` (`Xenova/blip-image-captioning-base` with automatic fallback to `Xenova/vit-gpt2-image-captioning` and beam search), keeping images local after model download[cite: 5].
5. **Clear Writing:** Simplifies dense or wordy passages into clearer, easier-to-scan text with automatic simplification when more than three non-empty lines are entered[cite: 5].

## Privacy & Limitations

* **No account required:** Runs in a single HTML file (`accessable_tc3_v7.html`)[cite: 5].
* **Local captioning model:** Image descriptions are generated locally after downloading model files rather than sent to an external AI API, though automated captions and descriptions can still make mistakes and should be reviewed[cite: 5].
* **Browser support:** Live captions and speech synthesis depend on browser APIs and permissions[cite: 5].
