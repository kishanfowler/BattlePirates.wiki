# Table Of Contents
1. Introduction
2. Technical Overview
3. Game Mechanics
4. Build Creation
5. Resource Management
6. Tool Instructions



# 1. Introduction
This document specifies a technical design for the gameplay of the game “Battle Pirates” (subject to change). It is based on the game Battle Ship. The concept is to make a game to recruit potential Navy personnel at conventions. We aim to make this fuly playable against an AI opponent. The game will be produced for a laptop to carry around to conventions. The specs of this laptop will be a minimum of 4GB RAM, an intel i5 7th generation, windows 10, Intel HD Graphics 630 and at least 2.5GB of storage.

# 

# 2. Basic Features

## 2.1 Attacks

for the attacks a turn system is needed. This turn system has a timer of 60 seconds. after the timer is up the turn has to be passed from player to AI and back. you do this by changing the gamestate in the GameManager to AITurn or PlayerTurn.

## 2.2 Special Attacks

