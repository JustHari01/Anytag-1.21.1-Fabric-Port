# Anytag (UNOFFICIAL) â€” Fabric 1.21.1

An unofficial Fabric package of [Anytag](https://modrinth.com/datapack/anytag) by Blatko1 for Minecraft Java 1.21.1. It is based on the upstream 1.20.5â€“1.21 datapack and is not endorsed by its author.

## Features

Craft an Anytag from a name tag and a sign. Rename it in an anvil and use it on a block to place floating text. Right-click the text to recover the Anytag, or left-click to recover a name tag.

## Installation

Install Java 21, Fabric Loader 0.16.14 or newer, and Fabric API for Minecraft 1.21.1. Place the release JAR in the mods folder. Install it on the server and clients for multiplayer. The optional resource pack in `optional-resource-pack` provides the custom item appearance. Copy that folder into the client's resourcepacks folder and enable it. It overrides the vanilla firework rocket model and may conflict with other resource packs that modify that model.

## Build and testing

Run `gradlew.bat build` on Windows with Java 21. The JAR is written to `build/libs`. A dedicated Fabric 1.21.1 server loaded the pack and its recipe and passed synthetic label placement and recovery checks. An automated survival player placed a named label and verified right-click recovery and left-click recovery of the name tag. Visual client rendering remains unverified.

## Credits and license

- Original author and source [Blatko1/anytag](https://github.com/Blatko1/anytag), commit `313653d7a68fbf39f50f48432899030b826d86ca`.
- Original project [CurseForge](https://www.curseforge.com/minecraft/mc-mods/anytag) and [Modrinth](https://modrinth.com/datapack/anytag).
- MIT license. The original copyright notice is included in LICENSE.

AI tools assisted with adapting the packaging, data formats, tests and documentation for this port.
