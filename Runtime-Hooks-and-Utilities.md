# Runtime Hooks & `Powah.*` Global Utilities

[简体中文](Runtime-Hooks-and-Utilities-zh)

---

## 1. Solar Panel Generation Hook — `PowahEvents.solarGeneration`

Dynamically adjust Solar Panel generation per tick or toggle whether it can generate based on dimension, altitude, weather, tier, or Lens of Ender.

| Member | Description |
| --- | --- |
| `event.level` / `event.pos` / `event.blockEntity` / `event.dimension` | Solar Panel context |
| `event.tier` / `event.tierName` | `Tier` enum (`STARTER..NITRO`) and lowercase tier name (e.g. `'nitro'`) |
| `event.canSeeSky` / `event.hasLensOfEnder` | Sky visibility and Lens of Ender status |
| `event.baseGeneration` | Configured base FE/t |
| `event.canGenerate` / `event.setCanGenerate(allow)` | Get or override whether generation is allowed |
| `event.generation` / `event.setGeneration(fePerTick)` | Get or override FE/t (clamped `>= 0`) |
| `event.setMultiplier(multiplier)` | Multiply current FE/t (clamped `>= 0`) |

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

## 2. Wireless Charging Queue Hook — `PowahEvents.chargeableItems`

Bridges Powah's native `ChargeableItemsEvent` so extra inventory slots or curio/accessory stacks can be charged wirelessly by Player Transmitters.

| Method | Description |
| --- | --- |
| `event.player` | Player currently receiving wireless charging |
| `event.addStack(itemStack)` | Append a single `ItemStack` to the wireless charging queue |
| `event.addStacks(collection)` | Append multiple `ItemStack`s |
| `event.nativeEvent` | Underlying Powah `ChargeableItemsEvent` *(on 26.1.2 also supports `addItemAccess` / `addSource`)* |

---

## 3. Global `Powah.*` Utilities

### Ender Network 12-Channel API (`channel` in `0..11`)

`levelOrServer` accepts `ServerLevel`, `MinecraftServer`, or `Player`; `playerOrUuid` accepts `Player`, `UUID`, or UUID string.

| Method | Description |
| --- | --- |
| `Powah.getEnderEnergy(levelOrServer, playerOrUuid, channel)` | Current stored FE on the channel |
| `Powah.getEnderCapacity(levelOrServer, playerOrUuid, channel)` | Current capacity (FE) on the channel |
| `Powah.setEnderCapacity(levelOrServer, playerOrUuid, channel, capacity)` | Set channel capacity and mark dirty |
| `Powah.addEnderCapacity(levelOrServer, playerOrUuid, channel, delta)` | Add/subtract capacity, returns new capacity |
| `Powah.setEnderEnergy(levelOrServer, playerOrUuid, channel, stored)` | Set stored FE (clamped to `[0, capacity]`) |
| `Powah.insertEnderEnergy(levelOrServer, playerOrUuid, channel, amount)` | Insert FE, returns actual FE inserted |
| `Powah.extractEnderEnergy(levelOrServer, playerOrUuid, channel, amount)` | Extract FE, returns actual FE extracted |

### Read-Only DataMap & Config Queries

| Method | Description |
| --- | --- |
| `Powah.getHeatSource(blockOrFluidOrId)` | Heat source temperature (or `0` if unregistered) |
| `Powah.getFluidCoolant(fluidOrId)` | Fluid coolant temperature in °C (or `null`) |
| `Powah.getSolidCoolant(itemOrId)` | `SolidCoolantConfig` (`amount` and `temperature`) |
| `Powah.getMagmatorFuel(fluidOrId)` | FE per 100 mB (or `0`) |
| `Powah.getReactorFuel(itemOrId)` | `ReactorFuel` (`fuelAmount` and `temperature`, or `null`) |
| `Powah.getConfig()` | Active `PowahConfig` instance |
