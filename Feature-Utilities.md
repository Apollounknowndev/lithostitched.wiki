# Feature Utilities

a. [Introduction](#introduction)

b. [Configured Feature Types](#configured-feature-types)

## Introduction

Lithostitched introduces a handful of useful utilities for features. Currently, it includes two feature types which are more configurable versions of existing vanilla feature types.

## Configured Feature Types

Lithostitched adds two new configured feature types. All fields in both feature types are optional, and if unset will be their vanilla equivalents. This means you can have a configured feature like this which is the vanilla dungeon with a maximum of 3 chests instead of 2:
```json
{
  "type": "lithostitched:dungeon",
  "config": {
    "max_chests": 3
  }
}
```

### `dungeon`

The `dungeon` feature type is a more configurable version of the `minecraft:monster_room` feature type.

```json
{
  "type": "lithostitched:dungeon",
  "config": {
    "min_openings": 0,
    "max_openings": 8,
    "radius": {
      "type": "minecraft:uniform",
      "min_inclusive": 2,
      "max_inclusive": 4
    },
    "max_chests": 3,
    "spawner_entity": [
      {
        "data": "minecraft:creeper",
        "weight": 3
      },
      {
        "data": "minecraft:cave_spider",
        "weight": 1
      }
    ],
    "floor_provider": {
      "type": "minecraft:simple_state_provider",
      "state": {
        "Name": "minecraft:mossy_cobblestone"
      }
    },
    "wall_provider": {
      "type": "minecraft:simple_state_provider",
      "state": {
        "Name": "minecraft:cobblestone"
      }
    },
    "dungeon_invalid_blocks": "#minecraft:features_cannot_replace",
    "loot_table": "minecraft:chests/abandoned_mineshaft"
  }
}
```

- `min_openings`: The minimum number of openings in the walls of the dungeon. Defaults to 1.
- `max_openings`: The maximum number of openings in the walls of the dungeon. Defaults to 5.
- `radius`: The radius of the interior on each axis. Defaults to a uniform int provider between 2 and 3.
- `max_chests`: The maximum number of chest placements. Defaults to 2.
- `spawner_entity`: A weighted list of entities that can be in the spawner. Defaults to the vanilla spawner mob chances (50% zombie, 25% skeleton, 25% spider)
- `floor_provider`: The block state provider for the floor of the dungeon. Defaults to the vanilla dungeon floor (75% mossy cobblestone, 25% cobblestone)
- `wall_provider`: The block state provider for the walls of the dungeon. Defaults to just cobblestone.
- `dungeon_invalid_blocks`: The block tag for the blocks that the dungeon cannot override. Defaults to `#minecraft:features_cannot_replace`.
- `loot_table`: The loot table for the chests to use. Defaults to `minecraft:chests/simple_dungeon`.

### `well`

The `well` feature type is a more configurable version of the `minecraft:desert_well` feature type.

```json
{
  "type": "lithostitched:well",
  "config": {
    "standard_provider": {
      "type": "minecraft:simple_state_provider",
      "state": {
        "Name": "minecraft:red_sandstone"
      }
    },
    "slab_provider": {
      "type": "minecraft:simple_state_provider",
      "state": {
        "Name": "minecraft:red_sandstone_slab"
      }
    },
    "fluid_provider": {
      "type": "minecraft:simple_state_provider",
      "state": {
        "Name": "minecraft:water"
      }
    },
    "ground_provider": {
      "type": "minecraft:simple_state_provider",
      "state": {
        "Name": "minecraft:gravel"
      }
    },
    "suspicious_provider": {
      "type": "minecraft:simple_state_provider",
      "state": {
        "Name": "minecraft:suspicious_gravel"
      }
    },
    "suspicious_block_placements": 1,
    "suspicious_loot_table": "minecraft:archaeology/trail_ruins_rare"
  }
}
```

- `standard_provider`: The block state provider for most of the well. Defaults to just sandstone.
- `slab_provider`: The block state provider for slabs in the well. Defaults to just sandstone slabs.
- `fluid_provider`: The block state provider for the fluid in the well. Defaults to just water.
- `ground_provider`: The block state provider for the ground under the fluid in the well. Defaults to just sand.
- `suspicious_provider`: The block state provider for most of the well. Defaults to just suspicious sand.
- `suspicious_block_placements`: The number of suspicious blocks to place *per layer*. Defaults to a constant int provider of 1. The min/max allowed values are 0 and 4 respectively.
- `suspicious_loot_table`: The loot table for the suspicious blocks to use. Defaults to `minecraft:archaeology/desert_well`.