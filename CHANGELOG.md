# Changelog

## 1.3.1

- Weekly data update: 3564 npcs, 752 quests, 843 objects, 138 vendors, 956 loot, 0 vignettes.

## 1.3.0

- Boss loot: what raid and dungeon bosses drop and how often per kill, from Tylesser - Collector 1.6.0 (`Loot("encounter", id)`; `Drops(itemID)` names the boss too).

## 1.2.1

- Weekly data update: 3564 npcs, 752 quests, 843 objects, 138 vendors, 956 loot, 0 vignettes.

## 1.2.0

- Creatures keep their model (`display`, from Tylesser - Collector 1.2.0).

## 1.1.1

- Weekly data update: 1326 npcs, 181 quests, 230 objects, 31 vendors, 258 loot, 0 vignettes.

## 1.1.0

- Quests keep the currencies they reward, and `TylesserData.QuestsRequiring(itemID)` lists the quests that ask for an item, with those rewards (used by Tylesser - Commerce Authority for crate Favor).
- Files from game clients in other languages add only what has no language (places, levels, loot, prices); their names and texts are left out, so the data stays in one language.

## 1.0.0

- First release: the API (see the README) and the first data shared with Tylesser - Collector.
