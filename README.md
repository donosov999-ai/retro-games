# Retro Games

21 classic browser games in pure HTML5 — playable in any browser **and** as a **Telegram Mini App**. No backend, no build step, instant load.

*Author: Denis Onosov (ODV999)*

## Games

| Category | Titles |
|----------|--------|
| 🚀 Shooters | R-Type, Space Shooter |
| 🕹 Arcades | Pac-Man, Tetris, Snake, Breakout, Frogger, Boulder Dash |
| 👾 Retro | Galaga, Space Invaders, Asteroids, Bomberman, Lemmings, Barbarian, Mech RTS, Missile Command |
| 🧩 Logic | 2048, Minesweeper, Sokoban, Nonogram, Lights Out |

## Play

- **Browser:** open `index.html` (or the GitHub Pages URL).
- **Telegram Mini App:** each page loads the Telegram WebApp SDK — the hub auto-expands, game pages show a native **Back** button that returns to the hub.

## Structure

```
index.html         # hub / game menu (dark theme)
shooters/  arcades/  retro/  logic/
```

## Tech

Vanilla HTML5 + Canvas, self-contained per file. Keyboard controls work with both Latin and Cyrillic layouts (`event.code`). Ready for Telegram Mini App distribution; leaderboards & daily-streak (Supabase) are the next layer.
