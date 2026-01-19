# Bingo Caller

A sleek, modern, web-based Bingo number generator featuring a dark-mode "glassmorphism" aesthetic, 3D animations, and sound effects. This application runs entirely in the browser with no backend requirements, contained within a single HTML file.

## ✨ Features

* **Dynamic Setup:** Configure the maximum number (1-99) and input already drawn numbers to resume a game in progress.
* **Immersive UI:** Built with a responsive, dark-mode interface using glassmorphism effects and neon accents.
* **3D Animations:** Numbers appear with a satisfying 3D tumbling animation.
* **Live Board:** An auto-sizing grid tracks drawn numbers in real-time.
* **Audio Support:** plays a sound effect when a number is called.
* **Collision Prevention:** Logic ensures the same number is never called twice.
* **Responsive:** Works on desktop and tablet screens with a fixed-viewport layout (no scrolling).

## 🚀 Quick Start

### Prerequisites

* A modern web browser (Chrome, Firefox, Safari, Edge).

### Installation

1. Download the `index.html` file.
2. **Optional (for sound):** Place an audio file named `bingo_pop.mp3` in the same directory as the HTML file.
* *Note: If no audio file is present, the game will still function perfectly, just without sound.*


3. Open `index.html` in your browser.

## 🎮 How to Use

1. **Setup:** Upon opening, a modal will appear.
* **Max Number:** Set the highest number for the game (standard Bingo is usually 75 or 90).
* **Already Drawn:** If you are digitizing a physical game halfway through, type the numbers already called (e.g., `5, 12, 44`).
* Click **Start Game**.


2. **Playing:**
* Click **CALL NEXT NUMBER** to generate a random number.
* The number will tumble on the main stage and highlight on the grid below.


3. **Reset:**
* Click **Reset Board** to clear the grid and return to the Setup screen.



## 🎨 Customization

The visual style is handled via CSS variables at the top of the `<style>` block in the HTML. You can easily modify the color scheme by editing these values:

```css
:root {
    --bg-color: #1a1a1a;        /* Background Color */
    --accent-blue: #00f3ff;     /* Primary Neon Color */
    --accent-green: #39ff14;    /* Highlight/Active Color */
}

```

## 🛠️ Technologies Used

* **HTML5** (Semantic structure)
* **CSS3** (Flexbox, Grid, CSS Variables, Keyframe Animations, Backdrop Filter)
* **Vanilla JavaScript** (ES6+, DOM manipulation, Audio API)

## ⚡ Vibe Check

The project is vibecoded using Google Antigravity.