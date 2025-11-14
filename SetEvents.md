
# 套装事件（Set Effects ≥1.0.5）

Set Effects 主要通过 **事件系统** 实现套装的创建与修改。目前在服务端和客户端均提供了相应的事件支持。

---

## 一、服务端事件

### 1. 注册事件（`registry`）

这是注册新套装的核心事件，仅包含一个 `create` 方法。

#### 方法签名
```javascript
event.create(items, setId)
```

- **`items`**：物品列表，支持以下两种格式：
  - 物品 ID（如 `"minecraft:leather_boots"`）
  - 标签（如 `"#forge:armors"`）  
  > ⚠️ 不支持 `Item.of()` 格式。
- **`setId`**：套装 ID，**必须包含命名空间**（如 `example:netherite_set`）。若未指定，则默认使用 `kubejs:` 命名空间。

#### 示例
```javascript
SetEvents.registry(event => {
  event.create(["minecraft:leather_boots"], "kubejs:id")
})
```

创建后可直接进行**链式调用**，添加各种效果：

```javascript
SetEvents.registry(event => {
  event.create([
    "netherite_helmet",
    "netherite_chestplate",
    "netherite_leggings",
    "netherite_boots"
  ], "example:netherite_set")
    .addPotionEffect("fire_resistance", 0, false, false)
    .addPotionEffect("resistance", 0, false, false)
    .addAttribute(
      "minecraft:generic.armor_toughness",
      KLUtils.genUUID("netherite_set"),
      4.0,
      "addition"
    )
    .injectFallFunc((event, set) => {
      event.setDistance(event.getDistance() * 0.5);
    });
});
```

---

### 2. 修改事件（`modification`）

用于对已注册的套装进行动态修改。

#### 提供的方法
| 方法 | 说明 |
|------|------|
| `getMaps()` | 获取所有套装的映射（`SetsMap`） |
| `getSet(setId)` | 通过套装 ID 获取对应套装对象，支持链式调用修改属性 |
| `getSetsFromItem(itemId)` | 通过物品 ID 获取所有包含该物品的套装 |

#### 示例
```javascript
SetEvents.modification(event => {
  const netheriteSet = event.getSet("example:netherite_set");
  if (netheriteSet) {
    netheriteSet.addAttribute("minecraft:generic.max_health", ..., 10.0, "addition");
  }

  const setsWithSword = event.getSetsFromItem("minecraft:diamond_sword");
});
```

---

### 3. 配置事件（`config`）

用于设置 Set Effects 的全局行为和规则。

#### 基本结构
```javascript
SetEvents.config(event => {
  const { config } = event; // 或使用 event.getConfig()
});
```

#### 全局规则配置
```javascript
config.setEnableEquipmentRange('all'); 
// 可选值：'weapon', 'armor', 'curios', 'all'

config.setEnableLivingToTriggerSetEffects(false); 
// true：所有 LivingEntity 可触发；false：仅玩家可触发

config.setEnableTickLogic(false); 
// true：启用 tick 逻辑；false：禁用 tick 逻辑
```

#### 黑/白名单机制

用于控制特定物品或标签**仅在指定装备栏位生效**，防止误判（例如手持盔甲不应视为穿戴）。

##### 方法签名
```javascript
config.addWhitelist(itemOrTag, slotType);
config.addBlacklist(itemOrTag, slotType);
```
- **`itemOrTag`**：物品 ID 或标签（如 `"minecraft:iron_chestplate"` 或 `"#forge:tools"`）
- **`slotType`**：生效栏位，可选值：`"weapon"`、`"armor"`、`"curios"`


##### 示例
```javascript
SetEvents.config(event => {
  const { config } = event;
  // 仅当 '#forge:armors' 出现在 armor 栏时才计入套装
  config.addWhitelist("#forge:armors", "armor");
  // 禁止剑类在 armor 栏被识别为套装部件
  config.addBlacklist("#minecraft:swords", "armor");
});
```

---

## 二、客户端事件（Tooltip 控制）

客户端功能通过 `SetTooltipEvents` 实现，需先导入：

```javascript
const SetTooltipEvents = ContentPacks.getShared(
  'client',
  'com.whisent.seteffects.client.SetTooltipEvents'
);
```

### 1. Tooltip 显示事件

提供三种触发条件的 Tooltip 注册方式：

| 事件 | 触发条件 |
|------|--------|
| `SetTooltipEvents.shift(setId, callback)` | 按住 Shift 时显示 |
| `SetTooltipEvents.unshift(setId, callback)` | 未按 Shift 时显示 |
| `SetTooltipEvents.always(setId, callback)` | 始终显示 |

#### 回调参数
```javascript
SetTooltipEvents.shift('example:diamond_set', (event) => {
  const { item, text, count, advance, set, util } = event;
});
```

| 参数 | 说明 |
|------|------|
| `item` | 当前物品（KubeJS 原生） |
| `text` | Tooltip 行列表（可直接 push） |
| `count` | 当前已装备的套装件数 |
| `advance` | 是否为高级提示（KubeJS 原生） |
| `set` | 套装 ID（字符串） |
| `util` | 辅助工具对象（见下文） |

---

### 2. `util` 工具方法

#### (1) `createAttributeTooltip`
```javascript
util.createAttributeTooltip(text, lineIndex, attribute, value, color, additionalText, asPercentage)
```
- `text`: `event.text`
- `lineIndex`: 插入到第几行（从 0 开始）
- `attribute`: 属性 ID（如 `"generic.attack_damage"`）
- `value`: 数值
- `color`: 颜色（`null` 使用默认：增益蓝 / 减益红）
- `additionalText`: 额外文本（`Text.of(...)` 或 `null`）
- `asPercentage`: 是否以百分比显示（`true` → `+20%`）

#### (2) `createPotionEffectTooltip`
```javascript
util.createPotionEffectTooltip(text, lineIndex, effect, amplifier, color, additionalText)
```
- `amplifier`: 药水等级（I 级 = `0`，II 级 = `1`）

#### (3) `transformToRoman`
```javascript
let roman = util.transformToRoman(4); // 返回 "IV"
```

---

### 3. Tooltip 隐藏事件（`modify`）

用于隐藏特定物品或套装的 Tooltip。

#### 方法
```javascript
SetTooltipEvents.modify(event => {
  // 隐藏某类物品的套装提示
  event.hideItemTooltip("#minecraft:swords", "shift", true);

  // 隐藏某个套装的所有提示
  event.hideSetTooltip("example:heavy_iron_set", "shift", true);
});
```

- 第三个参数为 `true` 表示**启用隐藏**，`false` 则取消隐藏。
