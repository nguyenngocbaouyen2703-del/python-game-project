# Dino Bubble Shooter (Python · Pygame)

A classic **"Bắn Trứng Khủng Long" (Dino Bubble Shooter)** arcade game built with **Python** and **Pygame**, featuring hexagonal grid physics, DFS flood-fill matching, floating-cluster gravity drops, real-time audio controls, and custom VFX.

> **Status:** Architecture and gameplay features documented from source PDF. Original runnable `.py` file and `dino_game/assets/` (sprites & `.mp3` audio) will be uploaded once recovered/prepared.

## Gameplay Preview

<!-- TODO: Replace with a gameplay GIF in media/gameplay.gif -->
- *Coming soon: gameplay GIF (`media/gameplay.gif`)*

## Key Technical Features

- **Hexagonal Staggered Grid:** Dynamic row generation (`create_grid()`, `add_row()`), odd/even row alignment, and neighbor lookup (`neighbors()`).
- **Graph Algorithms (Stack-based DFS):**
  - `flood_fill()` detects connected groups of `>= 3` matching-color bubbles to pop.
  - `find_cluster()` identifies detached ("orphan") bubble clusters not anchored to the top ceiling so they drop for bonus points.
- **Aiming & Reflection Physics:** `math.atan2()` cursor aiming with a dotted trajectory preview (`draw_aim_line()`) that reflects off the left/right arena walls (`angle = pi - angle`).
- **Dynamic Difficulty & Time Pressure:** Animated color-shifting timer bar (`time_left` shrinks faster per level), ticking audio that accelerates under low time, `-3s` penalty on miss, `+0.5s` reward per popped bubble, and automatic row drop on timeout.
- **Visual Effects & Game Feel:** Rotating dino shooter with recoil animation, particle fire cone (`spawn_fire_cone()`), expanding `Shockwave` ring class (`>= 5` bubble combo), explosions, screen shake, red flashing warning overlay, and fade transitions.
- **Audio & Persistent Storage:** Context-aware `pygame.mixer` music (Start / Gameplay / Pause / Game Over), mute toggle, real-time draggable volume slider saved to **`settings.json`**, and persistent **`highscore.txt`**.
- **UI Flow:** Start screen, How-to-Play tutorial overlay (icon guide), Pause menu (`CONTINUE` / `RESTART` / `QUIT`), and Game Over panel.

## Controls

| Input | Action |
| --- | --- |
| **Mouse Move** | Aim trajectory |
| **Left Click** | Shoot bubble |
| **Space** | Swap current & next bubble color |
| **P** | Pause / Resume |
| **R** *(Pause / Game Over)* | Restart game |
| **ESC** *(Pause / Game Over)* | Quit |
| **Sound Icon / Slider** | Mute toggle & live volume adjustment |

## Repository Structure

```text
python-game-project/
├── src/                  # Game script (pending clean .py upload)
├── assets/               # Required images (.jpg/.png) and audio (.mp3)
├── media/                # Screenshots & gameplay GIFs
├── requirements.txt      # pygame
└── README.md
```

### Expected Assets (`dino_game/assets/`)
- **Images:** `start_bg.jpg`, `game_bg.jpg`, `wall_bg.jpg`, `dino.jpg`, `sound_on.png`, `sound_off.png`, `mouse_click.png`, `key_space.png`, `key_p.png`
- **Audio:** `start_music.mp3`, `game_music.mp3`, `pause_music.mp3`, `game_over.mp3`, `fail.mp3`, `score.mp3`, `miss.mp3`, `warning.mp3`, `time_tick.mp3`

## How to Run *(once `src/` & `assets/` are uploaded)*

```bash
pip install -r requirements.txt
python src/main.py
```

## Notes

- Built with **Python** + **Pygame** (with AI-assisted brainstorming/reference using ChatGPT & Gemini, credited in project notes).
- **Planned cleanup:** Refactor into modules, fix inline comment & constant override (`WALL_WIDTH`), and upload runnable `.py` + assets.

## Author

**Nguyen Ngoc Bao Uyen** — Robotics & AI Student, CTD – UEH