# MagicUno

MagicUno is a browser-based life counter and round tracker for two-player tabletop card games, inspired by Magic: The Gathering. Customize each player's name and starting life total, then track the match through an animated, fantasy-themed interface.

## Features

- Two-player setup with custom names
- Configurable starting life total
- Increase or decrease life with dedicated controls
- Animated liquid-filled life orbs
- Round counter
- Match playtime timer
- Confirmation dialog before quitting
- Input validation
- Win screen and winner announcement
- Sound effects for setup, buttons, life changes, defeat, and victory
- Responsive landscape layout for mobile devices

## How to Play

1. Open `index.html` in a modern web browser.
2. Enter names for both players.
3. Set the starting life total.
4. Select **Start Game**.
5. Use **+** and **-** below each player to adjust their life.
6. Select **Next Round** to advance the round counter.
7. The game ends when either player's life reaches zero. The remaining player is announced as the winner.
8. Select **Quit** to confirm or cancel ending the match.

## Run Locally

This project has no dependencies or build step. It can be run by opening [index.html](index.html) directly in a browser.

For a more consistent local setup, serve the repository with any static server. For example, with Python:

```powershell
python -m http.server 8000
```

Then visit `http://localhost:8000`.

## Project Structure

```text
MagicUno/
|-- index.html              Main application markup
|-- script.js               Game state, controls, timer, and screen logic
|-- style.css               Layout, themes, animations, and responsive styles
|-- font/
|   `-- Requiem_3.ttf       Custom display font
|-- images/
|   |-- orb-base_.jpg       Liquid texture used by both life orbs
|   `-- bg/                Battle and victory backgrounds
`-- sound/                 Game and interface audio
```

## Technologies

- HTML5
- CSS3
- JavaScript
- SVG
- HTML `<dialog>` elements

## Browser Support

Use an up-to-date browser with support for HTML dialogs and JavaScript. Audio playback requires the browser to allow media playback.
