# Bird Feeder Game

A browser-based game where birds come to feed at a bird feeder, but a sneaky squirrel keeps trying to steal the seeds. Click the squirrel to shoo it away!

## Project Structure

- `index.html` — Single-file game (HTML + CSS + JS, no build step)
- `firebase.json` — Firebase Hosting configuration
- `.firebaserc` — Firebase project config (`bird-feeder-game`)

## Tech Stack

- Vanilla HTML/CSS/JS (no frameworks, no dependencies)
- SVG-based graphics for birds and squirrel
- CSS animations for clouds, wing flaps, tail wag
- Firebase Hosting for deployment

## Design

Uses the "Meadow" design language — warm, earthy tones with DM Sans and Lora fonts. Light theme only.

## Deployment

```sh
firebase deploy --only hosting
```

Deploys to https://bird-feeder-game.web.app
