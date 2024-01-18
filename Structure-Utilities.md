# Structure Utilities

a. [Introduction](#introduction)

b. [Structure Types](#structure-types)

c. [Processor Types](#processor-types)

d. [Block Entity Modifier Types](#block-entity-modifier-types)

## Introduction

Lithostitched 1.1 introduces several useful utilities for structures. These include an alternate jigsaw structure type with additional features and several useful structure processors and block entity modifiers.

## Structure Types

Lithostitched adds one new structure type: the *Alternate Jigsaw* structure. It's more optimized than vanilla, specifically when the `weight` values for elements in a template pool are high. In vanilla each element can get tested up to `weight` times to see if it can be placed, while the Lithostitched implementation will only run the test once.

Here's an example structure format that uses it:

```json
{
  "type": "lithostitched:jigsaw",
  "biomes": "#minecraft:is_overworld",
  "step": "underground_structures",
  "spawn_overrides": {},
  "terrain_adaptation": "bury",
  "start_pool": "example:custom_dungeon/start",
  "size": {
    "type": "minecraft:uniform",
    "value": {
      "min_inclusive": 8,
      "max_inclusive": 12
    }
  },
  "start_height": {
    "absolute": -70
  },
  "project_start_to_heightmap": "WORLD_SURFACE_WG",
  "max_distance_from_center": 116,
  "use_expansion_hack": false,
  "guaranteed_elements": [
    {
      "predicate": {
        "type": "lithostitched:true"
      },
      "element": {
        "element_type": "minecraft:single_pool_element",
        "projection": "rigid",
        "location": "example:custom_dungeon/boss_a",
        "processors": "minecraft:empty"
      },
      "acceptable_pools": "example:custom_dungeon/rooms",
      "min_depth": 6
    }
  ]
}
```

It's similar to the vanilla jigsaw structure with a few changes:

- The type for the structure is `lithostitched:jigsaw`, not `minecraft:jigsaw`

- The `size` field is an integer provider. You can still put in values directly such as `"size": 7`, but you can also put in different integer providers to have varying max depths per structure.

- There's a new `guaranteed_elements` field, holding a list of elements that will have their generation guaranteed in the structure. The format for a guaranteed element is as follows:
  - `predicate`: A [modifier predicate](https://github.com/Apollounknowndev/lithostitched/wiki/Worldgen-Modifiers#modifier-predicates) that must pass for the guaranteed element to be added to the structure.
  - `element`: The template pool element that will be guaranteed in the structure. This is in the same format as in template pool files.
  - `acceptable_pools`: Either a single template pool, a list of template pools, or a template pool tag (yes, you can make those) that dictates what template pools can be overridden by the guaranteed element placement.
  - `min_depth`: The minimum depth in the structure that the element can attempt to be placed at.

## Processor Types

Lithostitched adds three new structure processor types.

### `reference`

The `reference` processor type applies processor list(s) from other files to the structure piece.

```json
{
  "processor_type": "lithostitched:apply_random",
  "processor_lists": [
    "example:some_other_processor_a",
    "example:some_other_processor_b"
  ]
}
```

- `processor_lists`: Either a single processor list, a list of processor lists, or a processor list tag (yes, you can make those) that dictates what processor lists are applied. These are run in order.

### `apply_random`

The `apply_random` processor type applies one processor list at random from a list.

```json
{
  "processor_type": "lithostitched:apply_random",
  "processor_lists": [
    "example:some_other_processor_a",
    "example:some_other_processor_b"
  ]
}
```

- `processor_lists`: Either a single processor list, a list of processor lists, or a processor list tag (yes, you can make those) that dictates what processor lists can be used. Each entry has an equal chance of being selected.

### `block_swap`

The `block_swap` processor type swaps blocks out for other blocks directly, copying over block states when possible.

```json
{
  "processor_type": "lithostitched:block_swap",
  "blocks": {
    "minecraft:stone_bricks": "minecraft:deepslate_bricks",
    "minecraft:stone_brick_slab": "minecraft:deepslate_brick_slab",
    "minecraft:stone_brick_stair": "minecraft:deepslate_brick_stair",
    "minecraft:stone_brick_wall": "minecraft:deepslate_brick_wall"
  }
}
```

- `blocks`: A map of block ids to block ids to determine which blocks get swapped with what other blocks. In the above example, all stone bricks (plus the slab/stair/wall variants) are replaced by their deepslate equivalents with their block states copied over.

### `condition`

The `condition` processor type applies a processor if a modifier predicate is met.

```json
{
  "processor_type": "lithostitched:condition",
  "predicate": {
    "type": "lithostitched:mod_loaded",
    "mod_id": "terralith"
  },
  "processor": {
    "processor_type": "minecraft:protected_blocks",
    "value": "#minecraft:features_cannot_replace"
  }
}
```

- `predicate`: The [modifier predicate](https://github.com/Apollounknowndev/lithostitched/wiki/Worldgen-Modifiers#modifier-predicates) that must pass for the processor to be ran.
- `processor`: The processor to apply if the predicate is met. 


## Block Entity Modifier Types

Lithostitched adds two new block entity modifier types.

### `apply_all`

The `apply_all` block entity modifier type applies all of the inputted block entity modifiers in order.

```json
{
  "type": "lithostitched:apply_all",
  "modifiers": [
    {
      "type": "minecraft:append_loot",
      "loot_table": "minecraft:archaeology/desert_pyramid"
    },
    {
      "type": "minecraft:passthrough"
    }
  ]
}
```

- `modifiers`: The list of modifiers to apply.

### `apply_random`

The `apply_random` block entity modifier type applies a random block entity modifiers from a weighted list.

```json
{
  "type": "lithostitched:apply_random",
  "modifiers": [
    {
      "weight": 2,
      "data": {
        "type": "minecraft:append_loot",
        "loot_table": "minecraft:archaeology/desert_pyramid"
      }
    },
    {
      "weight": 1,
      "data": {
        "type": "minecraft:append_loot",
        "loot_table": "minecraft:archaeology/desert_well"
      }
    }
  ]
}
```

- `modifiers`: A weighted list of modifiers to apply. Only one modifier from the list will be applied.