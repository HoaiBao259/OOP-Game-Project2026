<img width="468" height="19" alt="image" src="https://github.com/user-attachments/assets/d91f0c16-d740-4725-853e-48403e24a048" /># Into the Void

### HCMIU — Semester 1, 2026–2027

**Members:**
**Do Phan Minh Tri - ITITMQ25003 |**
**Le Hoai Bao - ITCSIU22259 |**
**Dang Nguyen Nhat Vy - ITITDK22102 |**
**Ly Khai Minh - ITITWE22173 |**
**Long Gia Ky - ITITWE25008 |**

**Into the Void** is a Java 2D side-scrolling, lane-based action game developed for the Object-Oriented Programming course at the International University, Vietnam National University Ho Chi Minh City.

* *Task allocation:*
  1. Do Phan Minh Tri: Skills, projectiles, projectile manager, and Miasma Mage,...
  2. Le Hoai Bao: Gameplay and map code, character and monster design, debugging, UML diagrams, and report writing,...
  3. Dang Nguyen Nhat Vy: Cards, card manager, card-selection state, and cooldown manager,...
  4. Ly Khai Minh: Entity, player, keyboard input, and character animation sprites,...
  5. Long Gia Ky: Enemy manager, collision checker, enemy behaviors, and boss mechanics,...
  
The project applies object-oriented programming concepts to a game featuring automatic forward movement, enemy encounters, projectile combat, experience progression, and upgrade-card selection.

## Gameplay

The player automatically moves and fires toward the right while traveling through a long game world. The player can move vertically within a four-row lane to dodge enemies and their projectiles.

Defeating enemies grants experience. When the player levels up, the game can present three upgrade cards; selecting one applies its effect before gameplay continues.

### Controls

| Input | Action |
| --- | --- |
| `W` or `Up Arrow` | Move upward |
| `S` or `Down Arrow` | Move downward |
| Mouse click | Select an upgrade card |

The player moves and performs basic attacks automatically.

## Main Features

- A long side-scrolling game world with a camera that follows the player
- A tile-based map with collision checking
- Multiple enemy types with different movement and attack behaviors
- Player and enemy projectile systems
- Experience, level progression, and upgrade cards
- Background music and sound effects

## Object-Oriented Design

The project uses object-oriented programming concepts, including:

- **Inheritance:** Enemy and player classes reuse shared properties and behavior from `Entity`.
- **Encapsulation:** Classes manage their own state and expose methods for other systems to use.
- **Polymorphism:** Different entities provide their own implementations of shared update and drawing methods.
- **Singleton pattern:** Selected managers provide shared instances to the game systems.

## Technologies and Tools

- **Java** — game logic and object-oriented design
- **Java Swing** — application window and game panel
- **Visual Studio Code** — development environment
- **Git and GitHub** — version control and collaboration
- **PlantUML and Lucidchart** — UML diagrams

## Project Structure


src/
├── main/          # Application entry point, game panel, and constants
├── entity/        # Player, base entity, and card classes
├── inGameEntity/  # Tile and enemy classes
├── skills/        # Skills and projectile classes
├── utils/         # Input, camera, collision, and gameplay managers
└── res/           # Maps, sprites, and audio resources

> 3. Other:
  * Show the github project page: [https://github.com/HoaiBao259/OOP-Game-Project2026]
  * Discuss challenges in the project: 
    1.Time management
    2.Fix conflicts and bugs
    3.Make the graphic more eye-catching
(Framework, Multi-threading)
  * Presentation:
    link
  * UML Diagram:
    ![Into the Void UML Diagram](OOP_GAME_2026_UML.png)


  * **Reference:**

