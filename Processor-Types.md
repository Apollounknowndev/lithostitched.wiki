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
    "minecraft:stone_brick_stairs": "minecraft:deepslate_brick_stairs",
    "minecraft:stone_brick_wall": "minecraft:deepslate_brick_wall"
  }
}
```

- `blocks`: A map of block ids to block ids to determine which blocks get swapped with what other blocks. In the above example, all stone bricks (plus the slab/stair/wall variants) are replaced by their deepslate equivalents with their block states copied over.