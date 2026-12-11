# PowahJS Wiki

[简体中文](Home-zh)

**PowahJS** is a comprehensive KubeJS addon for **Powah! (Rearchitected)** on **Minecraft 1.21.1 NeoForge** and **Minecraft 26.1.2 NeoForge**.

## Feature Overview

- **Enhanced DataMap Registration (`server_scripts`)**: Register, remove, or clear all entries for liquid/solid coolants, Thermo Generator heat sources (blocks & fluids), Magmator fluid fuels, and Reactor primary fuels — with full `#tag` support and intuitive 3-argument overloads.
- **Energizing Orb Recipes & Bulk Helpers**: Native `event.recipes.powah.energizing(inputs, result, energy)` schema, `Powah.bulkEnergizing(...)` auto 1x..6x batch expansion, `Powah.scaleEnergizingEnergy(...)` global/filtered energy scaling, plus `energizingCheck` and `energizingComplete` runtime hooks (including `copyComponentsFromInput` to preserve enchantments/components).
- **Hot-Reloadable Custom Mechanics & JEI Integration**:
  - `PowahEvents.registerReactorCatalysts` — Custom Redstone/Carbon slot catalysts and optional vanilla default disabling.
  - `PowahEvents.registerEnderExtenders` — Turn any item or `#tag` into an Ender Network capacity extender.
  - `PowahEvents.registerEntityTransforms` — Custom item right-click entity transforms (plus toggles to disable Powah's 3 vanilla transforms).
  - All 3 mechanics sync to clients on join and `/reload` and render live in dedicated JEI categories.
- **Runtime Hooks & Global `Powah.*` Utilities**:
  - `PowahEvents.solarGeneration` — Dynamic Solar Panel multiplier / toggle by dimension, Y-level, weather, or tier.
  - `PowahEvents.chargeableItems` — Bridge to Powah's `ChargeableItemsEvent` for custom wireless charging slots.
  - `Powah.*` — Read/write any player's 12 Ender Network channels (`0..11`), query Powah DataMaps, and inspect `PowahConfig`.

## Requirements

- **KubeJS** (KubeJS 7 on 1.21.1 NeoForge / KubeJS 8 on 26.1.2 NeoForge)
- **Powah! (Rearchitected)**
- **JEI** *(optional — enables custom JEI categories with `/reload` live refresh)*

## Quick Start (`kubejs/server_scripts/powah_example.js`)

```js
ServerEvents.recipes(event => {
  event.recipes.powah.energizing(
    ['minecraft:iron_ingot', 'minecraft:redstone'],
    'minecraft:gold_ingot',
    10000
  )

  Powah.bulkEnergizing(
    event,
    ['minecraft:iron_ingot', 'minecraft:gold_ingot'],
    Item.of('powah:steel_energized', 2),
    10000,
    'kubejs:energized_steel_bulk'
  )
})

PowahEvents.registerReactorCatalysts(event => {
  event.addRedstone('minecraft:glowstone_dust', 25, 140)
  event.addCarbon('#minecraft:coals', 200, 180)
})
```
