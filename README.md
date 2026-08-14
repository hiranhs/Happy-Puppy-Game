# 🐾 Happy Puppy - Creature Care 2D Platformer
**Game Developer Internship Submission Document**

---

## 1. Engine Choice & Technology Stack
* **Game Engine**: Unity 2D (6000.0 / Universal 2D Pipeline)
* **Programming Language**: C# (.NET / Mono)
* **Input System**: Unity Cross-Platform Input (New Input System `Keyboard.current` with Legacy Input fallback)
* **Rendering**: 2D Orthographic Camera with custom smooth damp tracking & 2D lighting pipeline

---

## 2. Core Gameplay & Design Decisions

### A. Core Gameplay Mechanics
* **Pet Care Stat System**: Real-time decay system for **Mood (Happiness)**, **Hunger**, and **Energy** scaled out of 20 (`15/20`).
* **Collectible Food Items**: Floating sine-wave animated chicken legs (`ItemPickup2D`) that boost Happiness, Hunger, and Energy upon pickup with audio feedback.
* **Platformer Movement**: Smooth 2D character controller with walking animations, sprite direction flipping, responsive low-jump physics (`10.5f` force), and ground collision detection.
* **Level Objective**: Navigate through the platformer level, manage stats by collecting chicken legs, and reach the safe **House Goal** (`LevelGoal2D`) to trigger Victory.

### B. UI & UX Architecture
* **Minimalist HUD**: Translucent top-left HUD displaying sleek progress bars and numerical ratios out of 20 (`Mood`, `Hunger`, `Energy`).
* **Interactive Main Menu**: Looping video background with centered, transparent, glowing hover text buttons (`START GAME`, `QUIT GAME`).
* **End Game Panels**: Side-by-side **RESTART / PLAY AGAIN** and **MAIN MENU** navigation buttons on both Victory and Game Over screens.
* **Non-Intrusive Feedback**: Notification banner system providing real-time text feedback for pickups and events.

### C. Audio Architecture
* **Persistent Background Music**: `BackgroundMusicManager` utilizing `DontDestroyOnLoad` and the Singleton pattern to ensure uninterrupted music looping across scene transitions.
* **Pickup & Win SFX**: Spatial `AudioSource.PlayClipAtPoint` triggers for crisp, non-blocking sound effect playback.

---

## 3. Setup & Execution Instructions

### A. How to Run in Unity Editor
1. Open **Unity Hub** and select the project folder (`My pet`).
2. Open `Assets/Scenes/MainMenu.unity`.
3. Ensure both scenes are added in **File ➔ Build Settings**:
   * `Index 0`: `Assets/Scenes/MainMenu.unity`
   * `Index 1`: `Assets/Scenes/Game.unity`
4. Press the **PLAY ▶️** button in Unity Editor.

### B. Controls & Hotkeys
* **Move Left / Right**: `A` / `D` or `Left Arrow` / `Right Arrow`
* **Jump**: `Spacebar`
* **Action Hotkeys**:
  * `[1]` Feed Treat
  * `[2]` Power Nap
  * `[3]` Play Game

---

## 4. Future Improvements & Enhancements
Given additional time, the following features would be added:
1. **Multiple Levels & Dynamic Obstacles**: Introduce multiple themed levels with moving platforms, hazards, and enemy pets.
2. **Custom Pet Customization & Skins**: Unlockable hats, collars, and fur color customization using collected items.
3. **Advanced Pet AI & Animations**: Idle behavioral animations (sitting, tail wagging, barking sound effects).
4. **Mobile & Controller Support**: Touch onscreen virtual D-Pad for Android/iOS builds and Gamepad support.
