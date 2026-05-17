# ASCII Visualizer

Browser-based audio visualizer. Mic input → reactive ASCII art in real time.

**[Open it](https://dj-rani-rizz.github.io/ascii-visualizer/)**

---

## How to use

1. Open the link above in Chrome
2. Click **MIC** and allow microphone access
3. Play music — the visualizer reacts to your audio

Mic access requires HTTPS, which GitHub Pages provides automatically.

---

## Scenes

Three scenes cycle automatically at phrase boundaries if BPM is set. Force a switch anytime with `N`.

| Scene | Reacts to |
|-------|-----------|
| Radial burst | Sub/kick in the center, highs at the edges; ring gates create dark gaps |
| Northern lights | Ribbons widen with hi-hats; kick adds brief flash |
| Plasma | Sine wave interference; bass drives emergence from void |

---

## Keyboard shortcuts

| Key | Action |
|-----|--------|
| `T` | Tap tempo — sets BPM for phrase-based scene transitions |
| `N` | Force next scene immediately |

---

## Stack

Single-file HTML, vanilla JS, Web Audio API. No dependencies, no build step.
