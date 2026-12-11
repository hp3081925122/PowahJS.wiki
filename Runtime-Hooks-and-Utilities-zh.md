# 运行时钩子与 `Powah.*` 全局工具

[English](Runtime-Hooks-and-Utilities)

---

## 1. 太阳能板发电判定钩子 — `PowahEvents.solarGeneration`

按维度、Y 高度、天气、等级或末影透镜状态动态调整太阳能板每刻发电量或强制开关发电。

| 成员 | 说明 |
| --- | --- |
| `event.level` / `event.pos` / `event.blockEntity` / `event.dimension` | 太阳能板上下文 |
| `event.tier` / `event.tierName` | 等级枚举（`STARTER..NITRO`）与小写等级名（如 `'nitro'`） |
| `event.canSeeSky` / `event.hasLensOfEnder` | 是否可见天空、是否安装了末影透镜 |
| `event.baseGeneration` | 配置中的基础每刻发电量（FE/t） |
| `event.canGenerate` / `event.setCanGenerate(allow)` | 读取或强制覆盖是否允许发电 |
| `event.generation` / `event.setGeneration(fePerTick)` | 读取或直接设置 FE/t（自动下限为 `0`） |
| `event.setMultiplier(multiplier)` | 按倍率缩放当前发电量（自动下限为 `0`） |

```js
PowahEvents.solarGeneration(event => {
  if (event.dimension === 'minecraft:the_end') {
    event.setCanGenerate(true)
    event.setMultiplier(2.0)
  } else if (event.pos.y >= 160) {
    event.setMultiplier(1.5)
  }
})
```

---

## 2. 无线充电队列钩子 — `PowahEvents.chargeableItems`

桥接 Powah 原生 `ChargeableItemsEvent`，将自定义容器或饰品栏中的物品加入玩家能量发射器的无线充电队列。

| 方法 | 说明 |
| --- | --- |
| `event.player` | 当前正在接受无线充电的玩家 |
| `event.addStack(itemStack)` | 向充电队列追加单个待充电物品 |
| `event.addStacks(collection)` | 批量追加多个待充电物品 |
| `event.nativeEvent` | 底层 Powah `ChargeableItemsEvent` 对象 *（26.1.2 额外支持 `addItemAccess` / `addSource`）* |

---

## 3. `Powah.*` 全局工具

### 末影能量网络 12 频道 API（`channel` 取值 `0..11`）

`levelOrServer` 支持传入 `ServerLevel`、`MinecraftServer` 或 `Player`；`playerOrUuid` 支持传入 `Player`、`UUID` 或 UUID 字符串。

| 方法 | 说明 |
| --- | --- |
| `Powah.getEnderEnergy(levelOrServer, playerOrUuid, channel)` | 读取当前存电量（FE） |
| `Powah.getEnderCapacity(levelOrServer, playerOrUuid, channel)` | 读取当前容量上限（FE） |
| `Powah.setEnderCapacity(levelOrServer, playerOrUuid, channel, capacity)` | 设置容量上限并标记存档保存 |
| `Powah.addEnderCapacity(levelOrServer, playerOrUuid, channel, delta)` | 增减容量上限（正数扩容，负数缩容），返回最新容量 |
| `Powah.setEnderEnergy(levelOrServer, playerOrUuid, channel, stored)` | 设置当前存电量（自动钳制在 `[0, capacity]`） |
| `Powah.insertEnderEnergy(levelOrServer, playerOrUuid, channel, amount)` | 注入能量，返回实际充入 FE |
| `Powah.extractEnderEnergy(levelOrServer, playerOrUuid, channel, amount)` | 抽取能量，返回实际抽取 FE |

### DataMap 与配置只读查询

| 方法 | 说明 |
| --- | --- |
| `Powah.getHeatSource(blockOrFluidOrId)` | 查询方块/流体热源温度（未注册返回 `0`） |
| `Powah.getFluidCoolant(fluidOrId)` | 查询液体冷却剂温度 °C（未注册返回 `null`） |
| `Powah.getSolidCoolant(itemOrId)` | 查询固体冷却剂 `SolidCoolantConfig`（含 `amount` 与 `temperature`） |
| `Powah.getMagmatorFuel(fluidOrId)` | 查询岩浆发电机每 100 mB 发电量（未注册返回 `0`） |
| `Powah.getReactorFuel(itemOrId)` | 查询反应堆主燃料 `ReactorFuel`（含 `fuelAmount` 与 `temperature`，未注册返回 `null`） |
| `Powah.getConfig()` | 获取当前运行时 `PowahConfig` 配置对象 |
