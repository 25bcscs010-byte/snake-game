# Snake Game in C++

A classic Snake game in C++, built first for the terminal and then with graphics using raylib.

## Features
- Snake grows each time it eats
- Score tracking
- Game over on hitting a wall or itself (graphical version)
- Pause and restart (graphical version)

## Controls (graphical version)
| Key | Action |
|---|---|
| W A S D | Move |
| Space | Pause |
| R | Restart after game over |
| Esc | Quit |

The terminal version uses W A S D followed by Enter, and `q` to quit.

## How to run (Windows, MSYS2 UCRT64)

Terminal version:

    g++ snake-terminal.cpp -o snake
    ./snake

Graphical version:

    pacman -S mingw-w64-ucrt-x86_64-raylib
    g++ snake-graphics.cpp -o Snake -lraylib -lopengl32 -lgdi32 -lwinmm
    ./Snake

## What I learned
Nested loops, game loops, collision detection and using arrays to move the snake's tail.
