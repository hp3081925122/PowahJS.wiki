# Energizing Recipes & Runtime Hooks

[简体中文](Energizing-Recipes-zh)

---

## 1. Recipe Schema — `event.recipes.powah.energizing`

Parameter order: `(ingredients, result, energy)`. Powah's Energizing Orb has **6 input slots**; PowahJS automatically logs a warning if more than 6 ingredients or non-positive energy are specified.

```js
ServerEvents.recipes(event => {
  event.recipes.powah.energizing(
    ['minecraft:iron_ingot', 'minecraft:gold_ingot'],
    '2x powah:steel_energized',
    10000
  ).id('kubejs:custom_energized_steel')
})
```

---

## 2. Bulk Expansion & Global Energy Scaling

### `Powah.bulkEnergizing(event, unitIngredients, unitResult, unitEnergy, idPrefix[, maxSlots])`
Automatically generates `1x..Nx` batch energizing recipes up to the 6-slot Energizing Orb cap (or `maxSlots`), scaling ingredients, output count, and total energy linearly. Returns the number of recipes created.

```js
ServerEvents.recipes(event => {
  // Creates 1x, 2x, 3x recipes (2 * 3 = 6 input slots)
  Powah.bulkEnergizing(
    event,
    ['minecraft:iron_ingot', 'minecraft:gold_ingot'],
    Item.of('powah:steel_energized', 2),
    10000,
    'kubejs:steel_bulk'
  )
})
```

### `Powah.scaleEnergizingEnergy(event[, filter], multiplier)`
Multiplies the energy requirement of all matching `powah:energizing` recipes (including both datapack recipes and recipes added in the same `ServerEvents.recipes` pass). Returns the count of modified recipes.

```js
ServerEvents.recipes(event => {
  // Double energy cost for all energizing recipes
  Powah.scaleEnergizingEnergy(event, 2.0)

  // Or filter specific recipes
  Powah.scaleEnergizingEnergy(event, { output: 'powah:crystal_nitro' }, 1.5)
})
```

---

## 3. Condition & Dynamic Cost Hook — `PowahEvents.energizingCheck`

Fires whenever an Energizing Orb matches a recipe. Call `event.cancel()` to block crafting under custom conditions, or `event.setEnergy(newEnergy)` to adjust energy dynamically.

| Member | Type / Description |
| --- | --- |
| `event.level` / `event.pos` / `event.blockEntity` | Orb world, `BlockPos`, and `EnergizingOrbBlockEntity` |
| `event.dimension` | Dimension ID string (e.g. `'minecraft:the_nether'`) |
| `event.recipeId` | Matched recipe ID |
| `event.inputs` | List of input `ItemStack` copies (slots `1..6`) |
| `event.result` | Default recipe output `ItemStack` |
| `event.energy` / `event.setEnergy(fe)` | Get or override required total FE (min `1`) |
| `event.cancel()` | Prevent the Energizing Orb from starting/finishing this recipe |

```js
PowahEvents.energizingCheck(event => {
  if (event.recipeId.toString() === 'powah:energizing/nitro_crystal' && event.dimension !== 'minecraft:the_nether') {
    event.cancel()
  }
  if (event.level.isThundering()) {
    event.setEnergy(Math.floor(event.energy * 0.5))
  }
})
```

---

## 4. Completion & Component-Preserving Hook — `PowahEvents.energizingComplete`

Fires right when the Energizing Orb reaches full energy before inputs are cleared. Ideal for preserving enchantments, custom names, or DataComponents from an input tool/armor onto the upgraded output.

| Member | Type / Description |
| --- | --- |
| `event.level` / `event.pos` / `event.blockEntity` / `event.dimension` | Orb context |
| `event.recipeId` | Completed recipe ID |
| `event.inputs` | Full list of consumed input `ItemStack` copies (with components/enchantments) |
| `event.energyConsumed` | Actual FE consumed |
| `event.result` / `event.setResult(stack)` | Inspect or replace the output `ItemStack` |
| `event.copyComponentsFromInput(index)` | Shortcut to copy all DataComponents from `inputs[index]` onto `result` |
| `event.cancel()` | Cancel default output insertion to handle custom spawning/rewards |

```js
PowahEvents.energizingComplete(event => {
  if (event.recipeId.toString() === 'kubejs:upgrade_pickaxe') {
    event.copyComponentsFromInput(0)
  }
})
```
