
# 👾 Space Invaders (C++ Console Edition)

A modern take on the classic **Space Invaders** built entirely in **C++**, running directly in the console with colorful ASCII art, smooth menus, and an engaging gameplay experience.  

This project comes with **a leaderboard, persistent scoring system, easy-to-use controls, barriers, UFOs, and alien waves** — everything you’d expect from a true Space Invaders remake.

---

## 🎮 Features

- 🏠 **Main Menu:** Start a new game, view the leaderboard, read the how-to-play guide, or exit.
- 👤 **Player Profiles:** Enter your name before starting, and your score is tracked across sessions.
- 🔫 **Classic Gameplay:** Destroy waves of aliens before they reach your planet.
- 🎯 **Scoring System:**  
  - Top Row Alien → **30 Points**  
  - Middle Row Alien → **20 Points**  
  - Bottom Row Alien → **10 Points**  
  - Mystery Ship (UFO) → **50–200 Points**
- 🏆 **Leaderboard:** Keeps top scores across players, sorted by score.
- 🛡️ **Barriers:** Use destructible shields for protection against enemy fire.
- 🚀 **Spaceship (UFO):** Appears randomly for bonus points.
- ⏸️ **Pause Menu:** Pause anytime and choose to resume, restart, or return to the main menu.
- 🎨 **Colorful ASCII UI:** Smooth retro vibes with modern console graphics.
- 💾 **Persistent Save:** Player scores are saved in `leaderboard.txt`.

---

## 📷 Screenshots

### 🎮 Main Game
![Game](./image/Game.png)

---

### 🏠 Main Menu
![Menu](./image/Menu.png)

---

### 🕹️ How to Play
![How to Play](./image/howtoplay.png)

---
### 🥇 Leaderboard (Sorted by Score)
![Leaderboard](./image/leaderboard.png)

---
### ⏸️ Pause Menu
![Game](./image/pauseMenu.png)

---
### 🏆 Win
![Game](./image/win.png)

---

## ⚙️ Setup & Run

### ✅ Requirements
- A C++ compiler (e.g., g++, MSVC)
- Windows OS (project uses `conio.h` and `windows.h`)
- Console with UTF-8 and ANSI color support

### 📦 Build & Run

```bash
g++ -o spaceinvaders spaceInvaders.cpp -std=c++11
spaceinvaders.exe
```

---

## 🕹️ Controls

- `A` / `D` or **Left/Right Arrows** → Move ship  
- `Spacebar` → Fire laser  
- `ESC` → Pause game  

---

## 📁 Project Files

- `spaceInvaders.cpp` → Main source code  
- `leaderboard.txt` → Stores player leaderboard data  

---

## 👤 Creator

> **Name:** _[Meraj Derafshi]_  
> **Contact/Portfolio:** _[https://github.com/MerajDerafshi]_  

---

## 📜 License

This project is open-source. Feel free to use, modify, or expand it for learning or fun. Attribution is appreciated.
