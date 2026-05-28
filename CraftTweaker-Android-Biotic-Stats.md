# Android Biotic Stats — CraftTweaker

**Mod:** MatterOverdrive: Refitted  
**Requires:** CraftTweaker2 (`crafttweaker2`)  
**Source:** [`CTAndroidStats.java`](https://github.com/Refitbench/MatterOverdrive/blob/master/src/main/java/matteroverdrive/compat/modules/crafttweaker/CTAndroidStats.java)

## Description

Tweak the Android biotic stat tree: adjust XP costs, enable or disable stats,
modify unlock item requirements, or remove stats from the registry entirely.

> **Note:** Only stats that extend `AbstractBioticStat` can be mutated. All
> built-in MatterOverdrive stats qualify. Fully custom `IBioticStat`
> implementations added by other mods may not be patchable.

---

## Import

```java
import mods.matteroverdrive.android;
```

---

## Methods

Stats are identified by their **unlocalized name** (a plain string). See the
[stat name table](#all-built-in-stat-names) below.

### Tweaking Stats

| Method | Parameters | Description |
|---|---|---|
| `android.setXp(statName, xp)` | `String` statName, `int` xp | Sets the XP cost to unlock or level up the stat. |
| `android.enable(statName)` | `String` statName | Forces the stat enabled, overriding config-based rules. |
| `android.disable(statName)` | `String` statName | Forces the stat disabled, overriding config-based rules. |

### Required Items

| Method | Parameters | Description |
|---|---|---|
| `android.addRequiredItem(statName, item)` | `String` statName, `IItemStack` item | Adds an item the player must possess to unlock the stat. |
| `android.clearRequiredItems(statName)` | `String` statName | Removes all item unlock requirements from the stat. |

### Unregistering Stats

| Method | Parameters | Description |
|---|---|---|
| `android.unregister(statName)` | `String` statName | Removes the stat from the registry. The slot will be greyed out in the Android Station. Dependants that required this stat as a prerequisite will still be visible but cannot be unlocked. If you want to remove a full chain, unregister each stat individually. |

### Listing Stats

| Command | Description |
|---|---|
| `/android list` | Prints all registered biotic stat names to the in-game chat. |

---

## Examples

```java
import mods.matteroverdrive.android;

// Increase the XP cost for the shield stat
android.setXp("shield", 50);

// Clear existing requirements and add a new one for shield
android.clearRequiredItems("shield");
android.addRequiredItem("shield", <minecraft:iron_ingot> * 8);

// Disable the cloak stat entirely
android.disable("cloak");

// Re-enable floatation if it was previously disabled
android.enable("floatation");

// Remove the tan_temperature stat (e.g. when TAN is not installed)
android.unregister("tan_temperature");
```

---

## All Built-in Stat Names

| Name | Description |
|---|---|
| `teleport` | Short-range teleport |
| `nanobots` | Nanobot healing |
| `nano_armor` | Nano-scale armor plating |
| `floatation` | Water / lava flotation |
| `speed` | Movement speed boost |
| `high_jump` | Increased jump height |
| `inertial_dampers` | Fall damage reduction |
| `equalizer` | Spacetime equalizer ability |
| `shield` | Energy shield |
| `auto_shield` | Automatic shield activation |
| `cloak` | Optical cloaking |
| `attack` | Melee damage boost |
| `flash_cooling` | Flash cooling / fire immunity |
| `shockwave` | Melee shockwave burst |
| `nightvision` | Night vision |
| `minimap` | Minimap overlay |
| `step_assist` | Step-up assist |
| `zero_calories` | Zero caloric consumption |
| `oxygen` | Underwater oxygen supply |
| `wireless_charger` | Wireless energy charging |
| `item_magnet` | Item attraction magnet |
| `tan_temperature` | Temperature regulation *(requires Tough As Nails)* |

---

## Notes

- Stat names are case-sensitive and match the unlocalized names registered
  in `AndroidStatRegistry`.
- All actions are deferred and applied during CraftTweaker's `LoadComplete`
  phase.
- An error is logged (not thrown) if a stat name cannot be resolved, so a
  typo will not crash the game — check the CraftTweaker log.
