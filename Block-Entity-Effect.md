# Block Entity Effect

The block entity effect is used to place a certain block at someone's feet, this could be used for lava, water, cobwebs, or whatever else you can think of!

```
block_entity:
  type: BLOCKENTITY
  duration: 10 #measured in seconds, if it's negative, the block lasts forever! (If it's not specified, it also lasts forever)
  block: LAVA #the type of block to place at the entity's feet
  mode: OTHER
```