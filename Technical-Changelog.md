## 1.3.4

Mod Changes

- Added the ability to customize shipwreck wood types using a processor list tag.

Non-Mod Changes

- Updated the wiki with a new Guides section for guides on features like custom shipwreck palettes and custom trial chambers mobs.

## 1.3.3 (1.20.1 only)

Mod Changes

- Fixed modifier predicates. If a modifier predicate doesn't pass, the entire modifier won't be registered.
- Massive internal refactoring to `Modifier` to align it with the 1.21 version.

## 1.3.1b (1.20.1 only)

Mod Changes

- Fixed the `delegating` structure type not working.

Non-Mod Changes

- Updated the Lithostitched generator site to enforce inlining a delegate structure in the `delegating` structure type, as references weren't allowed.

## 1.3.1a

Mod Changes

- Added a `dimension` field to the `wrap_noise_router` modifier type, being an id for a dimension. The dimension referenced doesn't have to exist.

## 1.3.1

Mod Changes

- Added the `wrap_density_function` and `wrap_noise_router` worldgen modifier types, allowing for density function injection.
  - Both have a `priority` field, being an int representing the priority the modifier takes in wrapping around density functions/noise router entries. These modifiers are applied in ascending priority order (low -> high values). Defaults to 1000.
  - Both have a `wrapper_function` field, being a density function to wrap around the target.
  - `wrap_density_function` has a `target_function` field, being a density function reference to wrap.
  - `wrap_noise_router` has a `target` field, being a noise router field to wrap.
- Added two density function types for use in the previously mentioned modifier types: `wrapped_marker` and `original_marker`. Both can only be used in density functions referenced by the density function injection modifiers and will crash the game if attempted to be computed regularly.
  - `wrapped_marker` is a marker for the current wrapped density function. For example, the following worldgen modifier will multiply temperature by 2:
```json
{
  "type": "lithostitched:wrap_noise_router",
  "target": "temperature",
  "wrapper_function": {
    "type": "minecraft:mul",
    "argument1": 2,
    "argument2": {
      "type": "lithostitched:wrapped_marker"
    }
  }
}
```
  - `original_marker` is a marker to get the original density function without other mod/datapack's wrappings around it.


Non-Mod Changes

- Updated the Lithostitched generator site with new worldgen modifier and density function types, adding a density function generator as well.

## 1.3.0

Mod Changes

- Brought the 1.20.1 version up to speed with the 1.21 version. They will be the two main supported versions for the foreseeable future. 
- Added processor list injection with the `add_processor_list_processors` worldgen modifier type.
- Added the ability to place structure nbt files as features with the `structure_template` feature type.
- Added the `matching_blocks` rule test type, making functionality such as random tag matches possible.
- Added an optional `heightmap` field to the `height_filter` structure condition.
- Removed the `apply_with_chance` pool alias type.

Non-Mod Changes

- Fully restructured the wiki to be easier to navigate.
- Added a technical changelog (that's where you are right now!).
- **Created a modified version of [misode.github.io](https://misode.github.io/) with full Lithostitched support**. View it [here](https://lithostitched.vercel.app/)!