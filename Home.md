## General install instructions

Patchwork (despite its name) doesn't modify the game files in any way, files it creates are not used when game is launched normally. There is usually no need to create a separate copy of the game, just copy contents of the 7z over your game folder and it should more or less cooperate with whatever is already there (bepinex,ipa,associated mods). Don't forget you need to enable mods in launcher, those don't load by default.

If you have previous version of pw, you may need to delete `patchwork/mod` and `patchwork/cache` and `patchwork/scripts`. xml/json configs can be usually kept.

The `hardpatch_onlydebug` version, on the other hand, does modify the game files (this is normally virtualized by the exe launcher). Use hardpatch only if the exe doesn't work for you at all, as it is rather error prone to switch game installs back and forth.
