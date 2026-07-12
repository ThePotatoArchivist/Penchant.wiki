### `penchant:enchantment_progress_cost_factor`

Type: `int`

This value is multiplied by the enchantment's progress cost factor to calculate of the enchantment level up cost.

All items with durability receive a fallback value of `clamp(floor(max_durability / 100), 1, 8)`.