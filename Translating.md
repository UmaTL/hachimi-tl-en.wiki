There are different methods and tools to deal with different parts of the game.

The easiest to use currently is ZokuZoku, but it can no longer edit stories after the big game update.
It also has multiple annoying unsolved bugs and is largely unmaintained.

The UmaTL Legacy tools have some more features, but are less user-friendly to set up and use. It also doesn't support the new UI format, and MDB support is suboptimal. They are currently in the process of being updated to support all parts of the game properly, with new features. No ETA.

Before digging in, it is recommended to read the [translation guide](https://hachimi.noccu.art/docs/translation-guide/welcome.html) to get an idea of the different parts and how Hachimi supports them.


## MDB and UI content
In most cases you should currently still use [ZokuZoku](https://hachimi.noccu.art/docs/translation-guide/using-zokuzoku.html).

## Story content
The recommendation is to use [Legacy UmaTL tools](https://github.com/noccu/umamusu-translate). It is preferred to contribute this content to the Legacy UmaTL repo, rather than the converted files to this hachimi-tl-en one.
Check out how to set them up below!

## Images, textures, some UI parts
These are the most involved to deal with. Use the [toolset](https://github.com/noccu/hachimi-tools/tree/local) to help you deal with them. Basic documentation is included.


## Setting up Legacy UmaTL Editor Tools

1. Install [python 3.13 (64bit)](https://www.python.org/downloads/)
1. Install [git](https://git-scm.com/)
1. Create a folder in which you want umatl to be (`D:\uma-tools\umatl` or something)
1. Open a cmdline in that folder and run:
    ```
    git clone https://github.com/noccu/umamusu-translate.git .
    py -m venv .venv
    .venv\Scripts\activate.bat
    py -m pip install -r src\requirements.txt --find-links=wheels/ --prefer-binary
    py -m pip install -r src\devreq.txt --find-links=wheels/ --prefer-binary
    ```
1. Extract the content of [wheels.zip from releases](https://github.com/UmaTL/hachimi-tl-en/releases/tag/support) into the umatl\wheels folder.
1. If you need a special font for your language, you'll have to replace the one in `src\data` and create a Unity AssetBundle with it to use in-game with Hachimi. Reference existing tl sources.
    - Legacy UmaTL was not made with multilingual tl in mind, so some things might not work quite right. Check on the `replacer.json` and spell check functionality in particular when running into issues.

## Using Legacy UmaTL Editor Tools
⚠️ Always activate the venv (run `.venv\Scripts\activate.bat` in cmdline) before using UmaTL's tools.  
Examples further down.

1. Consult [this doc](https://github.com/noccu/umamusu-translate/blob/master/docs/id-structure.md) or ask/poke around to find the right way to access what you want to translate.
    - Most scripts take the same arguments. `-set x`, `-group x`, etc.
    - You can also use `-sid xx` to provide them all at once.
    - Note the `-t x` arg for types! It defaults to `story`.
1. Run `src\extract.py -sid xxxxxx` to extract the files, if needed.
    - Be careful with your arguments. The script will extract **everything** that matches and can lead to 100s if not 1000s of files being written if you make a mistake.
1. Run: `py src\edit_story.py -sid xxxxxx`.

Use the `to_hachimi.py` script from the [releases](https://github.com/UmaTL/hachimi-tl-en/releases/tag/support) to convert the files to hachimi format to test in game.  
You can also use the import.py script if you prefer, but it is not recommended as it modifies the actual game files.

If you run into issues with any script, you can run it with `-h` to get basic help.

### Examples
- Special Week chara story: `-sid 041001`
- All Maruzensky home interactions: `-t home -id 1004`

### Editor shortcuts
Shortcut | Explanation
---|---
Ctrl+enter/Alt+down | Next block
Alt+Up | Prev block
Ctrl+Alt+down | Next chapter
Ctrl+Alt+Up | Prev chapter
Alt+Right | Copy Japanese text to clipboard
Ctrl+s | Save file
Ctrl+i/b | Italicize/bold selection
Ctrl+Shift+c | Color selection (uses last color, add Alt to select a new color)
(shift+)alt+f | Run block through textprocess.py (shift = remove all line breaks first)
alt+x | Convert code point before cursor to unicode (type code point, hit shortcut)
(shift+)ctrl+del/backspace | Delete word (shift = delete line)
Alt+c | Open/close choices
Ctrl+Alt+c | Open/close colored text list
Ctrl+f | Open search (enter in search box will search)
Tab (in text box) | Switch between text & name box
Ctrl+d | toggle raw<->formatted text
Ctrl+shift+up/down | move line up/down
Ctrl+h | listen to current block (game not needed)