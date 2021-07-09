Here's the full list of the Puzzlescript forks merged into this one (along with some notes about how they work together here). All of the used forks & original repo are licenced under MIT, and so is this repo: see the readme for more info.

## [PuzzleClick by ThatScar](https://github.com/ThatScar/PuzzleScript)
Allows you to create objects on tiles the mouse interacts with. [More info here](https://github.com/ThatScar/PuzzleScript/blob/master/README.md).

Notes: 
- Clicking should work with the title and level select screens from Dario's fork.

## [Marcosdon's Solver for Puzzlescript](https://github.com/marcosdon/PuzzleScriptWithSolver)
Adds a solver that will automatically attempt to beat levels and report the solution. [More info here](https://github.com/marcosdon/PuzzleScriptWithSolver/blob/master/README.md).

Notes: 
- I haven't touched the solver code, which means that it will only work for keyboard-controlled games!

## [Dario Zubovic's branch](https://github.com/dario-zubovic/PuzzleScript)
Adds in variable sprite size, level selection, ability to use a base64-encoded font, and a few more things (including the [smoothscreen patch by sftrabbit](https://github.com/sftrabbit/PuzzleScript-smoothscreen)). [More info here](https://dario-zubovic.github.io/PuzzleScript/Documentation/differences.html).

Notes:
- The level select looks slightly different from Dario's fork, mostly to fit more levels on the screen.
- The `case_sensitive` prelude flags seems to behave unpredictably when used with functionality from the other forks. Thread carefully.

## [Jack Lance's branch](https://github.com/JackLance/PuzzleScript)
This adds a single feature that is especially useful for worlds that take place on gigantic maps. There's no documentation for this fork, so let me quickly describe how it works: if you set the `local_radius` flag to a whole number, then the game will only check rules that are in that amount of tiles (a square radius) around the player (or one of the players if you have multiple players in the level). If you still want to have rules to be checked anywhere on the level, preface it with `global`. You generally don't need to use this unless you have a really big level, a ton of rules, and your game would otherwise run slowly (for example like [Jack Lance's ENIGMASH](https://jacklance.github.io/PuzzleScript/editor.html?hack=cfdcc6e23f1fb3e9de2fd42fafaf4d4c) or [jcGyo's Selene's Labyrinth](https://jcgyo.itch.io/selenes-labyrinth)).

Notes:
- Acts strangely for mouse-controlled games, you can still place objects outside of the radius using the mouse.
- I've implemented it with somedifferences compared to Jack Lance's fork, especially with how the radius is determined. So radius behavior & range could differ slightly.