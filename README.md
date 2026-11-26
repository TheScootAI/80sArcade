# Crosswire Arcade

A roguelite made of seven small arcade cabinets, built as a single `index.html` with canvas 2D and no build step. It is the follow-up to [Swarmfall](https://github.com/TheScootAI/swarmfall): the same pick-a-mod, spend-your-winnings loop, spread across seven different games.

The idea that ties it together: **every cabinet teaches a trick, and the trick leaks into all the others.** Clear a stage of the shooter and you can take its blaster into the maze. Clear the brick breaker and its ball starts bouncing around the shooter.

## The cabinets

| Cabinet | Genre | Goal | Teaches |
| --- | --- | --- | --- |
| Swarmfall '84 | Fixed shooter | Destroy the formation | **Blaster**: your piece fires bolts in every cabinet |
| Dot Heist | Maze chase | Grab every gem | **Power Surge**: power orbs appear everywhere; while powered, whatever touches you is destroyed |
| Brickstorm | Brick breaker | Break every brick | **Wrecking Ball**: a ball bounces around every cabinet |
| Jaywalk | Lane crosser | Carry the parcels across | **Road Rage**: a runaway truck flattens a row every few seconds |
| Claw Climb | Climbing platformer | Climb the shelves and pull the plug | **The Claw**: a prize claw plucks out the threat nearest you |
| Flak City | Missile defence | Shoot down every bomb | **Airburst**: a flak shell bursts in the thickest crowd of threats |
| Rock Drift | Space rocks | Break every rock down to dust | **Chain Reaction**: whatever you destroy explodes and damages its neighbours |

All seven are original takes on their genre, not copies of any one game.

## Three ways to run it

These are three experiments on the same cabinets, to find out which structure is the most fun.

- **Arcade Tour**: clear a stage, pick a mod, choose the next cabinet from three. Three lives for the whole trip.
- **Last Quarter**: stay on one cabinet while it heats up (and pays more tickets). When it beats you, your next quarter buys three lives on a different machine. Three quarters.
- **Channel Surf**: the cabinet changes every 25 seconds, mid-game. Each one keeps its state until you come back.

After every stage you pick one of three mods. One of them is always the trick of the cabinet you just cleared. Tickets carry over between runs and buy permanent upgrades at the prize counter (saved in the browser's local storage).

## Play

Open `index.html`, or serve the folder with any static host (GitHub Pages works as is).

- **Touch:** drag to steer (shooter, breaker), touch anywhere and drag like a joystick (maze, space rocks), tap the four-way pad to hop (crosser), pad plus a JUMP button (climber), tap the sky (missile defence).
- **Keyboard and mouse:** mouse or ← → to steer, arrow keys or WASD to turn, hop, climb and fly, Space to jump, click to fire flak, 1 2 3 to pick, P to pause, M to mute.

## How it is put together

Everything lives in the one script, in this order:

- **Shared effects** (`FX`, `updateFX`, `hurt`): tickets, bolts, wrecking balls, the truck, power orbs, lives and shields. These work in any cabinet.
- **Cabinets** (`Swarm`, `Heist`, `Brick`, `Walk`, `Climb`, `Flak`, `Rock`): each is a self-contained game that exposes the same few functions: `start(level)`, `update(dt)`, `draw()`, `avatar()`, `aim()`, `strike(x, y, r, dmg)`, `targets()`, `respawn()`. `strike` is the whole crosswire trick: a bolt, ball or truck from the shared layer asks the current cabinet "did I hit something here?", and the cabinet answers for its own enemies, guards, bricks or cars.
- **Run flow** (`startRun`, `enterCab`, `stageClear`, `openDraft`, `openRoute`, `lifeOut`, `flipChannel`): the three modes are small differences in when the cabinet changes.

To add another cabinet, write one more object with those functions and add it to `CABS`. To tune, look at `MODS`, `SHOP`, `MODES`, `recalc()` and `level()` near the top.
