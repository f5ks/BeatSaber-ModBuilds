# Read Me

- Mod builds for current Beat Saber version on Quest, because I really wanted to play latest packs and custom songs...
- Build by AI with minimal guidance - *I m already coding at work, don't need second job to play the game.* - Used Codex, Claude for multiplayer related, Gemini did the rest
- For most mods there are just dependency updates and tweaks to match game engine changes
- Multiplayer mods were biggest issue because the engine parts were reworked, mods seem stable but there still could be some bugs to iron out
- Tested on Quest 3 with version 1.46.0_34060 and previously on 1.45.3

#### Instalation
1. Install mod loader: Use dev version of mbf to make your quest game to be moddable https://mbf.bsquest.xyz/?dev=true (This will just install mod loader into bs, no mods are added automagically because 1.46 is new)
2. Install mods - drag qmod files into mbf webpage -> you should get success messages (if you get a failure just try to install other mods and then retry the failed one, some mods have dependencies on another ones and i was lazy to take notes since the workaround is retry later...):
- Code mods - those have to be first as those are the base for the rest
- Multiplayer mods + Chroma , Noodle - those are the ones I did this whole project for
- Optional - I recommend you to just give ai list of these and ask for descriptions, then pick whatever you fancy
3. Enjoy the game, if anything breaks you can always just redownload the game for a fresh vanilla version



-------------

Versioned repositories for multiplayer mods in case you wanna build it for yourself (contain 1.46 in branch):
- https://github.com/f5ks/BeatTogether.Quest.1.45.3
- https://github.com/f5ks/MultiplayerCore.Quest.1.45.3
