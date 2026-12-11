# 自定义机制与 JEI 展示

[English](Custom-Mechanics)

以下 3 类事件均在 `server_scripts` 中监听，支持 `/reload` 热重载、自动网络同步至客户端，并在 **JEI** 中提供独立展示分类且随重载实时刷新。

---

## 1. 自定义反应堆催化剂 — `PowahEvents.registerReactorCatalysts`

为反应堆的**红石槽（3 号槽）**与**碳槽（2 号槽）**注册自定义物品或 `#标签` 催化剂，并支持关闭 Powah 原版默认红石或熔炉燃料行为。

| 方法 | 说明 |
| --- | --- |
| `event.addRedstone(itemOrTag, amount[, temperature])` | 注册红石槽催化剂（默认附加温度 `120` °C）。 |
| `event.disableDefaultRedstone()` | 禁用反应堆红石槽默认红石催化剂。 |
| `event.addCarbon(itemOrTag, amount[, temperature])` | 注册碳槽催化剂（默认附加温度 `180` °C）。 |
| `event.disableDefaultCarbon()` | 禁用反应堆碳槽默认熔炉燃料行为。 |

```js
PowahEvents.registerReactorCatalysts(event => {
  event.addRedstone('minecraft:glowstone_dust', 25, 140)
  event.addCarbon('#minecraft:coals', 200, 180)
  // event.disableDefaultRedstone()
  // event.disableDefaultCarbon()
})
```

---

## 2. 自定义末影电网扩容模块 — `PowahEvents.registerEnderExtenders`

将任意物品或 `#物品标签` 注册为末影单元 0 号槽扩容模块，放入后自动为当前频道扩容并可选附带初始存电。

| 方法 | 说明 |
| --- | --- |
| `event.add(itemOrTag, capacity)` | 注册仅扩容的物品/标签（初始存电为 0）。 |
| `event.add(itemOrTag, capacity, initialEnergy)` | 注册扩容并附带初始注入能量（FE）的物品/标签。 |

```js
PowahEvents.registerEnderExtenders(event => {
  event.add('minecraft:ender_pearl', 500000)
  event.add('minecraft:nether_star', 50000000, 10000000)
})
```

---

## 3. 自定义物品右键生物转化 — `PowahEvents.registerEntityTransforms`

注册类似 Powah 气动珍珠/跨维度绑定卡/末影透镜的「手持物品右键生物转化」规则，并可单独关闭 Powah 原版 3 个右键转化。

| 方法 | 说明 |
| --- | --- |
| `event.add(id, inputItemOrTag, targetEntityOrTag, outputItem)` | 注册转化规则，返回链式构建器。 |
| `.killTarget(boolean)` | 转化后是否击杀目标生物（默认 `true`）。 |
| `.consumeInput(boolean)` | 非创造模式下是否消耗 1 个输入物品（默认 `true`）。 |
| `.copyBoundPlayer(boolean)` | 是否复制输入物品上的 `powah:bound_player` 绑定玩家组件（默认 `false`）。 |
| `.sound(soundEventId)` | 转化成功时播放的音效 ID。 |
| `event.disableVanillaAerialPearl()` | 禁用原版「气动珍珠右键僵尸/尸壳 -> 玩家气动珍珠」。 |
| `event.disableVanillaBindingCard()` | 禁用原版「绑定卡右键末影人/末影螨 -> 跨维度绑定卡」。 |
| `event.disableVanillaLensOfEnder()` | 禁用原版「光电板右键末影人/末影螨 -> 末影透镜」。 |

```js
PowahEvents.registerEntityTransforms(event => {
  event.add('blaze_core', 'minecraft:iron_ingot', 'minecraft:blaze', Item.of('minecraft:blaze_rod', 2))
    .killTarget(true)
    .consumeInput(true)
    .sound('minecraft:entity.blaze.shoot')

  // event.disableVanillaAerialPearl()
})
```
