#  Mathoids - A DSA-Powered Math Arcade Game

Mathoids is a 2D educational arcade game built with Python and Pygame. Inspired by classic space shooters, players must solve dynamically generated mathematical equations to destroy falling asteroids before they breach the danger zone. 

This project was developed with a strong focus on **Data Structures and Algorithms (DSA)**, featuring a custom math parser built from scratch.

## Features
* **Custom Math Engine:** Uses the **Shunting-Yard Algorithm** to convert infix expressions to postfix, and a **Stack-based evaluator** to solve equations dynamically.
* **Procedural Generation:** Asteroids are generated using trigonometric functions (sine/cosine) and seeded randomization for unique, jagged shapes and craters.
* **Particle Physics:** Features a custom particle system using Euler integration for realistic gravity and explosion effects.
* **Dynamic Difficulty:** Math expressions and falling speeds scale up as the player levels up.
* **Juicy Visuals:** Endless scrolling starfield, alpha-blended transparent nebulae, and screen-shake effects.

## Project Structure
* `main.py` - The game engine and main loop.
* `parser.py` - The core DSA module (Lexical analyzer & Stack-based math evaluator).
* `mathoid.py` - Procedural generation and logic for the falling asteroids.
* `particles.py` - Visual effects and floating text system.
* `hud.py` - Heads-Up Display for scoring and level tracking.
* `sounds.py` - Audio management and caching.

## Installation and code output 
* install  pygame through pip install pygame 
* run code by python main.py 
