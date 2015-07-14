# Game Design

## Objective

**single player**
Get high-score and defeat yourself or compare ranking with players all over the world.

**multiplayer**
Compete with friends

## Gameplay Mechanics

I am inspired by "Super Hexagon".
There is a black hole at the center of screen.
Players rotate on orbit around the black hole.
Debris is coming from outer space and try players into black hole.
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

Week 1: 2015-07-13 ~ 2015-07-18

- [x] Create GameScene
- [x] Add orbit which players can move
- [x] Create Player
- [x] Ride player onto an orbit
- [x] Add touch handling to move player along the orbit
- [x] Create Obstacle
- [x] Create orbits which obstacles are places
- [x] Move obstacle orbits towards to the blackhole.(which means obstacle orbits get smaller)
- [x] Add obstacles onto obstacle orbits
- [x] Spawn other obstacle orbit
- [ ] Check collisions
- [ ] Create MenuScene
- [ ] Go to GameScene from MenuScene
- [ ] Get back to MenuScene from GameScene when game is over

Week 2: 2015-07-21 ~ 2015-07-25
**Polish game: I wanna make this game fun use this week**

Week 3: 2015-07-28 ~ 2015-08-01
- Check if Game Over
- Create Menu Scene
- Create multiplayer mode which just compare scores
	- If I could, I wanna create same obstacle pattern between a friend and me