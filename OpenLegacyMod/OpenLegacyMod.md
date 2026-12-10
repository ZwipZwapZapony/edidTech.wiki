OpenLegacyMod exposes ~251 hidden console commands and ~6391 variables in DOOM (2016)/DOOM VFR, and adds new commands like `Noclip` and `Notarget`.

<a href="../releases/download/openlegacymod-v1.0/dinput8.dll" title="Download"><img src="Download.svg" alt="[Download]" width="104" height="32"/></a>

**Installation:** Download "*dinput8.dll*" from the above button (or from [**[the Releases page]**](../releases?q=OpenLegacyMod)), and place it next to "*DOOMx64.exe*".

On Steam, right-click DOOM (2016) in your Steam library, and choose "*Manage*" > "*Browse local files*". (On GOG GALAXY, right-click DOOM (2016) in your game library, and choose "*Manage installation*" > "*Show folder*".) This will open File Explorer in your DOOM (2016) installation. Place "*dinput8.dll*" here, in the same folder as "*DOOMx64.exe*".\
Example: "*C:\\Program Files (x86)\\Steam\\steamapps\\common\\DOOM\\dinput8.dll*"\
<br/>

---
<br/>

Notable commands/variables include `ai_ScriptCmdEnt`, `g_infiniteAmmo`, `Give`, `God`, `map`, and more. Like [[@emoose's original DoomLegacyMod]](https://www.reddit.com/r/DOOM2016Mods/comments/ahfv2q/), this also adds five new commands that weren't just hidden by default: `InfiniteHealth`, `Noclip`, `NoPlayerDeath`, `NoPlayerKill`, and `Notarget`.

Supports all Steam and GOG builds of DOOM (2016) and DOOM VFR from December, 2016 through 2025. Earlier game builds use Denuvo Anti-Tamper, which breaks OpenLegacyMod.\
<sub>(@emoose's DoomLegacyMod v201901 only supports the 2018 Steam build. [[@brunoanc's v202407 beta edit]](https://github.com/brunoanc/DOOMLegacyMod/releases/latest) only supports the 2024 Steam build. Neither supports DOOM VFR nor the GOG version of DOOM (2016).)</sub>\
<br/>

---
<br/>

<details><summary>$\color{orange}\textsf{[Click to expand build/compile instructions]}$</summary>

🐧 **On Linux:** There's no build system, and only Clang+LLD+MinGW-w64 and MinGW-w64 have been tested. OpenLegacyMod must be cross-compiled targeting Windows x86-64.\
In a terminal, either run "*OpenLegacyMod/Build.sh*", or run these commands (MinGW-w64):
```sh
cd OpenLegacyMod
mkdir ./Build/
x86_64-mingw32-w64-windres ./Source/VersionInfo.rc ./Build/VersionInfo.o
x86_64-w64-mingw32-g++ -flto -o ./Build/dinput8.dll -Os -s -shared -std=c++23 -Wall -Wextra -Xlinker --no-insert-timestamp ./Source/*.cpp ./Build/VersionInfo.o -lole32 -luuid
mv ./Build/dinput8.dll ~/.steam/steam/steamapps/common/DOOM/dinput8.dll
```
Add `-D OPENLEGACYMOD_DEBUG` to the `x86_64-mingw32-w64-g++` command to make a build with debug pop-ups.\
<br/>

🪟 **On Windows:** There's no build system, and only Clang+MSVC and MSVC have been tested.\
In an x64 Native Tools Command Prompt for VS, either run "*OpenLegacyMod/Build (Windows).bat*", or run these commands (MSVC):
```bat
CD OpenLegacyMod
MKDIR .\Build\
rc /fo .\Build\VersionInfo.res .\Source\VersionInfo.rc
cl /Fe: .\Build\dinput8.dll /GL /LD /O1 /std:c++23 /W4 .\Source\*.cpp .\Build\VersionInfo.res Ole32.Lib OneCore.Lib Uuid.Lib /link /Brepro /IGNORE:4104 /NOEXP /NOIMPLIB
MOVE .\Build\dinput8.dll "C:\Program Files (x86)\Steam\steamapps\common\DOOM\dinput8.dll"
```
Add `/D OPENLEGACYMOD_DEBUG` to the `cl` command (before `/link`) to make a build with debug pop-ups.\
<br/>

**On GitHub:** Push a commit that modifies the "*OpenLegacyMod*" folder to trigger [**[an automated workflow]**](../actions).\
<br/>

On all platforms, building OpenLegacyMod is allowed to make demons fly out of your nose<sup><abbr title="OpenLegacyMod relies on undefined behaviour;&#10;technically, a compiler update is allowed to break it at any time">(?)</abbr></sup>.
<hr/></details>
<br/>

Special thanks to @emoose and @brunoanc for inspiration. Even though OpenLegacyMod's internals aren't directly based on DoomLegacyMod, OpenLegacyMod wouldn't exist without it.
