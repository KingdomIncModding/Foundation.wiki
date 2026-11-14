# Example Projects

The [SDK ZIP](https://github.com/KingdomIncModding/Foundation/releases/download/v0.14.2/Foundation-SDK-v0.14.2-KingdomInc-1.0.14.zip) includes **six example projects**. Run the commands below from its extracted root with .NET SDK 8 or later, and replace `GameRoot` with your own game installation.

Start with **[Framework Consumer](https://github.com/KingdomIncModding/Foundation/wiki/Examples#framework-consumer)** for Foundation-owned game integration. The five earlier projects remain as compatibility examples and can reference native game types. Building an example checks compilation; testing it in a running game is a separate step.

## Framework Consumer

A mod-owned counter node with custom research, saved state, and a Foundation-owned native host. Recommended starting point; no game-assembly or Harmony reference.

**[Browse source](https://github.com/KingdomIncModding/Foundation/tree/v0.14.2/Examples/FrameworkConsumer)** · **[Project file](https://github.com/KingdomIncModding/Foundation/blob/v0.14.2/Examples/FrameworkConsumer/FrameworkConsumer.csproj)**

```powershell
dotnet build Examples/FrameworkConsumer/FrameworkConsumer.csproj -c Release "-p:GameRoot=C:/Games/KingdomInc/"
```

## Technology Nodes

Custom technology tree nodes and research unlocks.

**[Browse source](https://github.com/KingdomIncModding/Foundation/tree/v0.14.2/Examples/ExampleTechNodes)** · **[Project file](https://github.com/KingdomIncModding/Foundation/blob/v0.14.2/Examples/ExampleTechNodes/ExampleTechNodes.csproj)**

```powershell
dotnet build Examples/ExampleTechNodes/ExampleTechNodes.csproj -c Release "-p:GameRoot=C:/Games/KingdomInc/"
```

## Services and Signals

Owned registrations, settings, typed signal sources, workspace events, and saved data.

**[Browse source](https://github.com/KingdomIncModding/Foundation/tree/v0.14.2/Examples/ExampleServices)** · **[Project file](https://github.com/KingdomIncModding/Foundation/blob/v0.14.2/Examples/ExampleServices/ExampleServices.csproj)**

```powershell
dotnet build Examples/ExampleServices/ExampleServices.csproj -c Release "-p:GameRoot=C:/Games/KingdomInc/"
```

## Gameplay

Native-facing game hooks and events.

**[Browse source](https://github.com/KingdomIncModding/Foundation/tree/v0.14.2/Examples/ExampleGameplay)** · **[Project file](https://github.com/KingdomIncModding/Foundation/blob/v0.14.2/Examples/ExampleGameplay/ExampleGameplay.csproj)**

```powershell
dotnet build Examples/ExampleGameplay/ExampleGameplay.csproj -c Release "-p:GameRoot=C:/Games/KingdomInc/"
```

## Core Modules

Core module registration, lifecycle, and a shared counter service.

**[Browse source](https://github.com/KingdomIncModding/Foundation/tree/v0.14.2/Examples/CoreMod)** · **[Project file](https://github.com/KingdomIncModding/Foundation/blob/v0.14.2/Examples/CoreMod/ExampleCoreMod.csproj)**

```powershell
dotnet build Examples/CoreMod/ExampleCoreMod.csproj -c Release "-p:GameRoot=C:/Games/KingdomInc/"
```

## UI Demo

Mod Bar controls and native-themed UI panels.

**[Browse source](https://github.com/KingdomIncModding/Foundation/tree/v0.14.2/Examples/UIDemo)** · **[Project file](https://github.com/KingdomIncModding/Foundation/blob/v0.14.2/Examples/UIDemo/Foundation.UIDemo.csproj)**

```powershell
dotnet build Examples/UIDemo/Foundation.UIDemo.csproj -c Release "-p:GameRoot=C:/Games/KingdomInc/"
```

## Next steps

Use [Getting Started](https://github.com/KingdomIncModding/Foundation/wiki/Getting-Started) for your own plugin and manifest, [Framework Boundary](https://github.com/KingdomIncModding/Foundation/wiki/Framework-Boundary) for native-free contracts, and [Migration](https://github.com/KingdomIncModding/Foundation/wiki/Migration) when updating an existing consumer.
