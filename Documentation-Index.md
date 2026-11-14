# Foundation Documentation

Foundation is the shared C# modding framework for Kingdom Inc. It exposes native game features and gives mods common tools for custom content, UI, signals, services, asset loading, and saved data.

**Start with [Getting Started](https://github.com/KingdomIncModding/Foundation/wiki/Getting-Started) to learn the standardized mod structure and `mod.json` specification.**

| Guide | Topic |
| --- | --- |
| [Getting Started](https://github.com/KingdomIncModding/Foundation/wiki/Getting-Started) | Standardized mod structure, `mod.json` configuration, and plugin basics |
| [API Reference](https://github.com/KingdomIncModding/Foundation/wiki/API-Reference) | Public services, `FoundationModContext`, and metadata APIs |
| [Core Framework](https://github.com/KingdomIncModding/Foundation/wiki/Core-Framework) | Module lifecycle and inter-mod services |
| [Game API](https://github.com/KingdomIncModding/Foundation/wiki/Game-API) | Access to the original game's systems |
| [Machines](https://github.com/KingdomIncModding/Foundation/wiki/Machines) | Native machine state and operations |
| [Logistics](https://github.com/KingdomIncModding/Foundation/wiki/Logistics) | Pipes, ports and real item flow |
| [UI](https://github.com/KingdomIncModding/Foundation/wiki/UI) | Mod settings, panels and HUD controls |
| [Signals](https://github.com/KingdomIncModding/Foundation/wiki/Signals) | Typed properties and bindings |
| [Content and Persistence](https://github.com/KingdomIncModding/Foundation/wiki/Content-And-Persistence) | Custom definitions and mod-owned saves |
| [Migration](https://github.com/KingdomIncModding/Foundation/wiki/Migration) | Updating existing Foundation mods |

The implementation lives in [src/Foundation on GitHub](https://github.com/KingdomIncModding/Foundation/tree/v0.14.2/src/Foundation). Consumer mod projects are in [Examples](https://github.com/KingdomIncModding/Foundation/wiki/Examples).

**The game remains authoritative.** Foundation does not recreate the simulation of machines, crafting, research, combat or item transportation.
