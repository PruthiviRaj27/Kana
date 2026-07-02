# 🌸 Kana Practice

A clean, beautiful, single-page web application to master the Japanese alphabets (**Hiragana** and **Katakana**). Built with zero dependencies, raw HTML5, CSS3, and Vanilla JavaScript, this offline-ready application is designed to be highly responsive, lightweight, and visual.

---

## 🎮 Features & Modes of Learning

**Kana Practice** provides six different worldwide famous learning techniques to cater to all styles of language practice:

1. **Flashcards (Active Recall)**: Standard 3D card-flipping drill with full keyboard control support (`Space` to flip, `Arrow Right` for correct, `Arrow Left` for review).
2. **Multiple Choice (Recognition)**: A 4-option quiz grid featuring smart distractors generated from sibling character rows.
3. **Keyboard Typing (Production)**: Active recall typing test where you type the Romaji transcript for a displayed Japanese character.
4. **Matching Pairs (Memory Game)**: Interactive 8-card memory grid matching Kana characters with Romaji sounds.
5. **Writing Board (Kinesthetic sketching)**: Canvas sketchpad featuring:
   * **Calligraphy Brush**: organically tapers line thickness dynamically based on mouse/finger drawing speed.
   * **Dotted Quadrant Guidelines**: traditional quadrant crosshair box (田) assisting in stroke alignment.
   * **Faint Tracing Guide**: toggleable background template.
6. **Speed Rush (Cognitive Speed)**: Rapid-fire True/False match challenge against a 3.0-second countdown bar.

---

## 📱 Mobile Responsiveness & Layout
- **Fluid Layout**: Adapts from wide monitors down to the narrowest mobile screens (e.g. iPhone, SE) with zero layout overflow.
- **Smart Touch Elements**: Grid layouts auto-wrap or stack into single-column lists on smaller viewports to provide comfortable touch targets.
- **Canvas Scaling Match**: Skips coordinate drift on touch interfaces by computing scaling multipliers (`scaleX`, `scaleY`) dynamically during sketch tracking.

---

## 💾 Additional Premium Features
- **Local Storage Progress**: Remembers checkbox parameters, selected study mode, Light/Dark theme overrides, and lifetime performance counts.
- **Progress Scorecard**: Footer panel reflecting your lifetime session completes and overall accuracy metrics.
- **Reward Animations**: Particle canvas confetti celebration waterfall triggering on high-accuracy results (80%+).
- **Silent Study**: Completely audio-free and voice-synthesis-free to ensure focused, quiet drills.

---

## 📂 Run Locally
The app is entirely self-contained in a single index file. 

To run:
1. Clone the repository:
   ```bash
   git clone https://github.com/your-username/Kana.git
   ```
2. Double-click or open `index.html` in any modern web browser (Chrome, Safari, Firefox, Edge).
   * No local server, bundlers, or package installations required!

---

## 🎨 Technology Stack
- **Structure**: Semantic HTML5.
- **Styles**: Raw CSS3 custom variables (Light/Dark themes) and keyframe animations.
- **Logic**: Vanilla ES6 JavaScript.
- **Icons**: Inline vector SVGs (offline-compatible).
- **Fonts**: Google Fonts (Noto Sans JP, Outfit, Inter).

---

## 📄 License & Copyright
© 2026 [pruthivirajm1997@gmail.com](mailto:pruthivirajm1997@gmail.com). All rights reserved.

