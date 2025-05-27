# Table Of Contents
1. Introduction
2. Technical Overview
3. Game Mechanics
4. Build Creation
5. Resource Management



# 1. Introduction
This document specifies a technical design for the gameplay of the game “Battle Pirates” (subject to change). It is based on the game Battle Ship. The concept is to make a game to recruit potential Navy personnel at conventions. We aim to make this fuly playable against an AI opponent. The game will be produced for a laptop to carry around to conventions. The specs of this laptop will be a minimum of 4GB RAM, an intel i5 7th generation, windows 10, Intel HD Graphics 630 and at least 2.5GB of storage.

# 2. Technical overview

## 2.1 Coding conventions
refer to [Code Conventions](https://github.com/kishanfowler/BattlePirates/wiki/Code-conventions)

## 2.2 Technologies used
The engine used will be Unity version 6000.0.37f1
The extensions we use will be spine importer and 2d PSD Importer
The game will be programmed in C#

## 2.3 Performance budget
The game has to be ran on a budget laptop at 60 fps.

## 2.4 Analysis platform
We use the unity built-in performance analyser.

# 3. Basic Features

The mechanics of the game are:
- Attacking.
- Special abilities.
- Win/Lose system.
- Grid System.
- Placing and rotating ships.
- AI Opponent.
- UI
- Choosing a character and ability.

## 3.1 Attacking

for the attacks a turn system is needed. This turn system has a timer of 60 seconds. after the timer is up the turn has to be passed from player to AI and back. you do this by changing the gamestate in the GameManager to AITurn or PlayerTurn. The turn system will be implemented in the `GameManager` class.
The normal attack should be written as a function whic is accessible by the player as well as the AI. It should be written in the `AttackManager` class.

## 3.2 Special Abilities

For the special abilities we have an `AttackManager` class. In this class we define the abilities in seperate functions. these functions can be called by the UI button corresponding to the special ability.

### 3.2.1 Cross attack

An attack in the shape of a + where you hit 5 tiles at the same time. 

### 3.2.2 Fog cloud:
An ability where the player can place a cloud of fog on their own field. This will hide a 3 by 3 area from the opponent. The oppoent can still attack inside the cloud but does not get information. The cloud stays for 2 turns ending on your own 3rd turn after initial placement. This cloud spawns in and can be moved by the player ONCE initially before it is placed.

### 3.2.3 Ghost ship:
An ability where the player can place a fake 6th ship. This ship doesnt count toward the total ships that need to sink to win but causes confusion in the opponent. This ship function the same way every other ship does.

### 3.2.4 Coin Flip:
An attack where the player flips a coin. If it lands on heads, the player attacks a random opponent ship. If tails their own ship gets attacked. This attack should get a random ship, this can be gotten with the `ShipManager` class list `PlayerShips.`

## 3.3 Win/Lose
After the player destroys all enemy ships the player wins and vice versa. This will be tracked by the `GameManager` and `ShipManger` classes.

## 3.4 Grid System
The grid system will have a class `GridManager` where the pplacement of the grid itself will be generated. The `GridManager` class has an offset x and y variable for placing the grid where you want. The grid tile checks if theres a ship on top of the grid item.

### 3.4.1 Placement system
The placement system consists of the `PlacementManager` and `ShipPlacer` classes. The `PlacementManager` allows the player to move the ship when the `left mouse button` is pressed and held and rotate when `left mouse button` is clicked. The `ShipPlacer` class gets the grid tile under it with the `GetTileAtPosition()` function in the `Gridmanager` class and then places the ship on the tile. Because the ships lengths vary, the placement should be in the middle of the ship. To calculate the middle but still have it snap to the grid we use the formula `Clamp((ShipLength/2-1), 1, 3)`.

## 3.5 AI
The AI will have its own class named `AIManager`. In this class the ai chooses a random ability to use, a random character to use and places ships randomly. When its the AI's turn it chooses a random spot to attack. After it hits something it will search in a + pattern around that spot. After it hits something again, it will search in a line from the grid item it hit.

### 3.5.1 AIManager
In the AIManager, the AI has a lot of variables that it uses to be able to place the ships correctly, attack the correct grid coördinates, select a powerup with the correct character, use the chosen powerup and check if it lost or not. This script makes use of: 
- PlacementManager
- GridManager
- GameManager
- ShipManager

The PlacementManager is used for the placement of the AI ships, as is the GridManager and ShipManager. The GameManager is mainly used to check if it is the AI's turn or not.
When the PlayingPhase scene starts, the AIManager first checks if it already has a chosen powerup, if not it randomly selects one. Then it initializes the ships by placing them within the borders of its grid, without overlap and places the ghostship if it has chosen that powerup. When all ships are placed, their SpriteRenderer and BoxCollider are turned off and the shots are initialized. Here it clears a list of shootable targets, aka the players grid tiles from a previous game, and reassigns the newly generated grid tiles as shootable targets. Then it waits for the turn time to run out or for the player to shoot, after which the AI will attack a random tile on the players grid and will continue attacking after it hits a player's ship. If it misses, its turn ends and sets the gamestate to be playerturn. 

## 3.6 UI
The UI is made with the UI builder thats built in to unity. The UI in the game is made up of VisualElements, Buttons and Labels for text. The usability of the buttons is determined in the ButtonHandler script. The look of the UI is made by the UI artist and put in by the UI dev. The UI has 5 Source assets: Main menu UI, PlanningUI, PlayingUI, VictoryUI and DefeatUI. Each scene has its own source asset. Each asset has multiple screens that are turned on or off with the use of buttons.

## 3.7 Choosing a character and ability
When loading into the game a screen pops up where you can choose the character you want. This is done in the `CharacterManager`. After the player confirms, the screen switches to the ability select screen. Each ability has a button to choose it. After confirming the `GameManager` keeps the ability and sets it as the correct one in the UI. 

# 4. Build Creation
Builds will be made at the end of every day to see how the game functions.

# 5. Resource Management
When creating a new C# script put it in the `assets/scripts` folder.

When importing art put it in the `assets/art/'art-asset'` folder.

For everything else put it in the `assets/'asset-type'` folders.