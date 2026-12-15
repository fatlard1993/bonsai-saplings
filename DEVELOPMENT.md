# Bonsai Saplings - Development Guide

For what the mod is and how it plays, see [README.md](README.md).

## Installation

Install server-side. Vanilla clients need nothing. Version targets live in `gradle.properties`
(Minecraft, loader, Fabric API) and `fabric.mod.json` (Java).

## How It Is Drawn

Block displays, one per block of the form. A display carries a full transformation and a block does not, and the whole point is a tree at a fraction of block size - nothing actually made of blocks can be smaller than one.

Every leaf gets a second, slightly smaller display inside it: a solid block in the colour of a canopy's shade. A leaf texture is mostly holes, and at this size the holes in a leaf's front and back faces line up, so without the backing you looked straight through the foliage to whatever was behind the pot; a birch, with the holiest leaves and a white trunk, came out bleached. The leaves keep their own colours - the game's own birch olive, spruce blue-green, and the plain foliage green for the rest - and the backing only darkens the holes.

Those displays are also the only record. Nothing stores which pots have trees in them; the trees sitting in them do.

## Why The Sapling Hides

A potted sapling is a block that draws a sapling, and a sapling poking up through a trunk is the one thing that stops a bonsai reading as a tree, so the pot is emptied and the tree becomes the record of what was planted.

## Species From Names

The wood and leaves are worked out from the potted block's name, so a wood set added next version needs no edit here. Only the game's own blocks are looked up. Poplar, mangrove, azalea and flowering azalea are named individually, being the four that do not follow the rule.

## No Chunk-Load Sweep

A pot filled before the mod was installed grows its tree the first time a player reaches for it. There is deliberately no chunk-load sweep: planting means spawning entities and asking what entities are nearby, and neither belongs anywhere near chunk loading.

## Key Files

| File | Responsibility |
|------|---------------|
| `Main.java` | Entry point; shears, breaking, and catching a pot up |
| `Bonsai.java` | Keeping what is in a pot and what stands in it saying the same thing |
| `BonsaiShape.java` | The forms a little tree can take |
| `BonsaiSpecies.java` | What a potted sapling is made of once it has grown up |
| `BonsaiTree.java` | The little tree standing in the pot, and finding whatever stands in one |
| `Cachepot.java` | A flower pot inside a decorated pot, and the larger forms planted there |
| `BetterLeaves.java` | The canopy's edge in better-trees' leaf stairs, when that mod is present |
| `CreeperBonsai.java` | The creeper in a pot: a real creeper with everything taken away that made it a mob |
| `mixin/FlowerPotMixin.java` | Noticing a pot's contents changing, and making a pot with a tree in it act full |
| `mixin/FlowerPotAccessor.java` | Which blocks a pot will take, which vanilla keeps to itself |
| `mixin/BlockDisplayAccessor.java` | Which block a display piece is showing |
| `mixin/MobMixin.java` | Keeping a potted creeper through peaceful, and out of reach of flint and steel |
| `mixin/MonsterMixin.java` | Letting a player sleep beside a potted creeper |
