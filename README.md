# MECHA KICK - Robo Soccer

MECHA KICK is a fast arcade-style robot soccer game that runs entirely in the browser. Drive a cyan mech against an orange CPU rival,
knock the ball into the opposing goal, and be the first to score five goals.

## Features

- Local two-direction action with keyboard movement
- Rechargeable boost system
- CPU-controlled rival
- First-to-five match scoring
- Goal effects, particles, and synthesized sound effects
- Responsive layout for desktop and smaller screens
- No build step or external dependencies

## Play

Open `index.html` in a modern browser, then select **START MATCH**.

For a better local-server experience, run:

```bash
python -m http.server 8000
```

Then visit `http://localhost:8000`.

## Controls

| Action | Key |
| --- | --- |
| Move | `W`, `A`, `S`, `D` or arrow keys |
| Boost | `Space` |
| Restart match | `R` |
| Start match | `Enter` |
| Toggle sound | Sound button |

## Rules

- The cyan mech is the player.
- The orange mech is controlled by the CPU.
- Move into the ball to push it toward a goal.
- Score in the rival goal at the top of the field.
- Concede a goal at the bottom of the field when the ball crosses the player's goal.
- The first team to reach five goals wins.
- Press `R` at any time to reset the match.

## Technologies

- HTML5
- CSS3
- JavaScript
- Canvas 2D API
- Web Audio API

## Project Structure

```text
.
├── index.html  # Game markup, styles, and JavaScript
└── README.md
```

## Browser Support

Use a current version of Chrome, Edge, Firefox, or Safari. The game uses the Canvas 2D API and may require audio permission before browser-generated sound effects
can play.
