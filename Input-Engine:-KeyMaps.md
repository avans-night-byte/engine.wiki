# Input Engine: KeyMaps

Binnen de Input Engine maken we onderscheid tussen 3 verschillende devices:

| Index | Device   | 
|-------|----------|
| 0     | Keyboard |
| 1     | Mouse    |
| 2     | Joystick |

## 0: Keyboard KeyMap

| SDL KeyCode   | Returned KeyCode | Intended Action |
|---------------|------------------|-----------------|
| `SDLK_UP`     | `UP`             | Move Up         |
| `SDLK_DOWN`   | `DOWN`           | Move Down       |
| `SDLK_LEFT`   | `LEFT`           | Move Left       |
| `SDLK_RIGHT`  | `RIGHT`          | Move Right      |
| `SDLK_w`      | `UP`             | Move Up         |
| `SDLK_s`      | `DOWN`           | Move Down       |
| `SDLK_a`      | `LEFT`           | Move Left       |
| `SDLK_d`      | `RIGHT`          | Move Right      |
| `SDLK_SPACE`  | `SPACE`          | Jump            |
| `SDLK_e`      | `E`              | Inventory       |
| `SDLK_q`      | `Q`              | Quit            |

## 1: Mouse KeyMap

| SDL KeyCode        | Returned KeyCode     | Intended Action |
|--------------------|----------------------|-----------------|
| `SDL_BUTTON_LEFT`  | `MOUSE_BUTTON_LEFT`  | Click Left      |
| `SDL_BUTTON_RIGHT` | `MOUSE_BUTTON_RIGHT` | Click Right     |

## 2: Joystick KeyMap

...