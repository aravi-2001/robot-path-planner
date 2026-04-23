# Robot Path Planner — C++ / OpenGL

An interactive **motion planning visualizer** built in C++ with OpenGL. Place obstacles on a canvas, set a start and goal, and watch six different planning algorithms solve the same problem in real time.

**Algorithms implemented:** Dijkstra · A\* · Weighted A\* · RRT · RRT\* · RRT-Connect

---

## Demos

### Grid-Based Planners (Cell Decomposition)

| Dijkstra | A\* | Weighted A\* |
|----------|-----|-------------|
| ![Dijkstra](gifs/djikstra.gif) | ![A*](gifs/a_star.gif) | ![Weighted A*](gifs/wastar.gif) |

### Sampling-Based Planners (C-Space Trees)

| RRT | RRT\* | RRT-Connect |
|-----|-------|-------------|
| ![RRT](gifs/rrt.gif) | ![RRT*](gifs/rrt_star.gif) | ![RRT-Connect](gifs/rrt_connect.gif) |

---

## Algorithms

### Grid-Based (20×20 Cell Decomposition)

All three share a unified cost function `f = g + h × weight`:

| Algorithm | Weight | Completeness | Optimality |
|-----------|--------|--------------|------------|
| **Dijkstra** | 0 (pure cost) | ✓ | ✓ Optimal |
| **A\*** | 1 (balanced) | ✓ | ✓ Optimal |
| **Weighted A\*** | > 1 (heuristic-biased) | ✓ | ✗ Sub-optimal but faster |

- `g`: cost from start to current node
- `h`: heuristic estimate (Euclidean/Manhattan) to goal
- Higher weight → faster search, less optimal path

### Sampling-Based (Continuous 2D C-Space)

| Algorithm | Strategy | Path Quality |
|-----------|----------|-------------|
| **RRT** | Randomly samples C-space, extends toward sample | Feasible but jagged |
| **RRT\*** | RRT + rewires tree to minimize path cost | Asymptotically optimal |
| **RRT-Connect** | Bidirectional — grows two trees (start + goal) simultaneously | Fast, good coverage |

Obstacles are represented as axis-aligned rectangles. A straight-line local planner checks each proposed edge for collisions before adding it to the tree.

---

## Features

- **Interactive obstacle placement** — click to draw rectangular obstacles
- **Configurable start/goal** — set anywhere on the canvas
- **Real-time visualization** — watch the algorithm explore step by step
- **Play/pause and speed control**
- **Background music** via `yssimplesound`
- **PNG background texture** rendering

---

## Project Structure

```
Robot Path Planner(C++-OpenGL)/
├── src/
│   ├── Main.cpp              # Entry point — algorithm selection menu
│   ├── GridVisual.cpp        # Grid planner visualization loop
│   ├── astar.cpp             # Dijkstra / A* / Weighted A* implementation
│   ├── map.cpp               # Grid map representation
│   ├── rrtmain.cpp           # RRT visualization main loop
│   ├── rrt.cpp               # RRT implementation
│   ├── rrtstar.cpp           # RRT* with path rewiring
│   ├── rrtconnect.cpp        # RRT-Connect (bidirectional)
│   └── visualize_rrt.cpp     # RRT rendering utilities
├── include/
│   ├── Main.hpp
│   ├── astar.hpp
│   ├── GridVisual.hpp
│   ├── Map.hpp
│   ├── rrt.h / rrtstar.h / rrtconnect.h
│   └── visualize_rrt.h
├── openGL/
│   ├── include/              # FSSimpleWindow library headers
│   │   ├── fssimplewindow.h  # OpenGL window & input wrapper
│   │   ├── yspng.h / yspngenc.h
│   │   ├── yssimplesound.h
│   │   └── ysglfontdata.h
│   └── src/                  # FSSimpleWindow library source
├── media/
│   ├── background.png        # Background texture
│   └── bensound-creativeminds.wav
├── gifs/                     # Demo animations for all 6 algorithms
├── User Guide.pdf
└── Presentation package.pdf
```

---

## Build

### Windows (Visual Studio)

1. Open Visual Studio and create a new C++ project
2. Add all files from `src/` and `openGL/src/` to the project
3. Add `include/` and `openGL/include/` to the include paths
4. Link against `opengl32.lib` and `winmm.lib`
5. Build and run

### Linux / macOS

Requires OpenGL, GLUT, and ALSA (Linux) or CoreAudio (macOS):

```bash
# Linux
sudo apt-get install freeglut3-dev libasound2-dev

# Compile (adjust paths as needed)
g++ -std=c++11 -o path_planner \
    src/*.cpp openGL/src/*.cpp \
    -I include/ -I openGL/include/ \
    -lGL -lGLU -lglut -lasound

./path_planner
```

```bash
# macOS
g++ -std=c++11 -o path_planner \
    src/*.cpp openGL/src/*.cpp \
    -I include/ -I openGL/include/ \
    -framework OpenGL -framework GLUT -framework CoreAudio

./path_planner
```

---

## Usage

1. Launch the program — a menu prompts you to choose:
   - **Mode 0:** Grid-based planner (Dijkstra / A* / Weighted A*)
   - **Mode 1:** Tree-based planner (RRT / RRT* / RRT-Connect)
2. For grid mode, enter a weight value (0 = Dijkstra, 1 = A*, >1 = Weighted A*)
3. Click to place rectangular obstacles on the canvas
4. Set the **start** (red) and **goal** (green) positions
5. Press play to start — pause/resume and adjust speed as desired

---

## Tech Stack

| Component | Technology |
|-----------|-----------|
| Language | C++11 |
| Graphics | OpenGL via FSSimpleWindow (Soji Yamakawa, CMU) |
| PNG I/O | yspng / yspngenc |
| Audio | yssimplesound |
| Font | ysglfontdata |
| Build | Visual Studio (MSVC) / g++ |
