Based on the source code provided, here is a professional and comprehensive README.md file for your GitHub repository.

Super Mango 🥭
Super Mango is a 2D puzzle platformer built using C++ and the Raylib library. Navigate through dangerous terrains, dodge patrolling enemies, and collect coins to achieve the highest score.

🎮 Game Overview
In Super Mango, players control a character navigating through tile-based levels. The goal is to reach the end of the stage (marked by a star) while managing lives, health, and a score multiplier.

Key Features
Classic Platforming: Smooth movement physics including running, jumping, and sprinting.

Dynamic Enemies: Face off against patrolling spiders, flying birds, falling flames, and rotating saw blades.

Multiple Levels:

Level 1: The Sky World – Featuring floating platforms and open skies.

Level 2: The Castle – A dangerous fortress filled with spikes and traps.

Health & Lives System: Managing a 3-Heart Health system and a finite Lives counter. Collect coins to earn extra lives.

Parallax Backgrounds: immersive multi-layered backgrounds for depth.

🕹️ Controls

The game supports keyboard input for movement and menu navigation.
Action,Key
Move Left,A
Move Right,D
Jump,Space
Sprint,Q (Hold)
Pause Game,Esc
Quit to Menu,Q (While Paused)

🛠️ Tech Stack
Language: C++

Library: Raylib (Graphics, Audio, Input)


IDE: Visual Studio 2022 (Solution file included) 

📂 Project Structure

Super Mango.sln: The Visual Studio solution file for building the project.

Menu.cpp/h: Handles the main menu, keybindings screen, pause state, and transitions.

Player.cpp/h: Contains logic for physics, movement, collision detection, and animation states.

Levels.cpp/h: Manages map generation (using ASCII-based tile mapping), background rendering, and level loading.

Enemies.cpp/h: Controls enemy AI behavior, gravity logic for projectiles, and patrolling paths.

Animations.cpp/h: Handles sprite sheet slicing and frame updates for all entities.

🚀 How to Build and Run
Prerequisites
Visual Studio 2022 (with "Desktop development with C++" workload installed).

Raylib: Ensure Raylib is properly linked to your Visual Studio environment or installed via NuGet/Vcpkg.