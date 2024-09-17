> All json here can be generated using the Lithostitched [structure generator](https://lithostitched.vercel.app/worldgen/structure/)!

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
- `spawn_condition`: The spawn condition for the structure. See the structure conditions page for details.