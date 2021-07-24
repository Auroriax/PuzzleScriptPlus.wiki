Commands are the words you can use after a rule (like CHECKPOINT and CANCEL). This fork adds a couple of new ones:

## Exit
If you add exit after a rule, it'll behave as if the player pressed Escape: meaning it will exit out of the level. It is intended to allow mouse-controlled games to click a button to back to the title screen or level select without using the keyboard. 

## Prelude flags
Some prelude flags (such as `key_repeat_interval` and others) can be changed using rules. See the [[Realtime Metadata Twiddling|Realtime-Metadata-Twiddling]] page for more info.

## Goto
Using sections, you can create branching levels and other kinds of interconnected rooms. See https://auroriax.github.io/PuzzleScript/Documentation/levels.html#section-and-goto for more info.