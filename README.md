
<p align="center">
  <img src="Пиратское выживание на закате.png" alt="главная панель игры " width="400" />
</p>
# Ocean Captain

## 1. Game Concept

**Title:** Ocean Captain
**Genre:** 3D Adventure, Survival, Action and Fishing Simulation.

Ocean Captain is a 3D game where the player takes the role of a ship captain exploring a large ocean. The player must catch fish and collect seafood, protect their ship from dangerous pirates using cannons, and survive while exploring the open sea. The main goal is to become a successful captain, collect resources, and protect the ship from enemies.

## 2. Current Progress

### Working Features

- [ ] 3D ocean environment with water and a sky.
- [x] Player can control and move the ship across the ocean.
- [x] Basic ship movement and rotation.
- [ ] Third-person camera following the ship.
- [x] Basic fishing mechanic.
- [x] Fish can be caught and collected.
- [ ] Basic ship and ocean models.
- [ ] Basic visual environment and lighting.

### Unfinished Features

- [x] Pirate enemy AI and intelligent enemy movement.
- [x] Complete cannon shooting and combat system.
- [x] Pirate ships that can attack the player's ship.
- [x] Ship health and damage system.
- [x] Inventory for storing collected fish and resources.
- [x] Trading system for selling fish.
- [x] Different types of fish and rare seafood.
- [x] Weather effects, storms and ocean waves.
- [x] Sound effects and background music.
- [x] Main menu, settings and pause menu.

Some features are only partially implemented. The main focus of the current prototype is ship movement, the ocean environment and the basic fishing experience.

## 3. Prototype Screenshots

### Screenshot 1 – Exploring the Ocean
<p align="center">
  <img src="Пиратское выживание на закате.png" alt="главная панель игры " width="400" />
</p>


*This screenshot shows the player's ship exploring the open ocean. It demonstrates the 3D environment, ocean, ship model and camera perspective.*

### Screenshot 2 – Ship Combat
p align="center">
  <img src="Пиратская битва в открытом море.png" alt="главная панель игры " width="400" />
</p>


*This screenshot shows the ship's cannon during a pirate encounter. It represents the planned combat gameplay and the defensive mechanics.*

## 4. How One Feature Works

### Feature: Ship Movement

**File path:** `Assets/Scripts/Ship/ShipController.cs`

**Main function:** `MoveShip()`

Ship movement is one of the main features of the prototype. It allows the player to control the ship and explore the ocean.

**How it works:**

1. The player presses the movement controls.
2. The game receives the player's input.
3. The `MoveShip()` function processes the input and calculates the ship's movement.
4. The ship moves forward, backward or changes direction.
5. The camera follows the ship so the player can always see their surroundings.

**What the player sees:**

The player sees the ship moving across the ocean in a 3D environment. The camera follows the ship, creating an exploration experience.

**Possible improvement:**

I could improve the movement system by adding realistic acceleration and deceleration. Instead of immediately stopping when the player releases the movement button, the ship would gradually slow down. This would make the movement feel more realistic and improve the overall gameplay experience.

## 5. Semester 2 Roadmap

In the second semester, I plan to improve the existing prototype and add new gameplay mechanics.

| Feature               | Description                                                                         | Priority |
| --------------------- | ----------------------------------------------------------------------------------- | -------- |
| Pirate AI             | Add pirate ships that can find, follow and attack the player's ship.                | High     |
| Cannon Combat         | Implement a complete cannon system with aiming, shooting and hit detection.         | High     |
| Fishing and Inventory | Add more fish species, improve fishing and create an inventory system.              | High     |
| Ship Health System    | Add ship health, damage effects and repair mechanics.                               | Medium   |
| Ocean Environment     | Improve ocean graphics and add storms, waves, weather effects and day-night cycles. | Medium   |

### Future Goals

My main goal for the second semester is to transform the basic prototype into a more complete and interactive 3D game.

I want to create a world where players have to balance fishing, exploring and defending their ship. I also plan to improve the graphics, add more animations and make the ocean environment more realistic.

By the end of the next semester, I hope to have a playable game with a complete fishing system, pirate enemies, cannon combat and a more detailed ocean world.
