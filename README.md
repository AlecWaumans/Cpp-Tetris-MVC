# Tetris Game

![Build](https://img.shields.io/badge/build-passing-brightgreen)
![Language](https://img.shields.io/badge/language-C++-blue)
![CMake](https://img.shields.io/badge/build%20system-CMake-orange)
![License](https://img.shields.io/badge/license-MIT-lightgrey)

---

## Overview

This project is a **Tetris clone implemented in modern C++**.  
It follows an **MVC (Model-View-Controller)** architecture to ensure modularity, maintainability, and scalability.  
The game logic, board management, and user interactions are carefully structured into separate modules, making the project extensible for future improvements.

---

## Architecture

The project is structured as follows:

```
Project_Tetris/
│── src/
│   ├── main.cpp
│   ├── Controller/
│   │   ├── Controller.h / Controller.cpp
│   ├── Model/
│   │   ├── Bag.h / Bag.cpp
│   │   ├── Board.h / Board.cpp
│   │   ├── Brick.h / Brick.cpp
│   │   ├── Position.h / Position.cpp
│   │   ├── Level.h / Level.cpp
│   │   ├── Timer.h / Timer.cpp
│   │   ├── Observer.h
│   └── View/ (future graphics handling)
│
│── tests/ (unit tests)
│── CMakeLists.txt
```

### Gameplay
In order to set up the game properly, the game starts by asking the user to enter :

- the size of the board (minimum 20x10; maximum 100x100)
- whether or not they want to partially fill the board
- the winning score (minumum 5000)
- the victory level (minimum 2; maximum 20)
- the number of cleared lines needed to win (minimum 10).

Then, the game will ask the user to press 'h' to view the help guide and see the possible commands, or to directly start the game and give a command. The possible commands are:

q : move the tetronimo left
d : move the tetronimo right
s : move the tetronimo down
e : rotate the tetronimo clockwise
p : pause
x : to instantly drop the tetronimo
h : view the help guide
r : continue game
u : level up
a : rotate the tetronimo anticlockwise
l : to quit the game

After entering every command, the user has to press 'enter' in order to execute it.
The individual parts of the tetronimo will be  initially displayed as an 'a'. Once the user places the tetronimo in its desired final position, he/she should give the command 's' to confirm it. At this point the tetramino will change to its proper letter. 
The game ends when the stack of tetrominoes reaches the top of the playing field (GAME OVER), or if one of the winning parameters has been reached (VICTORY).

### Bugs
So far, we did not find any bugs.

### Class Diagram (simplified)

```
+-----------------+       +----------------+
|   Controller    |<----->|    Observer    |
+-----------------+       +----------------+
         |
         v
+-----------------+       +----------------+
|     Board       |<----->|     Brick      |
+-----------------+       +----------------+
         ^                         ^
         |                         |
+-----------------+       +----------------+
|      Bag        |       |   Position     |
+-----------------+       +----------------+
         |
         v
+-----------------+
|     Level       |
+-----------------+
         |
         v
+-----------------+
|     Timer       |
+-----------------+
```

---

## Installation & Build

### Requirements
- **C++17 or later**
- **CMake (>= 3.10)**
- A C++ compiler (GCC, Clang, or MSVC)

### Build Instructions

```bash
# Clone the repository
git clone https://github.com/yourusername/Tetris.git
cd Tetris/Project_Tetris/Tetris

# Create build directory
mkdir build && cd build

# Run CMake and build
cmake ..
make
```

### Run the game
```bash
./Tetris
```

### Run tests
```bash
cd tests
make test
```

---

## Features

- Classic **Tetris gameplay** with falling bricks and line clearing
- **Collision detection** and **rotation mechanics**
- **Scoring system** with level progression and speed increase
- Modular **MVC architecture**
- Unit tests for critical components

---

## Author

Developed by **[Alec Waumans]** & **[Giuliano Taurone]**  
Students in **Industrial Computer Science**  

---

## License

This project is licensed under the **MIT License**.  
You are free to use, modify, and distribute it, provided that proper credit is given.  

For full license details, see the [LICENSE](LICENSE) file.

---

## Acknowledgments

- Inspired by the original **Tetris (1984)** created by Alexey Pajitnov  
- Thanks to open-source C++ communities for providing tools and libraries
