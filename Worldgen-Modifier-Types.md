## Biomes
- [Add biome spawns](#add_biome_spawns)
- [Remove biome spawns](#remove_biome_spawns)
- [Replace climate](#replace_climate)
- [Replace effects](#replace_effects)
- [Set biome attributes](#set_biome_attributes)

### Features
- [Add features](#add_features)
- [Remove features](#remove_features)
- [Stack feature](#stack_feature)

### Structures
- [Add structure set entries](#add_structure_set_entries)
- [Remove structure set entries](#remove_structure_set_entries)
- [Set structure spawn condition](#set_structure_spawn_condition)
- [Set pool aliases](#set_pool_aliases)
- [Add structure templates](#add_structure_templates)

### Template Pools
- [Add template pool elements](#add_template_pool_elements)
- [Set pool element processors](#set_pool_element_processors)

### Processor Lists 
- [Add processor list processors](#add_processor_list_processors)

### Density Functions
- [Wrap density function](#wrap_density_function)
- [Wrap noise router](#wrap_noise_router)

### Misc
- [Add surface rule](#add_surface_rule)
- [Set dimension attributes](#set_dimension_attributes)
- [Set timeline tracks](#set_timeline_tracks)
- [Nothing](#no_op)

---

### `add_biome_spawns`

The `add_biome_spawns` modifier adds mob spawns to biome entries.

```json
{
  "type": "lithostitched:add_biome_spawns",
  "biomes": "#c:swamp",
  "spawners": {
    "type": "minecraft:witch",
    "weight": 450,
    "minCount": 3,
    "maxCount": 3
  }
}
```

- `biomes`: A biome [[set|Terms-To-Know#object-set]].
- `spawns`: Either a single entry or a list of entries of spawner data. Identical format to spawner data entries in biome files, but mob categories are assigned automatically.

---

### `remove_biome_spawns`

The `remove_biome_spawns` modifier removes mob spawns from biome entries.

```json
{
  "type": "lithostitched:remove_biome_spawns",
  "biomes": "#minecraft:is_overworld",
  "mobs": "minecraft:zombie"
}
```

- `biomes`: A biome [[set|Terms-To-Know#object-set]].
- `mobs`: An entity [[set|Terms-To-Know#object-set]].

---

### `replace_climate`

The `replace_climate` modifier replaces the climate settings of biome entries.

```json
{
  "type": "lithostitched:replace_climate",
  "biomes": [
    "minecraft:savanna",
    "minecraft:savanna_plateau"
  ],
  "climate": {
    "temperature": 2.0,
    "downfall": 0.25,
    "has_precipitation": true
  }
}
```

- `biomes`: A biome [[set|Terms-To-Know#object-set]].
- `climate`: The climate settings to use for the listed biomes. Contains four fields:
  - `temperature`
  - `downfall`
  - `has_precipitation`
  - `temperature_modifier` (optional)

---
  
### `replace_effects`

The `replace_effects` modifier replaces the effects setting of biome entries.

```json
{
  "type": "lithostitched:replace_effects",
  "biomes": [
    "minecraft:lush_caves",
    "minecraft:dripstone_caves",
    "minecraft:deep_dark"
  ],
  "effects": {
    "sky_color": 0,
    "fog_color": 0,
    "water_color": 0,
    "water_fog_color": 0
  }
}
```

- `biomes`: A biome [[set|Terms-To-Know#object-set]].
- `effects`: The special effects settings to use for the listed biomes. See the wiki page on [biome format](https://minecraft.wiki/w/Biome_definition) for more details. **All fields inside it are optional here!**

---

### `set_biome_attributes`

> 1.21.11+ Only!

The `set_biome_attributes` modifier sets environment attributes on provided biome(s).

```json
{
  "type": "lithostitched:set_biome_attributes",
  "biomes": "minecraft:pale_garden",
  "attributes": {
    "visual/fog_start_distance": 0,
    "visual/fog_end_distance": 16
  }
}
```

- `biomes`: A biome [[set|Terms-To-Know#object-set]].
- `attributes`: A map of environment attributes, identical to vanilla's format.
- `append`: Whether to append the environment attributes rather than replace all existing ones. Defaults to `true`.

---

### `add_features`

The `add_features` modifier adds placed features entries to biome entries in a given generation step.

```json
{
  "type": "lithostitched:add_features",
  "biomes": "#minecraft:is_overworld",
  "features": "example:ore_ancient_debris",
  "step": "underground_ores"
}
```

- `biomes`: A biome [[set|Terms-To-Know#object-set]].
- `features`: A placed feature [[set|Terms-To-Know#object-set]].
- `step`: The generation step that the placed features should be added to. The steps are as follows:
    - `raw_generation`
    - `lakes`
    - `local_modifications`
    - `underground_structures`
    - `surface_structures`
    - `strongholds`
    - `underground_ores`
    - `underground_decoration`
    - `fluid_springs`
    - `vegetal_decoration`
    - `top_layer_modification`

---

### `remove_features`

The `remove_features` modifier removes placed features entries from biome entries in a given generation step.

```json
{
  "type": "lithostitched:remove_features",
  "biomes": "#minecraft:is_overworld",
  "features": [
    "minecraft:disk_sand",
    "minecraft:disk_gravel",
    "minecraft:disk_clay"
  ],
  "step": "underground_ores"
}
```

- `biomes`: A biome [[set|Terms-To-Know#object-set]].
- `features`: A placed feature [[set|Terms-To-Know#object-set]].
- `step`: The generation step that the placed features should be removed from.

---

### `stack_feature`

The `stack_feature` modifier stacks a placed feature with a given configured feature.

```json
{
  "type": "lithostitched:stack_feature",
  "base_features": "minecraft:trees_birch_and_oak",
  "stacked_feature": "example:fallen_leaves_birch_and_oak"
}
```

- `base_features`: A configured feature [[set|Terms-To-Know#object-set]].
- `stacked_feature`: The placed feature to stack onto the base feature.

---

### `add_structure_set_entries`

The `add_structure_set_entries` modifier adds structure entries to a structure set.

```json
{
  "type": "lithostitched:add_structure_set_entries",
  "structure_sets": "minecraft:nether_complexes",
  "entries": [
    {
      "structure": "example:village_nether",
      "weight": 3
    }
  ]
}
```

- `structure_sets`: A structure set [[set|Terms-To-Know#object-set]].
- `entries`: A list of structure entries, with the same format as the `structures` field in structure set files.

---

### `remove_structure_set_entries`

The `remove_structure_set_entries` modifier removes structure from a structure set.

```json
{
  "type": "lithostitched:remove_structure_set_entries",
  "structure_sets": "minecraft:shipwrecks",
  "structures": [
    "minecraft:shipwreck_beached"
  ]
}
```

- `structure_sets`: A structure set [[set|Terms-To-Know#object-set]].
- `structures`: A list of structures to remove from the set.

---

### `set_structure_spawn_condition`

The `set_structure_spawn_condition` modifier type sets a [spawn condition](Placement-Conditions) onto a structure.

```json
{
  "type": "lithostitched:set_structure_spawn_condition",
  "structures": "minecraft:pillager_outpost",
  "spawn_condition": {
    "type": "lithostitched:height_filter",
    "range_type": "absolute",
    "heightmap": "WORLD_SURFACE_WG",
    "permitted_range": {
      "min_inclusive": 90,
      "max_inclusive": 200
    }
  },
  "append": true
}
```

- `structures`: A structure [[set|Terms-To-Know#object-set]].
- `spawn_condition`: The spawn condition to put on the structure.
- `append`: Whether to append the spawn condition rather than replace any existing ones. Defaults to `true`.

---

### `add_template_pool_elements`

The `add_template_pool_elements` modifier adds template pool elements to a template pool.

```json
{
  "type": "lithostitched:add_template_pool_elements",
  "template_pools": "minecraft:village/plains/houses",
  "elements": [
    {
      "weight": 2,
      "element": {
        "element_type": "minecraft:legacy_single_pool_element",
        "projection": "rigid",
        "location": "minecraft:village/desert/houses/desert_small_house_1",
        "processors": "minecraft:empty"
      }
    }
  ]
}
```

- `template_pools`: A template pool [[set|Terms-To-Know#object-set]].
- `elements`: A list of template pool elements, with the same format as the `elements` field in template pool files.

---

### `set_pool_element_processors`

The `set_pool_element_processors` modifier sets structure processors directly onto template pool elements.

```json
{
  "type": "lithostitched:set_pool_element_processors",
  "template_pool": "minecraft:village/savanna/houses",
  "locations": "minecraft:village/savanna/houses/savanna_temple_2",
  "processor_list": "example:savanna_decor",
  "append": true
}
```

- `template_pools`: A template pool [[set|Terms-To-Know#object-set]].
- `locations`: An optional id or list of ids. Template pool elements that place a structure with an id in this field will be given the processor list. If not present, *all* pool elements will get the processor list.
- `processor_list`: The processor list to add.
- `append`: Whether to append the processor list rather than replace any existing processors. Defaults to `true`.

---

### `add_processor_list_processors`

The `add_processor_list_processors` modifier adds structure processors to a processor list.

```json
{
  "type": "lithostitched:add_processor_list_processors",
  "processor_list": "minecraft:farm_plains",
  "processors": [
    {
      "processor_type": "minecraft:rule",
      "rules": [
        {
          "location_predicate": {
            "predicate_type": "minecraft:always_true"
          },
          "input_predicate": {
            "predicate_type": "lithostitched:matching_blocks",
            "blocks": "minecraft:wheat",
            "chance": 0.5
          },
          "output_state": {
            "Name": "example:custom_crop"
          }
        }
      ]
    }
  ]
}
```

- `processor_list`: A processor list [[set|Terms-To-Know#object-set]].
- `processors`: A list of structure processors to be added to the list.

---

### `set_pool_aliases`

The `set_pool_aliases` modifier sets pool alias bindings for a given jigsaw structure.

```json
{
  "type": "lithostitched:add_pool_aliases",
  "structure": "minecraft:trial_chambers",
  "pool_aliases": [
    {
      "type": "minecraft:direct",
      "alias": "minecraft:trial_chambers/spawner/contents/melee",
      "target": "minecraft:trial_chambers/spawner/ranged/stray"
    }
  ],
  "append": true
}
```

- `structure`: A structure [[set|Terms-To-Know#object-set]].. **All referenced structures must be jigsaw structures, vanilla or Lithostitched!**
- `pool_aliases`: The list of pool aliases to set for the structure.
- `append`: Whether or not to append the pool aliases instead of overriding them. Defaults to true.

---

### `add_structure_templates`

The `add_structure_templates` modifier allows adding structure templates to select non-Jigsaw structures.

You can find more information on this modifier [here](Adding-Templates-to-Non‐Jigsaw-Structures).

---

### `wrap_density_function`

The `wrap_density_function` modifier allows wrapping around or replacing a density function.

```json
{
  "type": "lithostitched:wrap_density_function",
  "priority": 1000,
  "target_function": "minecraft:overworld/ridges",
  "wrapper_function": {
    "type": "minecraft:mul",
    "argument1": 2,
    "argument2": {
      "type": "lithostitched:wrapped_marker"
    }
  }
}
```

- `priority`: The priority the modifier takes in wrapping. These modifiers are applied in ascending priority order (low -> high values). Defaults to 1000.
- `target_function`: The density function reference to wrap.
- `wrapper_function`: The density function to wrap around the target.

---

### `wrap_noise_router`

The `wrap_noise_router` modifier allows wrapping around or replacing a noise router entry.

```json
{
  "type": "lithostitched:wrap_noise_router",
  "priority": 1000,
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

- `priority`: The priority the modifier takes in wrapping. These modifiers are applied in ascending priority order (low -> high values). Defaults to 1000.
- `target_function`: The noise router field to wrap.
- `wrapper_function`: The density function to wrap around the target.

---

### `add_surface_rule`

The `add_surface_rule` modifier adds surface rule data to dimension(s).

```json
{
  "type": "lithostitched:add_surface_rule",
  "levels": [
    "minecraft:overworld"
  ],
  "surface_rule": {
    "type": "minecraft:condition",
    "if_true": {
      "type": "minecraft:noise_threshold",
      "noise": "minecraft:surface",
      "min_threshold": -64,
      "max_threshold": -0.55
    },
    "then_run": {
      "type": "minecraft:block",
      "result_state": {
        "Name": "minecraft:deepslate",
        "Properties": {
          "axis": "y"
        }
      }
    }
  }
}
```

- `levels`: A list of dimensions to apply the surface rule to.
- `surface_rule`: The surface rule to add to the dimension's surface rules. Surface rules added via worldgen modifiers run before all defined in the noise settings file for the dimension.
- `injection_type`: The injection type of the modifier. Can either be `prepend` (run before vanilla surface rules) or `append` (run after vanilla surface rules). Defaults to `prepend`.

---

### `set_dimension_attributes`

> 1.21.11+ Only!

The `set_dimension_attributes` modifier sets environment attributes on provided dimension type(s).

```json
{
  "type": "lithostitched:set_dimension_attributes",
  "dimension_types": "minecraft:the_nether",
  "attributes": {
    "visual/fog_start_distance": 50,
    "visual/fog_end_distance": 250
  }
}
```

- `dimension_types`: A dimension type [[set|Terms-To-Know#object-set]].
- `attributes`: A map of environment attributes, identical to vanilla's format.
- `append`: Whether to append the environment attributes rather than replace all existing ones. Defaults to `true`.

---

### `set_timeline_tracks`

> 1.21.11+ Only!

The `set_timeline_tracks` modifier sets timeline tracks on provided timeline(s).

```json
{
  "type": "lithostitched:set_timeline_tracks",
  "timelines": "minecraft:day",
  "tracks": {
    "gameplay/sky_light_level": {
      "modifier": "multiply",
      "keyframes": [
        {
          "ticks": 12000,
          "value": 1
        },
        {
          "ticks": 24000,
          "value": 0.5
        }
      ]
    }
  }
}
```

- `timelines`: A timeline [[set|Terms-To-Know#object-set]].
- `tracks`: A map of timeline tracks, identical to vanilla's format.
- `append`: Whether to append the timeline tracks rather than replace all existing ones. Defaults to `true`.


---

### `no_op`

The `no_op` modifier does nothing. It's primary purpose is to allow worldgen modifiers to be disabled by datapacks.

```json
{
  "type": "lithostitched:no_op"
}
```

This modifier type has no further fields.