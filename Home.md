This is a **Minecraft Forge** mod for version 1.14.4, 1.15.2, 1.16.2, 1.16.3 and adds a **Ceramic Bucket** to the game.

![All Buckets](https://raw.githubusercontent.com/cech12/CeramicBucket/1.16/material/all_buckets.png)

Adds 2 items to the game:

* **Unfired Clay Bucket**: Craftable with three clay balls.
* **Ceramic Bucket**: Craftable in furnace with an Unfired Clay Bucket.

![Crafting](https://raw.githubusercontent.com/cech12/CeramicBucket/1.16/material/crafting.png)

The **Ceramic Bucket** acts like a normal bucket and can contain **water**, **lava**, **milk** and **fishes**.
The only difference is, if the bucket contains hot fluids like lava with a temperature of 1000 (configurable) or higher, it melts as soon as you empty it.

## Mod fluids

### Since 2.0.0

* **All mod fluids and gases are supported**
* flipped buckets are also supported for all fluids and gases where the density is lower than 0

### Before 2.0.0

All fluids of following mods were officially supported:
* [Industrial Foregoing (1.14.4-2.1.2-582ea8b & 1.15.2-2.2.1-f27c515)](https://www.curseforge.com/minecraft/mc-mods/industrial-foregoing)
* [Mekanism (1.15) (9.9.11.403) (alpha)](https://www.curseforge.com/minecraft/mc-mods/mekanism)
* [Mekanism Generators (1.15.2-9.9.16.408) (alpha)](https://www.curseforge.com/minecraft/mc-mods/mekanism-generators)
* [Milk All The Mobs (1.14 & 1.15)](https://www.curseforge.com/minecraft/mc-mods/milk-all-the-mobs)
* [MrCrayfish's Vehicle Mod (1.15) (0.42.7)](https://www.curseforge.com/minecraft/mc-mods/mrcrayfishs-vehicle-mod)
* [Omega Craft 4.0.9 (1.14 & 1.15)](https://www.curseforge.com/minecraft/mc-mods/omega-craft-mod)
* [Silent's Mechanisms (1.15.2-0.7.0+50 & 1.14.4-0.6.13+49) (beta)](https://www.curseforge.com/minecraft/mc-mods/silents-mechanisms)
* [The Midnight (1.14 & 1.15)](https://www.curseforge.com/minecraft/mc-mods/the-midnight)
* [Ultimate Car (1.14 & 1.15)](https://www.curseforge.com/minecraft/mc-mods/ultimate-car-mod)

## Milk

The behaviour of the ceramic variant of the milk buckets is maybe interesting for mod developers:
* All milk fluids are supported if they have the **fluid tag "forge:milk"**
* In onItemUseFinish method the **curePotionEffects** is called **with a vanilla milk bucket** to support all vanilla effects and all mod effects which are using the vanilla milk bucket for curing
* In onItemUseFinish method **CONSUME_ITEM trigger** is called **with a vanilla milk bucket** to support advancements that are triggered with vanilla milk bucket using

When another mod enables to milk other mobs than a cow, it can be supported with some code changes. Example: https://github.com/cech12/CeramicBucket/issues/10

## Usage in Datapack recipes

**Since 2.1.0** the filled Ceramic Bucket can be used as ingredient in data pack recipes. There are two different ways to do so:

You can add the filled ceramic bucket with a set fluid as ingredient of a recipe:
```
{
  "type": "minecraft:crafting_shapeless",
  "ingredients": [
    {
      "type": "ceramicbucket:filled_ceramic_bucket",
      "tag": "forge:lava"
    }
  ],
  "result": {
    "item": "minecraft:grass"
  }
}
```
Important is the type `ceramicbucket:filled_ceramic_bucket`. The tag must be a defined fluid tag. This mod contains already fluid tags for water and lava.

You can also add a fluid container with a set fluid and amount as ingredient of a recipe:
```
{
  "type": "minecraft:crafting_shapeless",
  "ingredients": [
    {
      "type": "ceramicbucket:fluid",
      "tag": "forge:water",
      "amount": 1000,
      "exact": true
    }
  ],
  "result": {
    "item": "minecraft:grass"
  }
}
```
Important is the type `ceramicbucket:fluid`. The tag must be a defined fluid tag. This mod contains already fluid tags for water and lava. For buckets the amount should be 1000 or lower. The value `exact` means that the defined fluid contatiner must contain exactly the set amount. If `exact` is not set or false, the fluid contatiner can also contain more of the fluid. **Important to know is, that the container is completely emptied by Minecrafts crafting process.**
