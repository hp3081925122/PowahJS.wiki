# DataMaps (Coolants, Heat Sources, Magmator & Reactor Fuels)

[简体中文](DataMaps-zh)

All 4 DataMap registration events run in `server_scripts` and emit high-priority NeoForge DataMap JSONs automatically on server start and `/reload`.

---

## 1. Coolants — `PowahEvents.registerCoolants`

Controls liquid coolants (`powah:fluid_coolant`) and solid coolants (`powah:solid_coolant`).

| Method | Description |
| --- | --- |
| `event.addFluid(fluidOrTag, temperature)` | Register a fluid ID or `#fluid_tag`. Temperature must be in `[-273, 0]` (°C). |
| `event.removeFluid(fluidOrTag)` | Remove a fluid or `#tag` coolant entry. |
| `event.clearFluids()` | Clear all default Powah fluid coolants (`replace: true`). |
| `event.addSolid(itemOrTag, amount, temperature)` | Intuitive 3-argument overload (supports `#item_tag` and `amount > 64`). |
| `event.addSolid(stackOrSpec, temperature)` | Legacy `kjspowah`-compatible 2-arg overload (e.g. `'64x minecraft:ice'`). |
| `event.removeSolid(itemOrTag)` | Remove a solid coolant item or `#tag`. |
| `event.clearSolids()` | Clear all default Powah solid coolants (`replace: true`). |

```js
PowahEvents.registerCoolants(event => {
  event.addFluid('minecraft:water', -5)
  event.addSolid('minecraft:packed_ice', 120, -15)
  event.addSolid('#c:dusts/snow', 32, -8)
  event.removeSolid('minecraft:snowball')
})
```

---

## 2. Thermo Generator Heat Sources — `PowahEvents.registerHeatSource`

Controls block heat sources (`powah:block/heat_source`) and fluid heat sources (`powah:fluid/heat_source`).

| Method | Description |
| --- | --- |
| `event.addBlock(blockOrTag, temperature)` | Register a block ID or `#block_tag` with heat temperature. |
| `event.removeBlock(blockOrTag)` | Remove a block heat source. |
| `event.clearBlocks()` | Clear all default Powah block heat sources. |
| `event.addFluid(fluidOrTag, temperature)` | Register a fluid ID or `#fluid_tag` with heat temperature. |
| `event.removeFluid(fluidOrTag)` | Remove a fluid heat source. |
| `event.clearFluids()` | Clear all default Powah fluid heat sources. |

```js
PowahEvents.registerHeatSource(event => {
  event.addBlock('minecraft:magma_block', 1200)
  event.addBlock('#minecraft:campfires', 800)
  event.addFluid('minecraft:lava', 1500)
})
```

---

## 3. Magmator Fluid Fuels — `PowahEvents.registerMagmaticFluid`

Controls Magmator fuels (`powah:fluid/magmator_fuel`), measured in FE produced per `100 mB`.

| Method | Description |
| --- | --- |
| `event.add(fluidOrTag, energyPer100mB)` | Register a fluid ID or `#fluid_tag`. |
| `event.remove(fluidOrTag)` | Remove a Magmator fluid fuel. |
| `event.clearAll()` | Clear all default Powah Magmator fluid fuels. |

```js
PowahEvents.registerMagmaticFluid(event => {
  event.add('minecraft:lava', 12000)
  event.add('#c:lava', 12000)
})
```

---

## 4. Reactor Primary Fuels — `PowahEvents.registerReactorFuel`

Controls Reactor primary fuels (`powah:item/reactor_fuel`).

| Method | Description |
| --- | --- |
| `event.add(itemOrTag, fuelAmount, temperature)` | Intuitive 3-argument overload (supports `#item_tag` and `fuelAmount > 64`). |
| `event.add(stackOrSpec, temperature)` | Legacy `kjspowah`-compatible 2-arg overload (e.g. `'64x powah:uraninite'`). |
| `event.remove(itemOrTag)` | Remove a Reactor fuel item or `#tag`. |
| `event.clearAll()` | Clear all default Powah Reactor fuels. |

```js
PowahEvents.registerReactorFuel(event => {
  event.add('minecraft:nether_star', 500, 1200)
  event.add('#c:ingots/uranium', 120, 700)
})
```
