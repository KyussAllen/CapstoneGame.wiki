Kyuss Engler  

IT 460 

Professor Harlan 

April 21st, 2025 

    Capstone SRS Document 

1. Introduction 

1.1 Purpose 

The game is going to be a silly game about mice fighting over cheese, it's just entertaining, so the main purpose of the project is to be an exciting an enjoyable topic to help motivate myself and keep me interested so I can continue to work on this project for years to come. 

1.2 Scope 

The core gameplay of the project involves a player character moving across multiple levels. The game will combine platformer, shooter, and puzzle mechanics. The goal is to complete at least 6 levels during this course, though this might be subject to change depending on the project’s development progress. 

1.3 Intended Audience 

The primary audience for the game includes my friends and family, casual gamers and platformer fans. The target age group is 13+. 

2. Overall Description 

2.1 Product Perspective 

The game will be developed as a standalone project, primarily using C# for scripting and built in Unity. The development environment will be Visual Studio, and the game will be a single-player experience. 

2.2 Product Functions 

The game will include the following functions: 
 - Player movement (left, right, jump, duck) 
 - Enemy movement on predetermined paths, with conflicts upon contact or via other mechanisms 
 - Level progression through a set goal 
 - In-game UI for health, score, and possibly a map 

3. Specific Requirements 

3.1 Functional Requirements 

FR1: The player character can move left, right, jump, and duck. 
 FR2: Enemies will follow predetermined paths and conflict with the player either on contact or other means. 
 FR3: The level ends when the player reaches a set goal. 
 FR4: The UI will display player health, score, and optionally, a map. 

3.2 Non-Functional Requirements 

The game will be developed in Unity and programmed primarily in C#. The intended hardware interfaces are the keyboard, and possibly the mouse. The final product will support mouse input, although this is not expected to be completed during the course. The game should run on standard Windows systems and will target a 13+ age range. 

4. External Interface Requirements 

4.1 User Interfaces 

The user interfaces will include: 
 - Main menu 
 - Pause menu 
 - In-game HUD displaying health, score, and possibly a map. 

4.2 Hardware Interfaces 

The game will support the keyboard for player input, and possibly the mouse for additional functionality. 

4.3 Software Interfaces 

The game will be built using Unity and integrated with an audio library for sound effects and background music. 

5. Other Requirements 

5.1 Safety Requirements 

No safety requirements are necessary for this project. 

5.2 Security Requirements 

A save feature will be implemented to ensure the player can preserve progress within the game. 

5.3 Design Constraints 

The development of the game will be constrained by the developer’s current programming knowledge. The project will aim to be scoped appropriately for the course but will be designed to allow growth after completion. 

5.4 Future Enhancements 

After the class completion, the following enhancements are planned: 
 - Additional levels 
 - New enemy types 
 - Possible multiplayer speedrun mode 

Week 4 Updates: Started to learn about Unity, merged Github and Unity project together after several failed attempts. Started the foundations of code, with a player character having the ability to move left, right, and jump on a variable index. Also figured out collision physics in Unity. My goal for next week is to smooth out the jumping animation, give more life to the player character, introduce side scrolling elements for longer level times, and figure out a health/combat system, along with the necessary Ui.
 