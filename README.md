# (Nintendo) "Switch Tool Assisted Speedrun" (STAS) File Format

> [!CAUTION]
> This specification is work-in-progress. Although [stas.ksy](stas.ksy) contains the "finalized" `v0` of the file format, it is not adhering to some of its own design ideas. Please wait a few days until `v1` is published, which is the first "proper" version.

STAS aims to be a game-agnostic script format, standardized by the Super Mario Odyssey TASing community. Compared to previous formats, it is more compact, is able to store more info, and controller inputs are more accurate to the information that controllers actually send to the console.

It is versioned and extendable per-game and per-editor, and can not only be used to run scripts from file, but also remote-control the game through individual packets.

This README file is intentionally kept vague and does not describe the actual file/command layout apart from generic properties. Please refer to the format's actual specification in [stas.ksy](stas.ksy) for further information on the encoding and data stored in the file.

The specification is declared as [Kaitai Struct](https://kaitai.io/). Using their [Web-IDE](https://ide.kaitai.io/) and/or [command line tools](https://github.com/kaitai-io/kaitai_struct_compiler), parsers for many languages can be instantly generated from this specification.

## Generic Concept

Script files and the protocol are made up of a lot of commands executed in sequence. Each command may trigger an action or check within the playback implementation or game. Commands are always ran sequentially (there are no jumps or skips), and each command may only start execution once the previous command has finished. Commands are executed directly back-to-back, and as long as there is no `FRAME` command, will execute without waiting or syncing to the game. `FRAME` commands are used to wait for a specific frame within playback, where `0` indicates the first frame, and subsequent frames will increment this counter by one - although the precise meanings of a "frame" may vary between games and game-addon version (example: ignoring loading times). Commands either perform a one-off action like changing an in-game setting or teleporting the player, or persistently change the state of the game or input system, until a new command updates it again.

A basic input file that first teleports the player to (100,200,300), then presses A and additionally B on the subsequent frame, holds both for 5 frames before releasing it again, may therefore look like this:
```
TP(100,200,300)   # game-specific command to teleport the player
FRAME(0)          # indicate that we would like to start playback by waiting for frame 0. Important for example if "frame" only counts outside of loading zones, and playback is started within a loading zone.
CONTROLLER(A)     # press the A button and hold it until CONTROLLER(...) is changed again
FRAME(1)          # wait for frame 1
CONTROLLER(A+B)   # now press A and B together
FRAME(6)          # wait until frame 6 (frame 1 + hold for 5 frames)
CONTROLLER()      # clear controller input
```

Note that this example is only to visualize the concept of commands and waiting between frames. The format itself is a binary file format, therefore commands will not be easily readable like this. The final `CONTROLLER()` is required to clear inputs, as implementations may decide to not clear input data at the end of playback.

## STAS File

STAS is a binary file format, meaning that it cannot be edited with standard text editors - and it is not recommended to manually edit it in a hex editor either. For a smaller file size and easier machine-readability, all data is stored in their raw, binary form.

An STAS file starts with a header containing the file magic ("STAS") to identify the file format, followed by high-level metadata about the file and target, including versioning information and the ID of the game that this script can be played back on. After this, a second header contains metadata about the script file at hand, including number of controllers and author information. Note that there is no game-specific header, if games require additional information to be present in the file or need to verify additional information, this should be encoded in game-specific commands near the start of the file.

When comparing different versions of an STAS file, everything except the magic (`STAS`) and 2-byte STAS version might change. Within one version of the STAS file format, the generic file structure and generic commands may not change. A new version might only add a new command, such that playback implementations can safely read the new version (if default action on unknown command is "ignore"), or might re-arrange the entire file - the [CHANGELOG.md](CHANGELOG.md) should help on getting a better understanding. Game- and editor-specific commands are versioned independently, these commands may only be read if the version information shows that the implementation can understand them correctly. If versions mismatch here, it is up to the implementation to decide whether execution should continue with a warning, ignoring or potentially wrongly interpreting commands along the way, or if the file is rejected.

## Commands

After the headers of an [STAS File](#stas-file) and within standard communication when using STAS as protocol, an arbitary amount of commands can follow. Commands usually result in some action or check being done on the reading/receiving end (usually game-specific mods), where the specific action/check depends on the type of the command.

Commands are encoded in a TLV-style: Type, followed by its length, followed by the value/data of the command. This ensures that implementations that do not understand individual command (types) can just skip over them, and continue with the next one normally. Commands are always a multiple of 4 bytes in size.

The command types can be divided into three categories:
- [00000 - 32767] / [0x0000 - 0x7fff]: generic commands
- [32768 - 49151] / [0x8000 - 0xbfff]: editor-specific commands
- [49152 - 65535] / [0xc000 - 0xffff]: game-specific commands

Generic commands trigger actions or checks that are not specific to one specific game or editor. This includes waiting for the next frame, changing the current controller state, or touching the screen. These commands occupy the same IDs over all games and implementations, as their effect can be applied generically.

Editor-specific commands can be fully ignored by games. These can be used by editors to encode various additional information relevant when opening the file in the editor again. This can be arbitrary data, including loop information, function details or other scripting functionality. Note that this information may only be used as additional metadata, editors cannot expect games to parse and understand this information. This means that for example loops must be unrolled, and the editor-specific command may only contain information on which commands were the result of this unrolling process. Also note that opening the file in a different editor will likely lose all information stored here, if the new editor does not support importing annotations of the previous editor. To avoid confusion and crashes, it is highly recommended that editor authors [reserve themselves a range of editor versions](#for-editor-implementations), such that different editors may check if they can understand the annotations before use.

Finally, game-specific commands trigger actions or change options within each game specifically. This can be anything from teleporting the player or warping to a different part of the game, changing options in the game's settings down to hardcoding RNG values to ensure consistent playback of input files. Anything that cannot be applied on a hardware or OS-level should go into this category. Command IDs are intentionally not unique, as different games may use them for different purposes - as the game ID (and game-addon version) is contained in the file's header, the playback implementation can verify that it will understand all custom commands correctly before starting playback.

## For Playback Implementations

Here are some notes and gotchas when working on an implementation that can interpret and play back STAS files:
- first of all, check the file magic and version at the start of the file. Refuse to work if they are unknown and/or cannot be parsed, as no expectations can be kept for any data which follows, not even the header(s) itself.
- check title ID and game-version addon to ensure these commands are interpreted correctly. If they mismatch, all game-specific commands must be ignored - or the script may refuse to play back entirely.
- the number of commands in the script header is the relevant source of information - if more data is found before the file ends after these commands, ignore the additional data.
- the controller count and type in the script header may not be used to change the currently-connected controllers. This is only metadata to properly read the remaining file, if the number mismatches, either expect a command to fix it near the start of the script, or refuse to work.
- remember to work with padding whenever required (including the author field!). All commands are specified to be a multiple of 4 bytes in length, such that the start of a new command is always 4-byte aligned. Commands with a size that is not a multiple of 4 are invalid, behaviour is undefined in this case.
- parsing up to this point may happen on an external device (for example a server connected to the in-game mod), as long as checks are done correctly and validity/compatibility is ensured. It is recommended to do the interpretation of STAS commands on the device itself though, as the same format may be easily used as server-client communication protocol as well, so more code can be reused and more functionality can be shared. In this case, playback of a script may just be implemented as "streaming the script to the device as required", as long as it is ensured that network latency may not interfere with playback quality (e.g. pause the game while waiting for new data).
- editor-specific commands [0x8000 - 0xbfff] must be fully ignored, they do not provide any useful information for playback.
- implementations may ignore specific generic commands, if that specific input method, control action or check is unsupported or not implemented. If possible, emit a warning to the user that playback might be inaccurate.
- if an unknown command within the generic or game-specific commands range is encountered, warn the user about potential inaccuracies and ignore it.
- at the end of a script, input should be cleared.
- if possible, viable and sensible, support older versions of the STAS format and game addon, such that old files do not have to be converted before use.

## For Editor Implementations

Here are some notes and gotchas when working on an implementation that can write and edit STAS files:
- while reading the file, follow the same patterns and checks as a [playback implementation](#for-playback-implementations).
- if editor-specific commands should be used, reserve a range of versions for the editor version header field in the table below to ensure no conflicts happen between different editors.
- if not required for debugging purposes, refuse to parse any editor-specific commands if the version is set to `0xffff`. This value is reserved for debugging purposes, and should therefore be treated as invalid in non-debugging environments.
- a basic file layout in terms of command order may appear as follows:
    ```
    GAME_METADATA(...)   # game-specific metadata, as command near the top of the file
    GAME_OPTIONS(...)    # setup in-game options that potentially affect playback, for example gyro settings or camera sensitivity
    GAME_SETUP(...)      # prepare stage and player for playback (warp/tp/...)
    FRAME(0)             # indicate that metadata/setup is finished, playback starts now
    CONTROLLER(...)
    FRAME(...)
    [...]
    FRAME(n)             # wait for last frame of inputs
    CONTROLLER()         # clear inputs as last action before stopping playback
    # if required, clear other persistent generic and game-specific states (motion, amiibo, camera lock, ...)
    ```
    Note that this is only a recommendation, editors may write any command at any point in the file - parsing and playback needs to be able to deal with this.
- all editor-specific commands and control logic must be unrolled into a plain script. Playback only accepts generic and game-specific commands, and must never read/execute editor-specific commands.
- if possible, viable and sensible, add support for many versions of the STAS file format, game-specific addons and keep backwards-compatibility with previous editor versions to ensure that old files may still be read, and old playback implementations can still be used.

Please add an entry to the table below if editor-specific IDs should be used in a new editor:

Version | Editor | Contact
---|---|---
0x0000 - 0x00ff | [TAS-Editor](https://github.com/MonsterDruide1/TAS-Editor) | `@monsterdruide1` via Discord
0x0100 - 0xfffe | ??? | ???
0xffff - 0xffff | RESERVED | RESERVED

All further versioning may happen within each editor privately. Version details and command structure must not be published or documented anywhere. If additional versions are required, just come back and add a new row later. For WIP editors, `0xffff` may be used, but an actual editor-specific version should be used as fast as possible.
