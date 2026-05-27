# Replicator Blacklist — CraftTweaker

**Mod:** MatterOverdrive: Refitted  
**Requires:** CraftTweaker2 (`crafttweaker2`)  
**Source:** [`CTReplicatorBlacklist.java`](https://github.com/Refitbench/MatterOverdrive/blob/master/src/main/java/matteroverdrive/compat/modules/crafttweaker/CTReplicatorBlacklist.java)

## Description

Maintains the per-item replicator blacklist. Items on this list are rejected
by the Replicator even if they have a non-zero matter value. This is the
recommended way to forbid replication of unbalanced or exploit-prone items
without zeroing their matter value — a zeroed matter value would also prevent
the Matter Scanner from extracting matter from the item.

---

## Import

```java
import mods.matteroverdrive.replicator;
```

---

## Methods

### Adding to the Blacklist

| Method | Parameters | Description |
|---|---|---|
| `replicator.add(item)` | `IItemStack` item | Adds the specific item stack to the replicator blacklist. |
| `replicator.add(ingredient)` | `IIngredient` ingredient | Adds every item matched by the ingredient (e.g. an ore-dictionary entry) to the replicator blacklist. |

---

## Examples

```java
import mods.matteroverdrive.replicator;

// Prevent a specific item from being replicated
replicator.add(<minecraft:nether_star>);

// Prevent all items matching an ore-dictionary entry from being replicated
replicator.add(<ore:gemDiamond>);
```

---

## Notes

- The blacklist is checked at replication time; adding an item to the
  blacklist does not remove its matter value.
- All actions are deferred and applied during CraftTweaker's `LoadComplete`
  phase.
- Blacklisting applies to the item type, not a specific stack — metadata and
  NBT are not considered.
