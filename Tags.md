## Enchantments

### `#penchant:no_leveling`

Enchantments in this tag ignore Penchant's leveling system. Books can be combined in an anvil normally and found with levels higher than one, although this does not bypass *No Anvil Books* module and with *Table Rework* enabled the table can still only enchant to level one. Intended for enchantments that go on equipment without durability, such as bundles.

### `#penchant:disabled`

Enchantments in this tag are prevented from appearing in the world under normal circumstances. Used by the *Durability Rework* module to remove Mending.


## Module: Loot Rework

The *Loot Rework* module organizes all vanilla enchantments into three tags. To add compatibility for the loot rework, put your enchantment into one of the three tags (or none, if it is a Unique enchantment). The tags do nothing if the module is not enabled.

### `#penchant:common`

Removed from villager trading

Expected to appear in the enchanting table by default

### `#penchant:uncommon`

Removed from the enchanting table by default, added to villager trading & random loot

### `#penchant:rare`

Considered treasure enchantment, added to random loot

## Blocks

### `#penchant:disenchanter`

When the *Table Rework* module is enabled, placing a block in this tag within an enchanting table's valid bookshelf range will allow disenchanting items at that table

## Items

### `penchant:max_level_enchantments`

Items in this tag will always be enchanted to max level. Items without an action that typically reduces durability are intended to be added to this tag, since they cannot level up currently.