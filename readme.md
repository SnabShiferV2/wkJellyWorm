# wkJellyWorm
_ProjectX clone for Worms Armageddon 3.8.1_

This module hooks into most gameplay classes and exposes their functionality and internal structure to LUA scripts. It enables player to alter gameplay physics, object behaviour and add custom weapons. This repository contains the original files from Nizikawa. Updates are released by SnabShiferV2, via the link at the bottom.

### Features:
- Hooked all CTask and CGameTask classes - both member variables and virtual table methods
- Basic LUA scripting
- Support for adding more weapons to the game
- An experimental OpenGL renderer (unfinished)
- Basic support for online play

## Usage:
Host a LAN lobby and type: /enable test 
This will enable a test package with custom airstrike weapons. Type /help for more commands.

## Building:
Use cmake Release or RelWithDebInfo build types with MSVC compiler. Debug build types will not work due to custom calling conventions in some hooked functions.

## Link
https://github.com/SnabShiferV2/wkJellyWorm
The repository above is a fork of the original, with SnabShiferV2 continually releasing updates.
