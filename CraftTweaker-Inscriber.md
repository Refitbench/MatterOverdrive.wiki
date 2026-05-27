# Inscriber — CraftTweaker

**Mod:** MatterOverdrive: Refitted  
**Requires:** CraftTweaker2 (`crafttweaker2`)  
**Source:** [`CTInscriberManager.java`](https://github.com/Refitbench/MatterOverdrive/blob/master/src/main/java/matteroverdrive/compat/modules/crafttweaker/CTInscriberManager.java)

## Description

Add or remove recipes for the Inscriber machine. Each recipe takes two item
inputs (a primary and a secondary), produces one item output, and has an
energy cost (FE) plus a processing time in ticks.

---

## Import

```java
import mods.matteroverdrive.inscriber;
```

---

## Methods

### Adding Recipes

| Method | Parameters | Description |
|---|---|---|
| `inscriber.addRecipe(output, main, secondary, energy, time)` | `IItemStack` output, `IItemStack` main, `IItemStack` secondary, `int` energy, `int` time | Registers a new Inscriber recipe. `energy` is the FE cost; `time` is the processing duration in ticks. |

### Removing Recipes

| Method | Parameters | Description |
|---|---|---|
| `inscriber.removeByOutput(output)` | `IItemStack` output | Removes all Inscriber recipes whose output matches the given stack. |
| `inscriber.removeByInputs(main, secondary)` | `IItemStack` main, `IItemStack` secondary | Removes any Inscriber recipe whose primary and secondary inputs match the given stacks. Order matters. |
| `inscriber.removeAll()` | — | Removes every registered Inscriber recipe. |

---

## Examples

```java
import mods.matteroverdrive.inscriber;

// Add a recipe: redstone + gold ingot → basic circuit, 1000 FE, 80 ticks
inscriber.addRecipe(
    <matteroverdrive:circuit_basic>,
    <minecraft:redstone>,
    <minecraft:gold_ingot>,
    1000,
    80
);

// Remove the recipe that outputs a basic circuit
inscriber.removeByOutput(<matteroverdrive:circuit_basic>);

// Remove the recipe that takes redstone + gold ingot as inputs
inscriber.removeByInputs(<minecraft:redstone>, <minecraft:gold_ingot>);

// Wipe all Inscriber recipes (useful before re-defining from scratch)
inscriber.removeAll();
```

---

## Notes

- All actions are deferred and applied during CraftTweaker's `LoadComplete`
  phase.
- `removeByOutput` and `removeByInputs` log a warning if no matching recipe
  is found, rather than throwing an error.
- The input order in `removeByInputs` must match the order used when the
  recipe was registered — primary first, secondary second.
