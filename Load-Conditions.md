Load conditions aren't a part of Lithostitched directly, but they're built into both Fabric and Neoforge and are useful for compatibility reasons.

Let's say you wanted to add a `rock` feature to Terralith's Forested Highlands biome. Your worldgen modifier may look like this:
```json
{
  "type": "lithostitched:add_features",
  "biomes": "terralith:forested_highlands",
  "features": "my_mod:rock",
  "step": "vegetal_decoration"
}
```

The game will throw an error when loading the pack if Terralith isn't installed because it can't find the `terralith:forested_highlands` biome. Using load conditions, we can tell the game to simply not load the modifier file if Terralith isn't installed.

Neoforge has a [documentation page](https://docs.neoforged.net/docs/resources/server/conditional/) on their format, and Fabric has [javadocs](https://maven.fabricmc.net/docs/fabric-api-0.100.1+1.21/net/fabricmc/fabric/api/resource/conditions/v1/package-summary.html) on their format. If you're building a datapack/mod for both Fabric and Forge, the modifier above can be modified to this to fix it:
```json
{
  "fabric:load_conditions": {
    "condition": "fabric:all_mods_loaded",
    "values": [
      "terralith"
    ]  
  },
  "neoforge:conditions": [
    {
      "type": "neoforge:mod_loaded",
      "modid": "terralith"
    }
  ],
  "type": "lithostitched:add_features",
  "biomes": "terralith:forested_highlands",
  "features": "my_mod:rock",
  "step": "vegetal_decoration"
}
```