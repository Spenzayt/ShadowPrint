# ShadowSprint

**ShadowSprint** is a 2D runner developed with SFML. Play as a ninja on the run through a city, dodge shurikens, collect power-ups, and survive as long as possible by blocking, jumping, and sprinting at full speed.

- Created in 1 week (October 2025) by [Romain](https://github.com/Spenzayt) and [Teva](https://github.com/ElMino94).

---

<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/2684b043-0cc2-4da0-ba56-3549d69338de" />

## Gameplay

- **Automatic movement**: the player constantly moves forward, and the map speed gradually increases with the score.
- **Jump**: press `Space` to jump.
- **Block**: press `Left Shift` to block incoming projectiles. Blocking lasts for the duration of the animation and triggers a 5-second cooldown before it can be used again.
- **Power-ups**:
  - **Invincibility**: ignores damage for 5 seconds.
  - **Slow Mode**: slows down enemy projectiles.
  - **Score x2**: temporarily doubles the points earned.

---

## Controls

| Action           | Key          |
|------------------|--------------|
| Jump             | `Space`      |
| Block            | `Left Shift` |
| Pause            | `Escape`     |
| Menu navigation  | `Mouse`      |

## Technologies

- **Language**: C++17
- **Graphics library**: SFML 3.0.2
- **Object-oriented architecture** with animations, entities, menus, and modular power-ups
