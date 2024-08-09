# Structure Utilities

a. [Introduction](#introduction)

b. [Structure Types](#structure-types)

c. [Structure Conditions](#structure-conditions)

d. [Pool Element Types](#pool-element-types)

e. [Pool Alias Types](#pool-alias-types)

f. [Processor Types](#processor-types)

g. [Block Entity Modifier Types](#block-entity-modifier-types)

## Introduction

Lithostitched introduces several useful utilities for structures. These include an alternate jigsaw structure type with additional features and several useful structure processors and block entity modifiers.

## Structure Types

Lithostitched adds two new structure types.

### `jigsaw`

Lithostitched introduces an alternative jigsaw structure type. It's more optimized than vanilla, specifically when the `weight` values for elements in a template pool are high. In vanilla each element can get tested up to `weight` times to see if it can be placed, while the Lithostitched implementation will only run the test once.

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
  "use_expansion_hack": false
}
```

It's very similar to the vanilla jigsaw structure, with the only notable change being that the `size` field is an integer provider. You can still put in values directly such as `"size": 7`, but you can also put in different integer providers to have varying max depths per structure.

### Delegating

> ⚠️ Only present in 1.21!

Lithostitched introduces a system for more refined spawning conditions for structures. To use these, you'll need to use the `lithostitched:delegating` structure type.

```json
{
  "type": "lithostitched:delegating",
  "delegate": {
    "type": "minecraft:jungle_temple",
    "biomes": "#minecraft:has_structure/jungle_temple",
    "step": "surface_structures",
    "spawn_overrides": {}
  },
  "spawn_condition": {
    "type": "lithostitched:sample_density",
    "density_function": "minecraft:overworld/erosion",
    "min_inclusive": 0.225,
    "max_inclusive": 0.425
  }
}
```

- `delegate`: The delegate structure. Can either be an inlined structure or a reference to a structure json file.
- `spawn_condition`: The spawn condition for the structure. See below for details.

## Structure Conditions

> ⚠️ Only present in 1.21!

Structures can be given more refined spawning conditions with the [Delegating](#delegating) structure type. Below is the list of available structure conditions.

### `true`

Always passes. No further fields.

### `all_of`

Checks a list of structure conditions. If all pass, this passes.

- `conditions`: The list of conditions to check.

### `any_of`

Checks a list of structure conditions. If any pass, this passes.

- `conditions`: The list of conditions to check.

### `not`

Inverts the supplied condition. If the condition fails, this passes.

- `condition`: The structure conditions to invert.

### `offset`

Offsets the block position where the condition is checked.

- `condition`: The structure conditions to check.
- `offset`: The block pos for the offset, as a list of 3 ints.

### `height_filter`

Checks if the current position is within a certain range.

- `min_inclusive`: The minimum allowed height as a vertical anchor. Defaults to the bottom of the world.
- `max_inclusive`: The maximum allowed height as a vertical anchor. Defaults to the top of the world.

### `in_biome`

Checks if the current position is in certain biome(s).

- `biomes`: A biome, list of biomes, or biome tag to check.

### `sample_density`

Checks if the result of a density function at the current position falls between certain values.

- `density_function`: The density function to check.
- `min_inclusive`: The minimum allowed density. If omitted, there is no minimum.
- `max_inclusive`: The maximum allowed density. If omitted, there is no maximum.

### 

## Pool Element Types

Lithostitched adds two new pool element types that can only be used with the `lithostitched:jigsaw` structure type.

### `limited`

The `limited` pool element type limits the amount of times a given pool element can be placed in a structure.

```json
{
  "element_type": "lithostitched:limited",
  "delegate": {
    "element_type": "minecraft:single_pool_element",
    "projection": "rigid",
    "location": "example:dungeon/rare_room",
    "processors": "minecraft:empty"
  },
  "limit": 2
}
```

- `delegate`: The pool element that will actually be placed in the world. It cannot be another custom Lithostitched pool element type.
- `limit`: The maximum number of times the element can generate in each instance of a structure. The piece can generate less times than the `limit`, but it won't go over it.

### `guaranteed`

The `guaranteed` pool element type forces a certain number of a pool element to generate in each instance of a structure.

```json
{
  "element_type": "lithostitched:guaranteed",
  "delegate": {
    "element_type": "minecraft:single_pool_element",
    "projection": "rigid",
    "location": "example:dungeon/boss_room",
    "processors": "minecraft:empty"
  },
  "count": 1,
  "min_depth": 4
}
```

- `delegate`: The pool element that will actually be placed in the world. It cannot be another custom Lithostitched pool element type.
- `count`: The number of times the element will generate in each instance of a structure. 
- `min_depth`: The minimum depth in the structure that the element can be placed in. This can be used to ensure that a guaranteed piece doesn't generate too close to the starting piece.

## Pool Alias Types

Lithostitched adds a single new pool alias type: `apply_with_chance`. The `apply_with_chance` pool alias type applies given pool aliases if a random chance is met.

```json
{
  "type": "lithostitched:apply_with_chance",
  "chance": 0.75,
  "pool_aliases": [
    {
      "type": "minecraft:direct",
      "alias": "minecraft:trial_chambers/spawner/contents/ranged",
      "target": "minecraft:trial_chambers/spawner/ranged/stray"
    }
  ]
}
```

- `chance`: The chance to apply the pool aliases per instance of the structure. Float between 0.0 and 1.0 (inclusive).
- `pool_alias`: The list of pool aliases to apply.


## Processor Types

Lithostitched adds three new structure processor types.

### `reference`

The `reference` processor type applies processor list(s) from other files to the structure piece.

```json
{
  "processor_type": "lithostitched:reference",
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
  "mode": "per_block",
  "processor_lists": [
    {
      "weight": 3,
      "data": "example:some_other_processor_a"
    },
    {
      "weight": 5,
      "data": "example:some_other_processor_b"
    }
  ]
}
```

- `mode`: Determines the mode of the randomness. `per_piece` will choose a processor list to apply to each instance of a piece, while `per_block` will choose a processor list to apply to each block in each piece.
- `processor_lists`: A weighted list of processor lists. Only one processor list from the list will be applied.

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

> ⚠️ Removed in 1.21! Use the `reference` processor type and load conditions to get the same functionality.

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