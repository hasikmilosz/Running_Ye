# Running Ye 🦖 ➡️ 🏃‍♂️

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![Made with Python](https://img.shields.io/badge/Made%20with-Python-1f425f.svg)](https://www.python.org/)
[![Pygame](https://img.shields.io/badge/Pygame-2.5.2-57a0d3.svg)](https://www.pygame.org/)
[![Status: First Year / Portfolio](https://img.shields.io/badge/Status-First%20Year%20%2F%20Portfolio-blue)](https://github.com/hasikmilosz)

A simple and addictive arcade game written in Pygame, created as my first-year programming project. A clone of the iconic "Google Dinosaur Game", but with a human character! Control the running Ye, avoid obstacles, and see how far you can run!

---

## 📖 Table of Contents
* [About The Game](#about-the-game)
* [Features](#features)
* [Controls](#controls)
* [Prerequisites](#prerequisites)
* [Installation & How to Play](#installation--how-to-play)
* [Project Documentation](#project-documentation)
* [License & Notes](#license--notes)
* [Contact](#contact)

---

## 🎮 About The Game
"Running Ye" is my first serious game, written in **Pygame** at the end of my first year of learning programming. The project was inspired by the iconic "Google Dinosaur" (T-Rex) game that appears in the Chrome browser when there is no internet connection.

I decided to recreate its simple yet incredibly addictive mechanics, replacing the dinosaur with a running character. It was a perfect project for learning the fundamentals of:
*   **Object-Oriented Programming** (player, obstacles, game)
*   **Collision Detection** (simple `pygame.Rect`)
*   **Game Loop and State Management**
*   **Keyboard Event Handling**
*   **Loading and displaying graphics and sounds**

The graphics and music were sourced from open resources on the Internet and adapted for the project's needs.

## ✨ Features
*   **Faithful original mechanics**: Run, jump (`UP ARROW`), and duck (`DOWN ARROW`) to avoid obstacles.
*   **Full movement freedom**: Added ability to move left and right (`LEFT/RIGHT ARROW`) for greater control.
*   **Progressive difficulty**: Game speed and obstacle density gradually increase.
*   **Scoring system**: Points are counted for the distance covered. Your goal is to beat the high score!
*   **Simple audiovisuals**: Pixel-art style, basic animations, and motivating background music.
*   **Game cycle**: Ability to instantly restart after a game over.

## 🎯 Controls
| Key | Action |
| :--- | :--- |
| **UP ARROW** (`↑`) | Jump |
| **DOWN ARROW** (`↓`) | Fall Quicker |
| **LEFT ARROW** (`←`) | Move left (added feature) |
| **RIGHT ARROW** (`→`) | Move right (added feature) |

## ⚙️ Prerequisites
To run the game, you need:
*   **Python 3.7** or newer
*   **Pygame** library (will be installed in step 3)

## 🚀 Installation & How to Play
1.  **Clone the repository:**
    ```bash
    git clone https://github.com/hasikmilosz/Running_Ye.git
    cd Running_Ye
    ```
2.  **(Recommended) Create and activate a Python virtual environment** (isolates project dependencies):
    ```bash
    # On Windows
    python -m venv venv
    venv\Scripts\activate
    # On macOS/Linux
    python3 -m venv venv
    source venv/bin/activate
    ```
3.  **Install the required library:**
    ```bash
    pip install pygame
    ```
4.  **Run the game!**
    ```bash
    python main.py
    # or, if the above doesn't work:
    python3 main.py
    ```

## 📄 Project Documentation
A detailed report documenting the game's design, development process, technical implementation, and challenges faced during this first-year project is available for review:
*   **[`report.pdf`](report.pdf)** - Full project report (in Polish).

## 📜 License & Notes
This project is licensed under the **MIT License**. The full license text is in the [LICENSE](LICENSE) file.

### Important Notes on Assets:
The graphics and sounds used in this educational/portfolio project were **sourced from open resources on the Internet**. I am not their original author. If you intend to use this code commercially, **you must replace all assets (images, sounds) with your own or those with an appropriate license**.

### 💼 Portfolio Note
This repository is part of my programming portfolio. The code was written at an early learning stage and demonstrates a basic understanding of game logic in Pygame. You are welcome to:
*   **Browse and learn** from the implementation.
*   **Fork and modify** it for educational purposes.
*   **Use code snippets** in your own projects, in accordance with the MIT License terms.

## 📧 Contact
Miłosz Hasik – [hasikmilosz@gmail.com](mailto:hasikmilosz@gmail.com)

---
*Thank you for checking out my first-year project!* 😊
