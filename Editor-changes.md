This page lists major changes that don't influence the games themselves, but do influence which new tools are available in the editor.

- You can save up to 50 projects instead of 20.
  - Do note that in most browsers, the Puzzlescript editor can store around 5MB of data in local storage. Which means that if you go over approx. 100kb of data per saved project, you could go over this limit.
- The bird button will toggle `verbose_logging` at runtime. Now you can toggle verbose logging easily whenever you need it, instead of having to rebuild the entire game. 
  - Do note that this option is reset every time you run the game.
- There are buttons to resize the text of the editor & console in the top right.
  - Useful to keep the text readable without impacting the game view too much.
- In the level editor, you can scroll the mouse wheel to jump from one item to the next.
- If you save a project, the current `title` will be displayed in a console message, so you can double check if it saved under the right name.
- Share works, but it uses the alternate Github authentication method from [Clément Sparrow's Patternscript](https://github.com/ClementSparrow/Pattern-Script). You can [see more info & log in here](https://auroriax.github.io/PuzzleScript/auth_pat.html).
- There are some new examples, see the "Load Example" dropdown in the editor.
  - Need more? [I maintain a collection on itch with games & other stuff that were made using this fork](https://itch.io/c/1609485/made-with-puzzlescript).

## Tricks from Vanilla Puzzlescript
I'd like to add a few extra tricks that are available in the vanilla Puzzlescript editor, but easily overlooked (and, of course, also available here):
- Ctrl + Click a level to load it immediately. (This also works for levels printed in the console.)
- Alt + Drag will allow you to do a grid selection, which makes editing sprites and level a lot less tiresome in some cases.
- There's an alternate way of sharing the game if the SHARE option in the engine is not working for you:
  1) Log into Github Gists, then make a gist with a file called `script.txt`, and copy your Puzzlescript source code in there. 
  2) Save the project, and you should get an URL like `https://gist.github.com/Auroriax/deda0618eb725a5d71ed60ec6fbbc0aa`. 
  3) Now, you can link to your project by appending the last bit of that url to `https://auroriax.github.io/PuzzleScript/play.html?p=`. So in this example, you'd get `https://auroriax.github.io/PuzzleScript/play.html?p=65c0e7ab38cfc25806e11a6dcacfb3ad`. 
And you can also use this to update your game later, so it's super handy!