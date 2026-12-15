# DXR Play for Windows

DXR Play shows PC games you already own in 3D on a DisplayXR display. It sets a game up so that it
draws a second picture for the other eye, and the DisplayXR runtime shows both. It does not change
the game's own program files, and it removes what it added when you ask it to.

**Download:** [the latest release](../../releases/latest) (`DXRPlaySetup-<version>.exe`).

## What you need

- A spatial display that works with DisplayXR, set up on this PC.
- The DisplayXR runtime. The setup checks for it and offers to install it.
- A 64-bit Windows 11 PC with a graphics card that has room to spare: 3D draws the game twice.
- Games installed through Steam.

## Use it

1. Run the setup and answer **Yes** to the administrator prompt. The setup is signed by Leia, Inc.,
   a founding member of DisplayXR.
2. Open **DXR Play** from the Start menu and choose a game.
3. Choose **Play in 3D**. The first time, this also sets the game up.

Start the game from DXR Play each time. Some games stay flat when started another way.

**Remove** takes 3D out of one game. Uninstalling DXR Play in Windows Settings takes it out of all of
them. Close your games and DXR Play first.

## What to expect

- Few games have a tested profile so far. Others may stay flat, show faults, or not start. If so, choose
  **Remove**.
- The frame rate is lower than in 2D. Lower the game's resolution or render scale if needed.
- **Online games:** DXR Play adds files next to the game. Anti-cheat systems can treat that as
  cheating and ban your account. DXR Play blocks 3D for games where it finds anti-cheat. Leave that
  protection on.

## Source and licenses

The Direct3D libraries in the kit are modified versions of open source projects. The shader compiler is
unmodified. Their source:

| Library | Source | License |
|---|---|---|
| Direct3D 11 | [displayxr-dxvk](https://github.com/DisplayXR/displayxr-dxvk), [displayxr-dxbc-spirv](https://github.com/DisplayXR/displayxr-dxbc-spirv) | zlib, MIT |
| Direct3D 12 | [displayxr-vkd3d-proton](https://github.com/DisplayXR/displayxr-vkd3d-proton), [displayxr-dxil-spirv](https://github.com/DisplayXR/displayxr-dxil-spirv) | LGPL-2.1-or-later, MIT |
| Shader compiler (`dxcompiler.dll`) | [DirectXShaderCompiler](https://github.com/microsoft/DirectXShaderCompiler) v1.10.2611 | University of Illinois/NCSA (LLVM), MIT |

`manifest.json` in the installed folder names the exact commits. DXR Play's own files are under the
Boost Software License 1.0; their source will follow in this repository. All license texts are in
[`licenses/`](licenses/THIRD-PARTY-NOTICES.txt) and in the installed kit.

Please report faults [here](../../issues), not to the upstream projects. Give the Steam app ID, your
graphics card and driver version.

Game, store and engine names belong to their owners. DXR Play is not affiliated with any game
publisher, store or engine maker, and contains no game files.
