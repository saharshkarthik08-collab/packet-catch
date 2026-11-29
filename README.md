# packet-catch
A minimalist, pixel-art HTTP 404 error experience featuring smart route recovery, multi-visit micro-stories, retro 8-bit sound effects, and an interactive 1-minute **Packet Catch** arcade mini-game. Built for the 24-hour challenge.

## ✨ Features
- **True HTTP 404 Status:** Automatically serves a 404 Not Found status code when hosted on static platforms like GitHub Pages, Vercel, or Netlify.
- **Swiss-Pixel Design:** Styled with crisp pixel fonts (`Press Start 2P` & `Silkscreen`) and sharp ink borders.
- **Smart Wayfinding:** Features Levenshtein route matching ("Did you mean...?") and instant path filtering.
- **Multi-Visit Micro-Story:** Adapts across visits (`Visit #1`, `Visit #2`, `Visit #3+`) using `localStorage`.
- **Packet Catch Mini-Game:** A responsive 1-minute arcade challenge where players steer a router paddle to catch green `200` packets and dodge red `404` glitches.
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
