# DataMap 增强注册（冷却剂 / 热源 / 燃料）

[English](DataMaps)

以下 4 个事件均在 `server_scripts` 中监听，会在服务端启动与 `/reload` 时自动生成高优先级 NeoForge DataMap JSON。

---

## 1. 冷却剂 — `PowahEvents.registerCoolants`

控制液体冷却剂与固体冷却剂：

| 方法 | 说明 |
| --- | --- |
| `event.addFluid(fluidOrTag, temperature)` | 注册液体冷却剂（支持流体 ID 或 `#流体标签`），温度范围为 `[-273, 0]` °C。 |
| `event.removeFluid(fluidOrTag)` | 移除指定液体冷却剂或标签。 |
| `event.clearFluids()` | 清空 Powah 默认全部液体冷却剂（`replace: true`）。 |
| `event.addSolid(itemOrTag, amount, temperature)` | 直观三参注册固体冷却剂（支持 `#物品标签` 与超过 64 的任意冷却量）。 |
| `event.addSolid(stackOrSpec, temperature)` | 兼容旧版 `kjspowah` 两参写法（如 `'64x minecraft:ice'`）。 |
| `event.removeSolid(itemOrTag)` | 移除指定固体冷却剂或标签。 |
| `event.clearSolids()` | 清空 Powah 默认全部固体冷却剂（`replace: true`）。 |

```js
PowahEvents.registerCoolants(event => {
  event.addFluid('minecraft:water', -5)
  event.addSolid('minecraft:packed_ice', 120, -15)
  event.addSolid('#c:dusts/snow', 32, -8)
  event.removeSolid('minecraft:snowball')
})
```

---

## 2. 热力发电机热源 — `PowahEvents.registerHeatSource`

| 方法 | 说明 |
| --- | --- |
| `event.addBlock(blockOrTag, temperature)` | 注册热源方块（支持方块 ID 或 `#方块标签`）。 |
| `event.removeBlock(blockOrTag)` | 移除热源方块。 |
| `event.clearBlocks()` | 清空 Powah 默认全部热源方块。 |
| `event.addFluid(fluidOrTag, temperature)` | 注册热源流体（支持流体 ID 或 `#流体标签`）。 |
| `event.removeFluid(fluidOrTag)` | 移除热源流体。 |
| `event.clearFluids()` | 清空 Powah 默认全部热源流体。 |

```js
PowahEvents.registerHeatSource(event => {
  event.addBlock('minecraft:magma_block', 1200)
  event.addBlock('#minecraft:campfires', 800)
  event.addFluid('minecraft:lava', 1500)
})
```

---

## 3. 岩浆发电机燃料 — `PowahEvents.registerMagmaticFluid`

单位为每 `100 mB` 流体产出的 FE 电量：

| 方法 | 说明 |
| --- | --- |
| `event.add(fluidOrTag, energyPer100mB)` | 注册岩浆发电机流体燃料（支持流体 ID 或 `#流体标签`）。 |
| `event.remove(fluidOrTag)` | 移除指定燃料。 |
| `event.clearAll()` | 清空 Powah 默认全部岩浆发电机燃料。 |

```js
PowahEvents.registerMagmaticFluid(event => {
  event.add('minecraft:lava', 12000)
  event.add('#c:lava', 12000)
})
```

---

## 4. 反应堆主燃料 — `PowahEvents.registerReactorFuel`

| 方法 | 说明 |
| --- | --- |
| `event.add(itemOrTag, fuelAmount, temperature)` | 直观三参注册反应堆主燃料（支持 `#物品标签` 与超过 64 的任意燃料值）。 |
| `event.add(stackOrSpec, temperature)` | 兼容旧版 `kjspowah` 两参写法（如 `'64x powah:uraninite'`）。 |
| `event.remove(itemOrTag)` | 移除指定反应堆燃料。 |
| `event.clearAll()` | 清空 Powah 默认全部反应堆燃料。 |

```js
PowahEvents.registerReactorFuel(event => {
  event.add('minecraft:nether_star', 500, 1200)
  event.add('#c:ingots/uranium', 120, 700)
})
```
