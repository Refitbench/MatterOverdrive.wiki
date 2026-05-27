# Matter Registry — CraftTweaker

**Mod:** MatterOverdrive: Refitted  
**Requires:** CraftTweaker2 (`crafttweaker2`)  
**Source:** [`CTMatterRegistry.java`](https://github.com/Refitbench/MatterOverdrive/blob/master/src/main/java/matteroverdrive/compat/modules/crafttweaker/CTMatterRegistry.java)

## Description

Controls the matter value assigned to each item and ore-dictionary entry, plus
the per-mod matter calculation blacklist. Matter values determine how much
matter the Decomposer extracts from an item and how much it costs to replicate.

---

## Import

```java
import mods.matteroverdrive.matter;
```

---

## Methods

### Adding / Replacing Values

| Method | Parameters | Description |
|---|---|---|
| `matter.add(itemId, value)` | `String` itemId, `int` value | Sets (or replaces) the matter value for an item by its registry name (`"modid:name"`). |
| `matter.addOre(oreName, value)` | `String` oreName, `int` value | Sets (or replaces) the matter value for an ore-dictionary entry. |

### Removing Values

| Method | Parameters | Description |
|---|---|---|
| `matter.remove(itemId)` | `String` itemId | Removes the matter value for an item by its registry name. |
| `matter.removeOre(oreName)` | `String` oreName | Removes the matter value for an ore-dictionary entry. |

### Mod Blacklist

| Method | Parameters | Description |
|---|---|---|
| `matter.blacklistMod(modId)` | `String` modId | Prevents Matter Overdrive from auto-calculating matter values for all items belonging to the given mod. Explicit `add()` calls still work regardless of blacklist status. |

---

## Examples

```java
import mods.matteroverdrive.matter;

// Set a custom matter value for gold ingots
matter.add("minecraft:gold_ingot", 256);

// Set a matter value via ore dictionary
matter.addOre("oreCopper", 32);

// Remove matter value from an item
matter.remove("minecraft:apple");

// Remove matter value from an ore-dictionary entry
matter.removeOre("oreTin");

// Prevent Thaumcraft items from being auto-assigned matter values
matter.blacklistMod("thaumcraft");
```

---

## Notes

- All actions are deferred and applied during CraftTweaker's `LoadComplete`
  phase, after all mods have initialised.
- Calling `add()` for a mod that is on the blacklist still works — the
  blacklist only prevents *automatic* calculation, not explicit overrides.
- Matter values must be positive integers; a value of `0` effectively makes
  the item unscannable.
