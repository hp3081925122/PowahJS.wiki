# PowahJS Wiki（简体中文）

[English](Home)

**PowahJS** 是面向 **Powah! (Rearchitected)** 的全功能 KubeJS 附属模组，支持 **Minecraft 1.21.1 NeoForge** 与 **Minecraft 26.1.2 NeoForge**（两版本脚本 API 100% 一致）。

## 核心特性总览

- **6 大 DataMap 增强注册（`server_scripts`）**：统一支持液体/固体冷却剂、热力发电机热源方块与热源流体、岩浆发电机流体燃料、反应堆主燃料的增删改与 `clearAll` 清空，全面支持 `#标签` 与直观三参写法。
- **充能球配方与批量工具**：原生 `event.recipes.powah.energizing(inputs, result, energy)` Schema、`Powah.bulkEnergizing(...)` 自动按 6 格上限展开 1x..6x 批量配方、`Powah.scaleEnergizingEnergy(...)` 批量缩放能耗，以及 `energizingCheck` / `energizingComplete` 实时钩子（内置 `copyComponentsFromInput` 一键保留附魔与数据组件）。
- **可热重载的自定义机制与 JEI 展示**：
  - `PowahEvents.registerReactorCatalysts` — 自定义反应堆红石槽/碳槽催化剂，支持禁用默认红石或熔炉燃料。
  - `PowahEvents.registerEnderExtenders` — 将任意物品或 `#标签` 注册为末影单元扩容模块。
  - `PowahEvents.registerEntityTransforms` — 自定义手持物品右键生物转化，支持单独关闭 Powah 原版 3 个右键转化。
  - 以上 3 类规则均支持 `/reload` 热重载同步至客户端，并在 JEI 中实时刷新独立展示分类。
- **运行时钩子与 `Powah.*` 全局工具**：
  - `PowahEvents.solarGeneration` — 按维度、高度、天气、等级动态调整太阳能板发电倍率或强制开关。
  - `PowahEvents.chargeableItems` — 桥接 Powah 原生无线充电事件，将自定义容器/饰品加入充电队列。
  - `Powah.*` — 读写任意玩家末影电网 12 个频道（`0..11`）的存电与容量上限、只读查询全部 DataMap 与配置。

## 前置依赖

- **KubeJS**（1.21.1 NeoForge 使用 KubeJS 7；26.1.2 NeoForge 使用 KubeJS 8）
- **Powah! (Rearchitected)**
- **JEI** *（可选：启用自定义催化剂、末影扩容与右键生物转化的 JEI 展示分类）*

## 快速上手（`kubejs/server_scripts/powah_example.js`）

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
