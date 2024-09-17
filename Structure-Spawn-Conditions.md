> All json here can be generated using the Lithostitched [structure generator](https://lithostitched.vercel.app/worldgen/structure/)!

Structures can be given more refined spawning conditions with the `lithostitched:delegating` structure type. Below is the list of available structure conditions.

### `true`

Always passes. No further fields.

### `all_of`

Checks a list of structure conditions. If all pass, this passes.

```json
{
  "type": "lithostitched:all_of",
  "conditions": [
    {
      "type": "lithostitched:true"
    }
  ]
}
```

- `conditions`: The list of conditions to check.

### `any_of`

Checks a list of structure conditions. If any pass, this passes.


```json
{
  "type": "lithostitched:any_of",
  "conditions": [
    {
      "type": "lithostitched:true"
    }
  ]
}
```

- `conditions`: The list of conditions to check.

### `not`

Inverts the supplied condition. If the condition fails, this passes.

```json
{
  "type": "lithostitched:not",
  "condition": {
    "type": "lithostitched:true"
  }
}
```

- `condition`: The structure conditions to invert.

### `offset`

Offsets the block position where the condition is checked.

```json
{
  "type": "lithostitched:offset",
  "condition": {
    "type": "lithostitched:true"
  },
  "offset": [ 50, 0, 0 ]
},
```

- `condition`: The structure conditions to check.
- `offset`: The block pos for the offset, as a list of 3 integers.

### `height_filter`

Checks if the current position is within a certain range.

```json
{
  "type": "lithostitched:height_filter",
  "heightmap": "WORLD_SURFACE_WG",
  "min_inclusive": {
    "absolute": 90
  },
  "max_inclusive": {
    "absolute": 160
  }
}
```

- `heightmap`: The heightmap to check at the given position. If not defined, the current position being checked is used.
- `min_inclusive`: The minimum allowed height as a vertical anchor. Defaults to the bottom of the world.
- `max_inclusive`: The maximum allowed height as a vertical anchor. Defaults to the top of the world.

### `in_biome`

Checks if the current position is in certain biome(s).

```json
{
  "type": "lithostitched:in_biome",
  "biomes": "#minecraft:is_beach"
}
```

- `biomes`: A biome, list of biomes, or biome tag to check.

### `sample_density`

Checks if the result of a density function at the current position falls between certain values.

```json
{
  "type": "lithostitched:sample_density",
  "density_function": "minecraft:overworld/erosion",
  "min_inclusive": -0.2,
  "max_inclusive": 0.3
}
```

- `density_function`: The density function to check.
- `min_inclusive`: The minimum allowed density. If omitted, there is no minimum.
- `max_inclusive`: The maximum allowed density. If omitted, there is no maximum.