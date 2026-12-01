# PlasmaCutterDurability

A Palworld Lua mod that increases the maximum durability of the Plasma Multicutter and can refill it while the tool is equipped.

## What it does

- Raises maximum durability above the vanilla value of `850`.
- Refills current durability on a configurable interval.
- Uses either an absolute maximum or a multiplier.
- Affects only the equipped tool or all supported inventory slots.
- Adds optional diagnostic logging.

## Requirements

- Palworld for PC.
- A Lua mod loader that supports the scripts and Palworld APIs used by the mod.

## Installation

Copy `main.lua` and `config.lua` from the repository's `Scripts/` directory into the mod `Scripts/` directory used by your Lua mod loader. Edit `config.lua` if needed, then restart the game or reload the mod.

The Workshop listing is https://steamcommunity.com/sharedfiles/filedetails/?id=3778065447

## Configuration

Settings are in `Scripts/config.lua`.

| Setting | Default | Purpose |
|---|---:|---|
| `ENABLED` | `true` | Enable or disable the mod |
| `DEBUG` | `false` | Print detailed logs |
| `TOOL_STATIC_ID` | `LaserMiningTool` | Internal static id of the Plasma Multicutter |
| `TARGET_MAX_DURABILITY` | `8500` | Absolute maximum; overrides the multiplier when above `0` |
| `DURABILITY_MULTIPLIER` | `10` | Multiplier used when `TARGET_MAX_DURABILITY` is `0` |
| `VANILLA_MAX_DURABILITY` | `850` | Vanilla maximum used by the multiplier |
| `INFINITE_DURABILITY` | `true` | Keep durability topped up to the maximum |
| `CHECK_INTERVAL_MS` | `2000` | Durability check interval |
| `BOOTSTRAP_DELAY_MS` | `3000` | Delay before the first check |
| `ONLY_EQUIPPED` | `true` | Affect only the equipped tool |

## Compatibility

The mod uses Palworld's internal item and inventory APIs. Game updates that change those APIs may require a mod update. Set `ENABLED = false` to disable its behaviour.

## Development

The repository contains the Lua scripts directly and has no build step. Keep setting names in `Scripts/config.lua` consistent with the values read by `Scripts/main.lua`.

## License

No license file is included in this repository.
