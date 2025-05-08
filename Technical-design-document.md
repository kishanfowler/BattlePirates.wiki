# Table Of Contents
1. Introduction
2. Technical Overview
3. Game Mechanics
4. Build Creation
5. Resource Management
6. Tool Instructions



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
- Choosing a character.
- Placing and rotating ships.
- Grid System.
- Win/Lose system.
- AI Opponent.
- UI

## 3.1 Attacking

for the attacks a turn system is needed. This turn system has a timer of 60 seconds. after the timer is up the turn has to be passed from player to AI and back. you do this by changing the gamestate in the GameManager to AITurn or PlayerTurn.

## 3.2 Special Abilities

### 3.2.1 Cross attack

An attack in the shape of a + where you hit 5 tiles at the same.

### 3.2.2 Fog cloud:
An ability where the player can place a cloud of fog on their own field. This will hide a 3 by 3 area from the opponent. The oppoent can still attack inside the cloud but does not get information. The cloud stays for 2 turns ending on your own 3rd turn after initial placement.

### 3.2.3 Ghost ship:
An ability where the player can place a fake 6th ship. This ship doesnt count toward the total ships that need to sink to win but causes confusion in the opponent.

### 3.2.4 Coin Flip:
An attack where the player flips a coin. If it lands on heads, the player attacks a random opponent ship. If tails their own ship gets attacked.


