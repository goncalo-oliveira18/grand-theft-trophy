# Grand Theft Trophy

A two-player, top-down 2D game written in C for **Minix 3**, talking directly to the hardware: timer, keyboard, mouse, video card, real-time clock and serial port, each driven by its own interrupt-based driver, with no game engine or graphics library.

A thief has to find a trophy hidden somewhere on the map and carry it to a safe room. A cop, who doesn't know where the trophy is, has to catch the thief first. Each player only sees a small area around them, and two computers play against each other over a **serial cable**.

Developed for the *Computer Laboratory* (LCOM) course at FEUP (grade: 20/20), with every optional feature of the assignment implemented.

<p align="center">
  <img src="assets/main-menu.png" alt="Main menu" width="420">
  <img src="assets/thief-view.png" alt="Thief's point of view, with the minimap and backpack" width="420">
</p>

---

## Demo

[![Grand Theft Trophy demo video](https://img.youtube.com/vi/BYVtqDybPFU/hqdefault.jpg)](https://youtu.be/BYVtqDybPFU)


## Gameplay

- **Thief:** explore the map and find the trophy. Rooms start dark: **double-click** inside a room to turn its lights on. To pick up the trophy, stand on it and **draw a "V" with the mouse**. Then reach the safe room, which appears on the minimap.
- **Cop:** catch the thief before they escape. After 20 seconds the cop gets a power-up: every 15 seconds, the thief's position is shown on the minimap for 5 seconds.
- **Singleplayer:** play as the thief against a computer-controlled cop.
- **Multiplayer:** two computers connected through the serial port, one player on each.

Movement uses `W` `A` `S` `D`, and the mouse controls the menus and the thief's actions. Every room can hide the trophy, and the trophy and the safe room are chosen at random in each game.

<p align="center">
  <img src="assets/dark-room.png" alt="A dark room hiding the trophy" width="280">
  <img src="assets/lit-room.png" alt="The same room with the lights on, revealing the trophy" width="280">
  <img src="assets/v-gesture.png" alt="Drawing a V with the mouse to pick up the trophy" width="280">
</p>

The trophy also changes with the month, read from the RTC: a carnival mask in February, an Easter egg in April, a pumpkin in October, a gift in December, and more.

<p align="center">
  <img src="assets/themed-trophies.png" alt="Trophies themed by month" width="420">
</p>

## Hardware and drivers

| Device | Used for | Interrupts |
|---|---|---|
| **Timer** | 60 FPS frame rate, animations, double-click detection | ✓ |
| **Keyboard** | Player movement and menu navigation | ✓ |
| **Mouse** | Menus, double-click to turn on lights, "V" gesture to pick up the trophy | ✓ |
| **Video card** | Graphics in five resolutions, triple buffering with page flipping, custom palette | |
| **Real-time clock** | Date and time on the menus, in-game timer, the cop's power-up alarms, trophies themed by month | ✓ |
| **Serial port (UART)** | Two-player game across two computers | ✓ |

## Technical highlights

- **Event-driven architecture:** interrupts from the keyboard, mouse, RTC and serial port are turned into events in a central queue and processed by the game logic. High-frequency interrupts (timer and RTC updates) are handled directly so they don't flood the queue.
- **Serial communication protocol:** a handshake state machine with timeouts (`GUARD` / `HEIST` passcodes) synchronises both computers before the game starts. During the game, a compact 8-bit protocol with parity bits sends key presses, room lights and game results. UART FIFOs plus send and receive queues make sure no byte is lost.
- **Graphics through VBE:** resolution can be changed at run time; triple buffering with page flipping avoids tearing; the menus run in an 8-bit indexed mode with a custom 256-colour palette, built with a toolchain of Python scripts that remapped every sprite to it.
- **Rendering techniques:** nearest-neighbour zoom for the map with a camera that follows the player, sprites rotated while drawing instead of being stored rotated, animated characters, a font drawn from sprites, and dark rooms rendered with a precomputed per-pixel mask.
- **Collisions:** pixel-perfect between characters and walls, bounding boxes between characters and with the trophy.
- **Mouse gesture recognition:** a state machine that detects the "V" drawn while holding the left button.
- **Computer-controlled cop:** a greedy chasing algorithm for singleplayer.
- **State machines** for the game flow, gesture recognition, serial synchronisation and message parsing.

## How it works

This section is a deeper look at the main parts of the game, with pointers to the code. The full project report is in [`docs/report.pdf`](docs/report.pdf).

### Main loop and events

The game runs a single `driver_receive()` loop. Every interrupt goes to `process_interrupts()` [`interrupt_handler.c`], which either handles it directly or turns it into an event:

```mermaid
%%{init: {'theme': 'neutral'}}%%
flowchart LR
    hw["Hardware interrupts"] --> ih["process_interrupts()"]
    ih -- "keyboard, mouse,<br/>RTC alarms, serial port" --> q["Event queue"]
    q --> gl["process_event_queue()<br/>game logic"]
    ih -- "timer, RTC updates<br/>(handled directly)" --> gl
    gl --> draw["Draw frame<br/>(60 FPS)"]
```

Timer and RTC update interrupts are not queued: they arrive so often that queuing them would flood the queue. Every two timer interrupts, `process_timer_interrupt()` [`game_logic.c`] draws a new frame based on the current `GameState`.

### Serial port: handshake and protocol

Before a multiplayer game, both computers run a handshake state machine (`SyncState`, in `sync/`). The cop sends the letters of **GUARD** and the thief answers with the letters of **HEIST**, alternating one letter at a time. Every state has a timeout, and the handshake restarts if one is exceeded.

```mermaid
%%{init: {'theme': 'neutral'}}%%
sequenceDiagram
    participant C as Cop
    participant T as Thief
    C->>T: G
    T->>C: H
    C->>T: U
    T->>C: E
    C->>T: A
    T->>C: I
    C->>T: R
    T->>C: S
    C->>T: D
    T->>C: T
    Note over C,T: synchronised, the game starts
```

During the game, both computers exchange 8-bit messages with an odd-parity bit and stop bits:

| Message | Format | Meaning |
|---|---|---|
| Header | `11` + 3-bit type | The type of the next message: `000` keyboard, `011` light, `101` thief won, `110` cop won |
| Keyboard | `10` + 3-bit key | `001` W, `010` A, `100` S, `111` D |
| Light | `10` + 4-bit room | Which room had its lights turned on (0–10) |

The UART runs at 115200 baud with its FIFOs enabled. On top of them, a send queue and a receive queue (`queue.h`) make sure no byte is lost when the transmitter is busy: `sp_dump_send_queue()` empties the send queue on each *Transmitter Holding Register Empty* interrupt, and `sp_ih()` fills the receive queue on each *Received Data Available* interrupt [`serial_port.c`].

### Graphics

- **Triple buffering with page flipping** [`graphics.c`]: one buffer is shown while another is drawn, and swapping only changes which buffer the video card reads (VBE function `07h`), instead of copying the frame.
- **Indexed colour mode:** the menus run in mode `0x105` (1024x768, 8 bits per pixel) with a custom 247-colour palette, loaded with VBE functions `08h` and `09h`. Building it took a small toolchain: ImageMagick to generate a common palette, a Python script to convert it into a GIMP palette, every image remapped to it, and a second Python script to rewrite every XPM so its symbols point to palette indices.
- **Zoom:** the map is scaled with nearest-neighbour scaling in `draw_wall()` [`walls.c`]. The floor is drawn wherever the walls sprite is transparent, so it keeps its original scale. `get_player_relative_position()` [`sprite.c`] converts absolute map positions into screen positions, which makes the camera follow the player.
- **Rotation while drawing:** instead of storing rotated copies of every animation frame, `draw_sprite_with_rotation_position()` [`sprite.c`] maps each pixel to its rotated position as it draws. For 90°, pixel `(i, j)` goes to `(j, height - i - 1)`.
- **Dark rooms:** `precompute_darken_map()` [`walls.c`] builds a per-pixel mask of which areas are dark, and the drawing functions darken those pixels by scaling their RGB values by 0.2.
- **Animation:** each character keeps an array of frames and timers that decide when to move to the next one [`character.c`].

### Input

- **"V" gesture** [`mouse_gesture`]: a state machine (`GestureState`) follows the mouse movement while the left button is held, going down and then up, with a small tolerance.
- **Double-click:** two clicks count as a double-click if they happen less than 0.5 s apart, measured with the timer.

### Collisions

- **Character and walls:** pixel-perfect, comparing the character's area with the walls sprite [`check_map_collision()`, `collisions.c`].
- **Thief and cop, thief and trophy:** bounding boxes [`check_players_collision()`].
- **Cursor and buttons:** point-in-rectangle [`check_collision()`, `button.c`].

### The bot

In singleplayer, the cop follows a greedy strategy [`bot.c`]: it compares its coordinates with the thief's and moves in the direction that closes the gap, unless a wall blocks it. It doesn't plan full paths, so it can get stuck inside a room, which a smart thief can use to escape.

## Lessons learned

- **Rotating sprites in advance was too slow.** Rotating every frame of every sprite whenever a character turned hurt performance; rotating while drawing solved it.
- **Checking dark rooms pixel by pixel and room by room was too slow.** Precomputing a mask once made it cheap.
- **Not every interrupt should be an event.** Queuing the high-frequency ones would flood the queue.
- **Serial communication needs buffering.** Without FIFOs and queues, bytes get lost when both computers send at the same time.
- **Indexed mode was the hardest part.** The VBE documentation is not clear about palettes, and every asset had to be converted. The debugging functions `graph_get_palette()` and `graph_get_current_buf()` were essential.

## Code structure

```
src/
├── devices/      # Drivers: graphics, keyboard and mouse (KBC), RTC, serial port, timer
├── interrupts/   # Subscribes to every interrupt and turns them into events
├── events/       # Event queue
├── sync/         # Serial handshake and game message protocol
├── game_core/    # Game loop, game logic and gameplay rules
├── objects/      # Sprites, characters, walls, collisions and the bot
└── menu/         # Menus and buttons
```

## Running

The game runs inside the Minix 3 virtual machine used in the course:

```bash
cd src
make
lcom_run proj
```

For multiplayer, connect two virtual machines through their serial ports, start the game on both, and pick a different character on each.

## Team

- Miguel Fernandes
- Pedro Gonçalo Oliveira
- Rui Xavier Silva
- Tomás Vinhas