If you want to change the realtime_interval of your game during runtime, you can add `runtime_metadata_twiddling` to your prelude. To see log output of metadata changes, add `runtime_metadata_twiddling_debug`.

After this prelude flag has been set, you can change the parameters of some prelude flags based on rule patterns like this:

```
[> Player | SlowBtn] -> realtime_interval 0.5
[> Player | FlickBtn] -> [> Player | ] smoothscreen flick 5x5 3x3
```
Any changes you make with this will be included in the undo history of the level.

Currently the prelude flags that support this are:
* `zoomscreen`
* `flickscreen`
* `smoothscreen`
* `key_repeat_interval`
* `realtime_interval`
* `again_interval`
* `background_color`
* `text_color` (for `message`)
* `noundo` (set to anything to enable and `wipe` to disable, see below)
* `norestart` (set to anything to enable and `wipe` to disable, see below)

You can also combine these directives with rule patterns and other flags like ``nosave`` and ``again``. Just like with `message`, the prelude flag needs to be the rightmost argument in the rule:
```
[ Player ConveyorRight] -> [right Player ConveyorRight] again again_interval 0.5
```

Two special parameters allow you to access a previous value or completely wipe the prelude flag:
* `default` will return the value to how it was at the beginning of the level.
* `wipe` removes the option and value from the metadata (allowing you to do cool stuff like toggling realtime).

You use these special keywords like this:
```
[> Player | WipeButton] -> realtime_interval wipe
```

**To see an example, open the editor, then click Load Examples > "Realtime Metadata Twiddling".**

# Special cases

## `noundo`

Once a turn ends with `noundo` being set, that turn becomes *irreversible*, meaning you can't undo back past it. This is different from using the `nosave` command, which will only avoid saving the *current* turn to the undo stack. So if you have:

```
[> Player | no SkipUndo] -> noundo wipe
[> Player | SkipUndo] -> noundo yes

[> Player | SkipSave] -> nosave
```

It'll work like this ([code here](https://auroriax.github.io/PuzzleScript/editor.html?hack=b1c465cf3860ec2d7d7dd166883c60d5)):

[[/img/ps_undoexample.gif]]


_Special thanks to minotalen for writing [the original version](https://gist.github.com/minotalen/e35a7e6f6eaf55dfb2faae80b845ff82) of this article!_