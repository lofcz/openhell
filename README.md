# OpenHell

OpenHell runs [Hades II](https://www.supergiantgames.com/games/hades-ii/) natively on Windows, Linux and macOS using the game files you already own.

[Browse releases](https://github.com/lofcz/openhell/releases) · [Report a problem](https://github.com/lofcz/openhell/issues)

## Choose a download

| Platform | File | Getting started |
| --- | --- | --- |
| Windows x64 | `OpenHell-Windows-x86_64.zip` | Put `openhell.exe` in the game’s `Ship` folder alongside `Hades2.exe`. |
| Linux x86-64 | `OpenHell-Linux-x86_64.tar.gz` | Extract into a separate directory. Keep `lib/` beside `openhell`. Use the Windows game data and a Vulkan 1.3 driver. |
| macOS on Apple silicon | `OpenHell-macOS-arm64.zip` | Extract `OpenHell.app` and keep the original `Hades II.app` installed. The build is ad hoc signed and has no Apple notarization. |

Read `README.txt` in the archive for dependencies, installation paths and launch options. Back up your saves before testing a prerelease.

This repository hosts releases and verification information. The engine source is private. The separate `OpenHell-Decoder-Source.tar.gz` contains the FFmpeg decoder, patches, build instructions and license for the replaceable video libraries on Linux and macOS.

## Legal disclaimer

OpenHell is an independent fan project focused on preservation and interoperability. Supergiant Games has no affiliation with OpenHell and has neither sponsored nor endorsed it.

You must own a supported copy of [Hades II](https://www.supergiantgames.com/games/hades-ii/). OpenHell reads the art, music, dialogue, scripts and other game data from your installation. The releases exclude those assets and the original game executable. Please keep game files out of bug reports.

Hades II, its characters, artwork and trademarks belong to their respective rights holders. We use the game’s name to identify the compatible title. Downloading OpenHell grants no rights to copy or redistribute the game.
