# 充能球配方与实时钩子

[English](Energizing-Recipes)

---

## 1. 充能球配方 Schema — `event.recipes.powah.energizing`

参数顺序为 `(ingredients, result, energy)`。Powah 充能球共有 **6 个输入槽**，若原料超过 6 个或能耗非正数，PowahJS 会在日志中自动输出告警。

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

## 2. 批量展开与全局能耗缩放

### `Powah.bulkEnergizing(event, unitIngredients, unitResult, unitEnergy, idPrefix[, maxSlots])`
按充能球 6 格输入槽上限（或自定义 `maxSlots`）自动展开 `1x..Nx` 批量充能配方，原料、产出数量与总能耗线性放大。返回实际生成的配方数量。

```js
ServerEvents.recipes(event => {
  // 自动生成 1x、2x、3x 配方（2 * 3 = 6 格上限）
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
按倍率批量缩放所有匹配的 `powah:energizing` 配方能耗（同时覆盖数据包原始配方与同轮 `ServerEvents.recipes` / `bulkEnergizing` 新增配方）。返回修改的配方数量。

```js
ServerEvents.recipes(event => {
  // 全部充能配方能耗翻倍
  Powah.scaleEnergizingEnergy(event, 2.0)

  // 或仅缩放指定配方
  Powah.scaleEnergizingEnergy(event, { output: 'powah:crystal_nitro' }, 1.5)
})
```

---

## 3. 充能条件与动态能耗钩子 — `PowahEvents.energizingCheck`

充能球匹配配方时触发：可调用 `event.cancel()` 按维度、天气或方块条件拦截，或通过 `event.setEnergy(fe)` 动态改写本次能耗。

| 成员 | 说明 |
| --- | --- |
| `event.level` / `event.pos` / `event.blockEntity` | 充能球所在世界、坐标与方块实体 |
| `event.dimension` | 所在维度 ID 字符串（如 `'minecraft:the_nether'`） |
| `event.recipeId` | 当前匹配到的配方 ID |
| `event.inputs` | 输入槽（1..6）物品副本列表 |
| `event.result` | 配方默认产出副本 |
| `event.energy` / `event.setEnergy(fe)` | 读取或覆写本次充能所需总 FE（最小为 `1`） |
| `event.cancel()` | 拦截本次充能 |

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

## 4. 充能完成与保留组件钩子 — `PowahEvents.energizingComplete`

充能球充满能量、即将清空输入槽并产出成品时触发。非常适合在工具/装备升级配方中保留附魔、自定义命名与数据组件。

| 成员 | 说明 |
| --- | --- |
| `event.level` / `event.pos` / `event.blockEntity` / `event.dimension` | 充能球上下文 |
| `event.recipeId` | 完成的配方 ID |
| `event.inputs` | 清空前的全部输入物品副本（保留完整 DataComponents/附魔） |
| `event.energyConsumed` | 本次实际消耗的总 FE |
| `event.result` / `event.setResult(stack)` | 读取或替换最终放入输出槽的成品 |
| `event.copyComponentsFromInput(index)` | 快捷将第 `index` 个输入物品的全部数据组件复制到成品上 |
| `event.cancel()` | 取消默认放入输出槽，自行处理产出逻辑 |

```js
PowahEvents.energizingComplete(event => {
  if (event.recipeId.toString() === 'kubejs:upgrade_pickaxe') {
    event.copyComponentsFromInput(0)
  }
})
```
