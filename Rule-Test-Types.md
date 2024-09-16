### `matching_blocks`

The `matching_blocks` rule test type consolidates the functionality of all other rule test types (except `always_true`) into a single rule with additional functionality.

```json
{
  "predicate_type": "lithostitched:matching_blocks",
  "blocks": "#minecraft:wooden_fences",
  "properties": {
    "east": "false"
  },
  "chance": 0.5
}
```

- `blocks`: A block, list of blocks, or block tag to check.
- `properties`: A map of block properties to check. Defaults to an empty object.
- `chance`: The chance the test passes, as a float between 0.0 and 1.0. Defaults to 1.0, always passing.