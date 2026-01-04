If you need to exclude certain loot tables from the parser, create an exclusion file and it'll skip over the id's you add.

Place your exclusion file in a datapack or in the data folder of your mod, in the `emi_loot/emi_loot_data/` sub-path. The name of the file itself doesn't matter, but calling it something like `table_exclusions` can certainly help with clarity. Below shows an example path and file from EMI Loot itself:
![image](https://user-images.githubusercontent.com/72876796/215296745-7471b7e8-f9f8-4dc4-bf39-b75cad22b0bd.png)

Creating the exclusions is very easy; there is only one json array that the file cares about, the `exclusions` array. Populate this array with the identifiers of the tables you want to skip. Loot table identifiers are typically `namespace:subfolder/file_name`, where `subfolder` is the subfolder within the `loot_drops` folder (blocks, chests, etc). Here's EMI Loot's included file:

```json
{
  "exclusions": [
    "minecraft:gameplay/fishing",
    "netherdepthsupgrade:gameplay/failed_fishing",
    "netherdepthsupgrade:gameplay/lava_fishing",
    "netherdepthsupgrade:gameplay/nether_fishing"
  ]
}
```

### `TableCheckers`
As of EMI Loot 0.7.9, tables can also be excluded using [TableChecker](https://github.com/fzzyhmstrs/EMI_loot/wiki/Direct-Drops#format) objects. These objects can be added to the "exclusions" list just like id strings.

```json
{
  "exclusions": [
    "minecraft:gameplay/fishing",
    "netherdepthsupgrade:gameplay/failed_fishing",
    "netherdepthsupgrade:gameplay/lava_fishing",
    "netherdepthsupgrade:gameplay/nether_fishing",
    { //<- here is the new table cheker object. Now the above 4 tables and every chest table will be excluded (maybe don't do this lol)
      "type": "minecraft:chest"
    }
  ]
}
```