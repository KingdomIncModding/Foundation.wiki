# Foundation SDK

**Foundation 0.14.2 · Kingdom Inc 1.0.14 · BepInEx 5 · C# / netstandard2.1**

Foundation is the shared framework behind the KingdomIncModding collection. It connects mods to Kingdom Inc's native systems and supplies common tools for research, machines, logistics, interfaces, events, and saved data. Your mod owns its features; Foundation owns the native integration.

**[Download the runtime and SDK](https://github.com/KingdomIncModding/Foundation/wiki/Downloads) · [Getting Started](https://github.com/KingdomIncModding/Foundation/wiki/Getting-Started) · [API Reference](https://github.com/KingdomIncModding/Foundation/wiki/API-Reference) · [Example Projects](https://github.com/KingdomIncModding/Foundation/wiki/Examples)**

## Start building

1. [Install the matching runtime and extract the SDK](https://github.com/KingdomIncModding/Foundation/wiki/Downloads). The runtime goes in your game; the SDK belongs in your development folder.
2. Read [Getting Started](https://github.com/KingdomIncModding/Foundation/wiki/Getting-Started) for the project structure, plugin setup, and manifest.
3. Read the [framework boundary](https://github.com/KingdomIncModding/Foundation/wiki/Framework-Boundary) and start with [Framework Consumer](https://github.com/KingdomIncModding/Foundation/wiki/Examples#framework-consumer) for a mod without a direct game-assembly or Harmony dependency.
4. Explore the systems below and keep your registrations scoped to a stable mod ID.

## Explore the framework

| Area | Guides |
| --- | --- |
| **SDK setup** | [SDK Overview](https://github.com/KingdomIncModding/Foundation/wiki/SDK-Overview) · [Downloads and Installation](https://github.com/KingdomIncModding/Foundation/wiki/Downloads) · [Getting Started](https://github.com/KingdomIncModding/Foundation/wiki/Getting-Started) |
| **Architecture and lifecycle** | [Framework Boundary](https://github.com/KingdomIncModding/Foundation/wiki/Framework-Boundary) · [Core Framework](https://github.com/KingdomIncModding/Foundation/wiki/Core-Framework) |
| **Native game systems** | [Game API](https://github.com/KingdomIncModding/Foundation/wiki/Game-API) · [Machines](https://github.com/KingdomIncModding/Foundation/wiki/Machines) · [Logistics](https://github.com/KingdomIncModding/Foundation/wiki/Logistics) · [Gameplay](https://github.com/KingdomIncModding/Foundation/wiki/Gameplay) |
| **Interfaces and controls** | [UI](https://github.com/KingdomIncModding/Foundation/wiki/UI) · [Options Tabs](https://github.com/KingdomIncModding/Foundation/wiki/Options-Tabs) |
| **Content and communication** | [Content and Persistence](https://github.com/KingdomIncModding/Foundation/wiki/Content-And-Persistence) · [Signals](https://github.com/KingdomIncModding/Foundation/wiki/Signals) |
| **Reference and upgrades** | [API Reference](https://github.com/KingdomIncModding/Foundation/wiki/API-Reference) · [Migration](https://github.com/KingdomIncModding/Foundation/wiki/Migration) · [Documentation Index](https://github.com/KingdomIncModding/Foundation/wiki/Documentation-Index) |
| **Working examples** | [Six packaged example projects](https://github.com/KingdomIncModding/Foundation/wiki/Examples) |

## Which API should I use?

- **New mods:** use Foundation-owned contracts described in [Framework Boundary](https://github.com/KingdomIncModding/Foundation/wiki/Framework-Boundary), with `FoundationApi.ForMod(modId)` for owned registrations.
- **Existing mods:** the native-facing APIs remain available for compatibility. Review [Migration](https://github.com/KingdomIncModding/Foundation/wiki/Migration) before changing dependencies or game versions.
- **Exact signatures:** use the SDK's `lib/Foundation.xml` IntelliSense documentation and the [matching source](https://github.com/KingdomIncModding/Foundation/tree/v0.14.2/src/Foundation).

## Version scope

The guides here come from the published **Foundation SDK 0.14.2 for Kingdom Inc 1.0.14**. Version numbers inside individual guides can identify when an API was introduced. The [Migration guide](https://github.com/KingdomIncModding/Foundation/wiki/Migration) records compatibility adapters and planned removals.

[Release downloads](https://github.com/KingdomIncModding/Foundation/releases/tag/v0.14.2) · [Foundation source](https://github.com/KingdomIncModding/Foundation) · [KingdomIncModding](https://github.com/KingdomIncModding)
