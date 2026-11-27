# FixGame

**Author:** mentflashka  
**Based on:** Game Manager by GoldKingZ, adapted as a standalone plugin.

## Requirements
- CounterStrikeSharp
- .NET 10 SDK/runtime to build

## Installation
1. Build `FixGame.csproj` in Release configuration.
2. Copy `FixGame.dll` and the `lang` folder into `addons/counterstrikesharp/plugins/FixGame/`.
3. Start or reload the server plugin. Configuration and data files are generated in the module directory.

## Standalone behavior
FixGame does not reference, load, or require ClientPrefs. Player-specific toggle preferences and the Cookies/MySQL persistence settings that belonged to ClientPrefs have been removed.

AimPunch and Custom Mute Sounds are server-wide options: `0` disables the feature and `1` enables it for everyone. The original default attacker/victim sound-event hashes are combined into the global lists. Other independent Game Manager functionality and its configuration are retained.

## Build
```bash
dotnet build FixGame.csproj -c Release
```
