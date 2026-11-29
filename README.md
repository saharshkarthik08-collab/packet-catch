# packet-catch
A minimalist, pixel-art HTTP 404 error experience featuring smart route recovery, multi-visit micro-stories, retro 8-bit sound effects, and an interactive 1-minute **Packet Catch** arcade mini-game. Built for the 24-hour challenge.

## ✨ Features
**Real 404 Status: Automatically shows a true "Not Found" error when someone lands on a broken link.

**Pixel-Art Design: Clean retro look with sharp fonts and borders.

**Smart Search: Suggests the correct pages if a user types a wrong URL.

**Visitor Memory: Remembers how many times someone visits using browser storage.

**Mini-Game: Includes a fun 1-minute "Packet Catch" game to play while lost.

Works Everywhere: Fully responsive and easy to use with both touchscreens and keyboards.
- 
  # 🚀 How to Run Locally

Because this project is entirely self-contained in a single **`404.html`** file with zero external dependencies or build steps, running it locally is instant:

1. Clone or download this repository to your computer.
2. Double-click the **`404.html`** file, or open it directly in any modern web browser (Chrome, Safari, Firefox, Edge).
3. *(Optional)* To test local server behavior with a real HTTP status code:
   - Open your terminal in the project folder and run a simple static server (e.g., Python):
     ```bash
     python3 -m http.server 8000
     ```
   - Open `http://localhost:8000/this-does-not-exist` in your browser.
  
     * [https://saharshkarthik08-collab.github.io/packet-catch/](https://saharshkarthik08-collab.github.io/packet-catch/)
- **Test Broken Link:** [https://saharshkarthik08-collab.github.io/packet-catch/this-page-does-not-exist](https://saharshkarthik08-collab.github.io/packet-catch/this-page-does-not-exist)

---

## 🛠️ AI Tools Disclosure
- **Gemini (Google):** Used as an AI collaborator during development to structure the single-file architecture, draft the Web Audio 8-bit synthesizer logic, and ensure WCAG-compliant keyboard/touch accessibility for the arcade canvas.
# SHORT STORY OF IDEA

  Encountering a dead end on a website is a bland and cold experience if met with a 404 error page. We wanted to change that, by building something fun that users might actually want to linger on and play. So, we developed 404 // Lost & Found (Packet Catch), a pixel art error page with a swiss editorial flair that combines intelligent Levenshtein route recovery and multi-visit micro-stories with a frantic 1-minute arcade mini-game. It is built entirely as a single 404.html file with no frameworks, using vanilla html5 canvas for silky smooth 60fps packet steering and the web audio api for 8bit synthesized sfx, all while maintaining complete wcag, keyboard and touch accessibility and an authentic 404 status code.
