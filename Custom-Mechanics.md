# Custom Mechanics & JEI Integration

[简体中文](Custom-Mechanics-zh)

All 3 events below run in `server_scripts`, support `/reload` hot-reloading, sync automatically to connected clients, and display in dedicated **JEI** categories.

---

## 1. Custom Reactor Catalysts — `PowahEvents.registerReactorCatalysts`

Add custom items or `#tags` to the Reactor's **Redstone slot (slot 3)** and **Carbon slot (slot 2)**, or disable Powah's vanilla default Redstone / furnace-fuel behavior.

| Method | Description |
| --- | --- |
| `event.addRedstone(itemOrTag, amount[, temperature])` | Add a Redstone slot catalyst (default bonus temperature: `120` °C). |
| `event.disableDefaultRedstone()` | Disable Powah's default Redstone dust/block catalysts. |
| `event.addCarbon(itemOrTag, amount[, temperature])` | Add a Carbon slot catalyst (default bonus temperature: `180` °C). |
| `event.disableDefaultCarbon()` | Disable Powah's default furnace-fuel carbon catalysts. |

```js
PowahEvents.registerReactorCatalysts(event => {
  event.addRedstone('minecraft:glowstone_dust', 25, 140)
  event.addCarbon('#minecraft:coals', 200, 180)
  // event.disableDefaultRedstone()
  // event.disableDefaultCarbon()
})
```

---

## 2. Custom Ender Network Extenders — `PowahEvents.registerEnderExtenders`

Allow any item or `#item_tag` to be inserted into an Ender Cell's extender slot (slot 0) to expand the active channel's capacity (and optionally inject initial FE).

| Method | Description |
| --- | --- |
| `event.add(itemOrTag, capacity)` | Register an extender adding `capacity` FE (0 initial stored FE). |
| `event.add(itemOrTag, capacity, initialEnergy)` | Register an extender adding `capacity` FE and `initialEnergy` stored FE. |

```js
PowahEvents.registerEnderExtenders(event => {
  event.add('minecraft:ender_pearl', 500000)
  event.add('minecraft:nether_star', 50000000, 10000000)
})
```

---

## 3. Custom Entity Right-Click Transforms — `PowahEvents.registerEntityTransforms`

Register custom "right-click entity with item to transform" rules (just like Powah's Aerial Pearl / Binding Card / Lens of Ender), and optionally disable Powah's 3 built-in transforms individually.

| Method | Description |
| --- | --- |
| `event.add(id, inputItemOrTag, targetEntityOrTag, outputItem)` | Returns a chainable `TransformBuilder`. |
| `.killTarget(boolean)` | Whether to kill the target entity on transform (default `true`). |
| `.consumeInput(boolean)` | Whether to consume 1 input item in non-Creative mode (default `true`). |
| `.copyBoundPlayer(boolean)` | Copy `powah:bound_player` component from input to output (default `false`). |
| `.sound(soundEventId)` | Play a custom sound effect on transform. |
| `event.disableVanillaAerialPearl()` | Disable vanilla Aerial Pearl on Zombie/Husk -> Player Aerial Pearl. |
| `event.disableVanillaBindingCard()` | Disable vanilla Binding Card on Enderman/Endermite -> Dimensional Binding Card. |
| `event.disableVanillaLensOfEnder()` | Disable vanilla Photoelectric Pane on Enderman/Endermite -> Lens of Ender. |

```js
PowahEvents.registerEntityTransforms(event => {
  event.add('blaze_core', 'minecraft:iron_ingot', 'minecraft:blaze', Item.of('minecraft:blaze_rod', 2))
    .killTarget(true)
    .consumeInput(true)
    .sound('minecraft:entity.blaze.shoot')

  // event.disableVanillaAerialPearl()
})
```
