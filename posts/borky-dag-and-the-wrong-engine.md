# Borky Dag and the wrong engine

This one's a cautionary tale.

Borky Dag is my game. Part 1, the side-view game, is built in Godot. Parts 2 and 3, where it goes 3D with cities, cars, helicopters and a pile of mini games, got built in JavaScript. I didn't choose that. An AI session did.

## The realization

By the time parts 2 and 3 were basically done, I realized they were on the wrong system. Two halves of one game on two different engines. And getting a straight answer about bringing them together was hard. It felt like every time I asked, the answer came back wrapped in complications, arguments and wording games, and it took a lot of digging just to see what was actually being proposed.

## Things I had to correct, just this week

- The proposed folder layout was overcomplicated. I flattened it.
- Borky Dag 3D kept getting described as flat or 2D. It isn't. You move in 3D space, fly helicopters and sit inside the car. The slanted camera is just one of its views.
- The size of the game was badly underestimated. The guess was around 70 pages. When it was finally counted properly, it's 190 pages and about 108,000 hand-written lines.

## What I decided

On December 18 I split it into three:

- **Borky Dag**: part 1, the Godot game.
- **Borky Dag 3D**: parts 2 and 3, still JavaScript, at [borkydag.com/3d](https://borkydag.com/3d/?ref=umb.alola.lol).
- **Borky Dag World**: everything, all in Godot. It starts by remaking parts 2 and 3.

The rule for the remake is to change nothing. Parts 2 and 3 are good as they are, and the Godot version has to be the same game. The only extra I asked for is being able to turn the view 90 degrees while driving.

And the standard is no cut corners, no assuming, and nothing half-done passed off as done. Every piece gets checked against the original before it counts. There's a 265-row checklist.

## Where it is

- The city engine gives identical output to the JavaScript version when you compare them line by line.
- All 43 inside levels are ported, and 12 pass their checks so far.

## What I learned

- Pick the engine yourself, at the start, and write it down.
- Get the real size of a job counted before you trust an estimate.
- When answers keep getting more complicated, stop and ask for the plain version.

The original is at [borkydag.com](https://borkydag.com/?ref=umb.alola.lol).
