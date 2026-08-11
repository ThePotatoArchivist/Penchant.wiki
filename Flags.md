Penchant uses a flag system to enable & disable certain features through datapacks. A flag is simply a registry object that becomes "enabled" if it is in the `#penchant:enabled` tag.

## List of flags

| Flag | Behavior |
| ---- | -------- |
| `penchant:reworked_table_menu` | Replaces the enchanting table menu with the reworked version |
| `penchant:lenient_bookshelf_placement` | Includes chiseled bookshelves & lecterns in the enchanting table count and expands the valid bookshelf region |
| `penchant:no_anvil_books` | Prevents applying enchanted books to items in anvils |
| `penchant:guaranteed_enchanted_drop` | Mobs always drop enchanted equipment |
| `penchant:guaranteed_trident_drop` | Trident-wielding drowned always drop their trident |
| `penchant:zombie_spawn_pickaxe` | Zombies can spawn with iron pickaxes in addition to swords & shovels |
| `penchant:replace_book_loot_tag` | Replaces `#minecraft:on_random_loot` with `#penchant:on_random_loot_books` in loot functions for enchanted books only |