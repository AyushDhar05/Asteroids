# Asteroids

A minimal, Pygame-based Asteroids game that spawns asteroids which split when shot.

Features
- Player ship controlled by keyboard (thrust/rotate/shoot)
- Asteroids that split into smaller pieces when hit
- Shot/projectile mechanics
- Collision detection (player hit = game over)
- Event and state logging (game_events.jsonl / logger.py)
- Simple, modular code layout (main.py, player.py, asteroid.py, shot.py, asteroidfield.py)

Run
1. Install dependencies: pip install pygame
2. Start the game: python main.py

Important files
- main.py — game loop, groups, collision checks
- player.py — player ship behavior
- asteroid.py — asteroid behavior and split logic
- shot.py — projectile logic
- asteroidfield.py — asteroid spawning/management
- logger.py & game_events.jsonl — logging of events and state