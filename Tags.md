## Enchantments

### `#penchant:no_leveling`

Enchantments in this tag ignore Penchant's leveling system. Books can be combined in an anvil normally and found with levels higher than one, although this does not bypass *No Anvil Books* module and with *Table Rework* enabled the table can still only enchant to level one. Intended for enchantments that go on equipment without durability, such as bundles.

### `#penchant:disabled`

Enchantments in this tag are prevented from appearing in the world under normal circumstances. Used by the *Durability Rework* module to remove Mending.

### `#penchant:on_random_loot_books`

Replaces `#minecraft:on_random_loot` in loot functions for enchanted books only, if the `penchant:replace_book_loot_tag` flag is enabled.

### `minecraft:in_enchanting_table`

The Table Rework module uses this vanilla tag to decide which enchantments are available in the enchanting table by default

## Module: Loot Rework

The *Loot Rework* module organizes all vanilla enchantments into three tags. To add compatibility for the loot rework, put your enchantment into one of the five tags. The tags do nothing if the module is not enabled (except `#minecraft:curse` since it's a vanilla tag).

### `#penchant:common`

In the enchanting table by default, added to all types of random equipment, removed from villager trading and random loot books

### `#penchant:uncommon`

Removed from the enchanting table by default, added to villager trading & random loot

### `#penchant:rare`

Considered treasure enchantment, added to random loot books, removed from villager trading and random loot equipment

### `#penchant:unique`

Removed from villager trading and random loot

### `#minecraft:curse`

Removed from villager trading and random loot books

## Blocks

### `#penchant:disenchanter`

When the *Table Rework* module is enabled, placing a block in this tag within an enchanting table's valid bookshelf range will allow disenchanting items at that table

### `#minecraft:enchantment_power_provider`

When the *Table Rework* module is enabled, blocks in this vanilla tag will be checked as enchantment-containing bookshelves

## Items

### `penchant:max_level_enchantments`

Items in this tag will always be enchanted to max level. Items without an action that typically reduces durability are intended to be added to this tag, since they cannot level up currently.