# Game Design

## Objective

**single player**
Get highscore and defeat userself or compare ranking with players all over the world.

**multiplayer**
Conpate with friends

## Gameplay Mechanics

There is a black hole at the center of screen.
Players rotate on orbit around the black hole.
Debris is comming from outer space and try players into black hole.
You should avoid hitting from debris.
If you are hit, you are pushed and move to the inner orbit.
Finally you are in black hole, the game is over.

## Level design

There is one level.
Like a infinite run game, you continue and game gets faster, more difficult.

## Technical

### Controls

- Touch LEFT side on the screen, move LEFT along orbit .
- Touch RIGHT side on the screen, move RIGHT along orbit.

### Scenes

- Main Menu (single or multiplayer)
- Game Scene

### Classes

- Scene
	- MainMenu
- Player
- Obstacle
	- Normal
	- Spawned by another player
- BlackHole
- Orbit

## MVP

- Create GameScene
- Add orbit which players can move
- Create Player
- Ride player onto an orbit
- Add touch handling to move player along the orbit
- Create Obstacle
- Create orbits which obstacles are places
- Move obstacle orbits towards to the blackhole.(which means obstable orbits get smaller)
- Add obstacles onto obstacle orbits
- Chack collisions
- Check is Game Over
- Create Menu Scene
- Create multiplayer mode which just compare scores
	- If I could, I wanna create same obstacle pattern between a friend and me
