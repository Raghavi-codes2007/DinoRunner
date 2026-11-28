# Dino Runner 🦖

A lightweight dinosaur runner game written in standard C. It runs in a terminal and requires no external game library.

## Features
- Jump over incoming cactus obstacles
- Score increases as you survive
- Obstacle movement occasionally speeds up
- Random variation in the next obstacle position
- Quit at any time

## Controls
- `J` then Enter — jump
- Enter — keep running
- `Q` then Enter — quit

## Compile and run

### Windows (GCC / MinGW)
```bash
gcc dino_runner.c -o dino_runner.exe
dino_runner.exe
```

### Linux / macOS
```bash
gcc dino_runner.c -o dino_runner
./dino_runner
```

> This first version is turn-based: enter one command for each game step.
