# Downloads and Installation

This wiki documents **Foundation 0.14.2 for Kingdom Inc 1.0.14**, Windows Mono, using **BepInEx 5**. Install a runtime that matches the SDK used to build your mod.

| Package | Use it for | Download |
| --- | --- | --- |
| **Foundation runtime** | Running Foundation and mods that depend on it | [Runtime ZIP](https://github.com/KingdomIncModding/Foundation/releases/download/v0.14.2/Foundation-v0.14.2-KingdomInc-1.0.14.zip) |
| **Foundation SDK** | Developing mods with the matching library, IntelliSense documentation, guides, and examples | [SDK ZIP](https://github.com/KingdomIncModding/Foundation/releases/download/v0.14.2/Foundation-SDK-v0.14.2-KingdomInc-1.0.14.zip) |

[View the release and checksums](https://github.com/KingdomIncModding/Foundation/releases/tag/v0.14.2) · [Nexus Mods](https://www.nexusmods.com/kingdominc/mods/18)

## Install the runtime

1. Install the required [BepInEx 5 Windows x64 Mono package](https://github.com/BepInEx/BepInEx/releases/tag/v5.4.23.6).
2. Close Kingdom Inc.
3. Extract the runtime player ZIP into the game directory. Confirm `BepInEx/plugins/Foundation/Foundation.dll` exists.
4. Launch the game, then follow each consumer mod's own requirements and installation guide.

Foundation uses one unified `Foundation.dll`; a separate `Foundation.Machines.dll` is not required. Back up your kingdoms before changing versions or removing mods that supply saved content.

## Set up the SDK

Extract the SDK into a development folder. It contains:

```text
README.md
lib/
  Foundation.dll
  Foundation.xml
Docs/
Examples/
```

Install the runtime separately in the game. The SDK is a development download and does not install BepInEx, Unity, or game assemblies.

Use **.NET SDK 8 or later** and target `netstandard2.1`. Reference the SDK's `lib/Foundation.dll`, and take BepInEx and Unity dependencies from your own installed game. Declare `[BepInDependency("urakka.kingdominc.foundation")]` in your plugin and set a minimum version when your mod uses newer APIs.

## Build your first example

From the extracted SDK root, point `GameRoot` to your own installation:

```powershell
dotnet build Examples/FrameworkConsumer/FrameworkConsumer.csproj -c Release "-p:GameRoot=C:/Games/KingdomInc/"
```

The trailing slash in `GameRoot` is intentional. Framework Consumer uses Foundation's native-free contracts. The five earlier examples demonstrate compatibility APIs; see [Example Projects](https://github.com/KingdomIncModding/Foundation/wiki/Examples) for the full list.

For your own mod, follow [Getting Started](https://github.com/KingdomIncModding/Foundation/wiki/Getting-Started) and place the built plugin and its `mod.json` together under `BepInEx/plugins/{ModName}/`. Do not distribute game-provided DLLs or copyrighted game assets with your mod.

## Verify the SDK download

The published SDK archive has SHA-256:

```text
0fe055e8e05075ce8cd3fc71108d820765f6ddff32cac59a3b5fb801a143ce54
```

Compare your downloaded ZIP with the [published checksum](https://github.com/KingdomIncModding/Foundation/releases/download/v0.14.2/Foundation-SDK-v0.14.2-KingdomInc-1.0.14.zip.sha256), for example with PowerShell's `Get-FileHash -Algorithm SHA256`.
