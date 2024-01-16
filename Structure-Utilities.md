# Structure Utilities

a. [Introduction](#introduction)

b. [Structure Types](#structure-types)

c. [Processor Types](#processor-types)

d. [Block Entity Modifier Types](#block-entity-modifier-types)

## Introduction

Lithostitched 1.1 introduces several useful utilities for structures. These include an alternate jigsaw structure type with additional features and several useful structure processors and block entity modifiers.

## Structure Types

Lithostitched adds one new structure type: the *Alternate Jigsaw* structure. Here's an example structure format that uses it:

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
  - `element`: The template pool element that will be guaranteed in the structure. This is in the same format as in template pool files.
  - `acceptable_pools`: Either a single template pool, a list of template pools, or a template pool tag (yes, you can make those) that dictates what template pools can be overridden by the guaranteed element placement.
  - `min_depth`: The minimum depth in the structure that the element can attempt to be placed at.

## Processor Types

🚧 Under Construction!

## Block Entity Modifier Types

🚧 Under Construction!