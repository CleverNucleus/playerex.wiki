### Reverting Melee Crit Behaviour to Vanilla
First please see the Data Attributes [wiki](https://github.com/CleverNucleus/DataAttributes/wiki/Datapacks).

PlayerEx subtly changes Minecraft's melee crit to be chanced based, instead of on-jump. Furthermore, melee crit damage is also changed to be attribute based, instead of a flat x1.5. This behaviour can be reverted with a datapack - this section covers how to do this.

#### Step 1 - File-Folder Structure.
You need to create the following file-folder structure:
```
anything.zip
├ pack.mcmeta
└ data
    └ playerex
        └ attributes
            ├ entity_types.json
            ├ modifiers.json
            ├ functions.json
            └ properties.json
```

#### Step 2 - pack.mcmeta.
Your `pack.mcmeta` file needs the following json code:

```
{
    "pack": {
        "pack_format": 8,
        "description": [
            {
                "text": "ExamplePack",
                "color":"gold"
            },
            {
                "text": "\nCleverNucleus/PlayerEx",
                "color":"yellow"
            }
        ]
    }
}
```

#### Step 3 - entity_types.json.
Your `entity_types.json` file needs the following json code: