# Catch the Ball

A fast-paced browser reaction game built with HTML, CSS and vanilla JavaScript. Catch glowing targets before they disappear, build combos, and beat your personal best.

**[Play Catch the Ball](https://bharadwajneelisetty-oss.github.io/Catch-The-Ball-Game/)**

## How to play

1. Choose Easy, Normal or Hard difficulty and a 15-, 30- or 60-second round.
2. Press **Start game** and click or tap the glowing ball before its countdown ring expires.
3. Each catch earns 10 points multiplied by your current combo (up to ×3). Every five consecutive catches increases the multiplier.
4. Missing a ball or tapping an empty part of the arena resets your streak. Try to beat your high score!

Press **P** or the pause button to pause and resume. The game also pauses when you switch away from its tab. Sound effects can be toggled on or off.

## Features

- Three timed round lengths and three difficulty levels with distinct target sizes and lifetimes.
- Live score, time remaining, combo streak, catches, misses and accuracy.
- Personal bests saved locally for each difficulty and round length.
- Animated countdown rings, target pops, particle bursts and score feedback.
- Pause, resume, restart and end-of-round results.
- Responsive, touch-friendly layout and support for reduced-motion preferences.
- Optional synthesized sound effects with no external audio assets.

## Tech stack

HTML5, CSS3, JavaScript, Web Audio API and localStorage. No dependencies, accounts or server required. High scores stay in your browser.

## Run locally

```bash
git clone https://github.com/bharadwajneelisetty-oss/Catch-The-Ball-Game.git
cd Catch-The-Ball-Game
open index.html  # macOS
```

On Windows or Linux, open `index.html` in your preferred browser.

## Deployment

The website is served as a static site with GitHub Pages from the `main` branch. No build step is required.
