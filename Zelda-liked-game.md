# Game Design

## Objective

Defeat enemy with friends.
Character can power up with some of items and try to defeat stronger enemy.

## Gameplay Mechanics

This game is top-bottom view.
Players can move in 2d field and attack to enemy.
There are some enemies has different parameters.
Player can select enemy to defeat.

## Level Design

## Technical

### Controls

- Tap and move finger to move players
- Swipe to attack

### Scenes

- Main menu (select single player or multiplayer)
- Select level (select enemy to defeat)
- Game field

### Classes/CCBs

- Scene
	- MainMenu
	- LevelSelectMenu
	- GamePlay
- Field
- Character
	- Player
		- Solder
		- Archer
	- Enemy
		- Bird
		- Dragon

## MVP

**I MUST update here**

- Create a player which can only move
- Create field which limit player movement
- Create an enemy which do nothing
- Add an attaking function onto player
- Add collisions check between a player attaking and an enemy
- Add an attaking function onto enemy
- Add an AI onto enemy (only move and one kind of attack)
- Add hitpoint and damage