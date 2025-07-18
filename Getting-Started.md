This is a guide to help you setup zMultilogue plugin in your Gothic mod.

## Installation
You have to have [Union](https://drive.google.com/file/d/1AkU5qvxIx7zc3kdpGAwlgA-2WiGS7sU5/view) installed to use zMultilogue.

### Global
1. Download the `zMultilogue-<version>.vdf` form [latest release](https://github.com/Silver-Ore-Team/zMultilogue/releases/latest).
2. Place the file inside `<GOTHIC_ROOT>/Data` with to automatically load the plugin at the start of the game.

### Mod
1. Download the `zMultilogue-<version>.vdf` form [latest release](https://github.com/Silver-Ore-Team/zMultilogue/releases/latest).
2. Rename the file to `zMultilogue.mod`, place it inside `<GOTHIC_ROOT>/Data/ModVDF`.
3. In `YourMod.ini` add the file into `[FILES].VDF` key:

```ini
[FILES]
; NOTICE DOUBLE SPACE!
; If you use multiple VDF files, 
; you have to separate them with TWO spaces
VDF=YourMod.mod  zMultilogue.mod
```

## Setup
> [!IMPORTANT]
> Since [v0.1.9](https://github.com/Silver-Ore-Team/zMultilogue/releases/tag/v0.1.9) there is no need to include `ZS_MULTILOGUE` routine. It is now done automatically with zParserExtender


~~To make the plugin work you have to add the `ZS_MULTILOGUE` routine to your scripts.~~
```cpp
func void ZS_MULTILOGUE() {
};

func int ZS_MULTILOGUE_LOOP() {
    if (InfoManager_hasFinished()) {
        return LOOP_END;
    } else {
        return LOOP_CONTINUE;
    };
};

func void ZS_MULTILOGUE_END() {
};
```
~~The best way to do it is to create a new file, for example `ZS_MULTILOGUE.d` and place it among other routines.~~

~~**MAKE SURE THAT THIS FILE IS INCLUDED IN `GOTHIC.SRC`**~~