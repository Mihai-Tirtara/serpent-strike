# Serpent Strike

## Problem Statement

How might we create a snake game where prey fights back — progressing from bullet-hell evasion to stealth-tactical combat — as a vehicle for learning TypeScript, React, Canvas game dev, and incremental system design?

## Recommended Direction

A level-based snake game with grid movement where each level introduces one new combat mechanic. The snake eats armed food items that can shoot back. Headshots kill the player; body shots trim tail segments. Bullets move freely (smooth pixel movement) while the snake stays grid-locked.

Built with Canvas for the game rendering and React for the UI shell (menus, HUD, level select). TypeScript throughout. Each level is a self-contained milestone — the project is "done" after any level ships.

### Level Progression

1. **Classic Snake** — No combat. Learn the engine: game loop, canvas rendering, grid movement, input handling, growing/scoring.
2. **Bullet Hell** — Food emits bullet patterns (radial, directional). Introduces projectile system, free-movement physics, collision detection against grid-locked snake.
3. **Vision Cones** — Food has directional awareness. Approach from blind spots to eat safely. Introduces geometry (angles, line-of-sight), stealth state, basic AI.
4. **Armed Prey** — Food aims and shoots directly at you. Introduces targeting AI, predictive aiming, difficulty scaling.
5. **Gauntlet** — All mechanics combined. Mixed enemy types, tighter arenas, composed systems.

### Core Mechanic: Damage Model

- **Headshot** = instant death (game over)
- **Body shot** = lose that segment and everything behind it (tail trimming)
- Longer snake = higher score potential but larger hitbox
- This creates a natural risk/reward curve without any extra design

## Key Assumptions to Validate

- [ ] Grid snake + free-moving bullets feels good together — prototype in level 2 and test whether collision detection between the two systems is readable and fair
- [ ] Vision cones are understandable on a grid — may need to simplify to 4-directional line-of-sight or a radius instead of a true cone. Prototype in level 3
- [ ] Tail trimming is satisfying, not frustrating — needs strong visual/audio feedback (flash, particle burst, screen shake). Test with level 2
- [ ] Canvas + React shell architecture works cleanly — validate in level 1 that React state and Canvas game loop don't fight each other

## MVP Scope (Weekend 1)

Level 1 (classic snake) + Level 2 (bullet hell) playable in browser:

- Grid-based snake movement (arrow keys)
- Food spawns, snake grows on eating
- Level 2: food emits radial bullet patterns
- Headshot = death, body shot = trim
- Score display, game over screen, restart
- React shell: start screen, HUD with score/level

## Not Doing (and Why)

- **Multiplayer** — scope explosion, not needed for learning goals
- **Mobile/touch controls** — adds input complexity, desktop-only is fine for learning
- **Persistent progression/saves** — unnecessary for a few-weekends project
- **Sound/music** — nice-to-have after core mechanics work, not MVP
- **Level editor** — premature abstraction, hand-code the 5 levels
- **React DOM rendering for game objects** — Canvas handles game, React handles UI, no mixing
- **Smooth snake movement/animation** — grid-snapping is simpler and feels authentic to Snake
- **Power-ups/items** — tempting but each one is a new system. Add only after level 5 if energy remains

## Open Questions

- What grid size feels right? (Probably 20x20 to 30x30 — needs playtesting)
- Should eaten food respawn immediately or after a delay? (Delay creates breathing room between fights)
- Level completion condition: eat N food items? Survive N seconds? Reach a score? (Eat N items is simplest)
- How visible should vision cones be to the player? (Probably very visible — this is a game, not a guessing exercise)
