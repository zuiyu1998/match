# 10 经济：金币商店与随机奖励

> 覆盖系统：SYS-307、SYS-308
> 服务里程碑：M4（商店）、M7（随机奖励）
> 依赖：SYS-201 三维（金币）、SYS-002 存档、SYS-303 星级

## 1. 职责边界

**负责**：金币的收支记账、道具购买与库存；通关奖励的两层计算（保底 + 浮动）与保底计数器。

**不负责**：

- 金币在局内的**消费**（补给 SYS-202、道具使用 SYS-204）
- 奖励的落库（SYS-301/304 负责写进进度）
- 价格与掉落表的数值（配置）

一句话：**它算「这局能拿多少」，并把钱记到正确的账上。**

## 2. 数据结构

```rust
pub struct Inventory {
    pub items: HashMap<ItemId, u32>,   // 持有数量
}

pub struct RewardContext {
    pub stars: u8,
    pub first_clear: bool,
    pub level_seed: u64,
    pub career: CareerId,
    pub level: u32,
    pub pity_counter: u32,      // 连续未触发额外掉落的次数
}

pub struct RewardBundle {
    pub gold: u32,
    pub exp: u32,
    pub pieces: Vec<(GemKind, u8)>,
    pub relic: Option<RelicId>,
    pub souvenir: Option<SouvenirId>,
    pub chest: Option<ChestDrop>,
    pub pity_after: u32,
}
```

### 保底表（固定值）

| 奖励 | 保底 | 浮动 |
| --- | --- | --- |
| 金币 | `50 × stars` | `+0 ~ +40%` |
| 经验 | `100 + 50 × stars` | 无 |
| 棋子 | 按掉落表 | `20%` 额外 +1（不越级） |
| 遗物 | 指定关卡首通 | 无 |
| 纪念物 | 无 | 1★10% / 2★25% / 3★40% |
| 宝箱 | 无 | 3★ 时开 1 次：50–200 金币 或 1 个道具 |

## 3. 接口

```rust
// SYS-307
pub fn spend_gold(vitals: &mut Vitals, amount: i32) -> Result<(), SpendError>;
pub fn earn_gold(vitals: &mut Vitals, amount: u32);
pub fn buy(inv: &mut Inventory, vitals: &mut Vitals, id: ItemId) -> Result<(), ShopError>;
pub fn consume(inv: &mut Inventory, id: ItemId) -> Result<(), ShopError>;

// SYS-308
pub fn roll_rewards(ctx: &RewardContext) -> RewardBundle;
```

### 判定规则

- **浮动只在首通发放**：`first_clear == false` 时，`gold` 取保底值、`pieces` 只给掉落表、`chest`/`souvenir` 为 `None`。
- **随机数派生**：`rng = ChaCha8(hash(level_seed, level, first_clear))`，不用系统时间。同一关的首通结果可复现。
- **保底**：`pity_counter >= 6` → 本次额外棋子必定触发，计数器清零。

## 4. 时序

```text
通关 → SYS-303 算星 → SYS-308 roll_rewards（需要 stars、first_clear、seed）
     → 各项落库：金币 → Vitals.gold、经验 → SYS-301、棋子 → SYS-304
     → SYS-002 写存档
```

购买发生在 `RelicSelect` 状态（进关准备），**局内不可购买**。

## 5. 边界与异常

| 情况 | 处理 |
| --- | --- |
| 金币不足购买 | 返回 `NotEnoughGold`，不扣钱、不发货 |
| 金币归零 | 不判负（软失败），但 `spend_gold` 一律失败 |
| 库存 0 时消耗道具 | 返回 `OutOfStock`（正常流程不会发生，防御性） |
| 失败结算 | 只发 5 金币安慰奖，无浮动、无宝箱、不推进保底计数 |
| 同一关反复重打 | `first_clear == false`，只拿保底，无法刷浮动 |
| 首次通关但断线/崩溃 | 奖励在写存档前算好；写失败则整笔回滚，下次重算（seed 固定，结果一致） |
| 保底计数跨职业 | 全局共享一个计数器（玩家体感是「我运气不好」，不该分职业） |

## 6. 验收清单

**SYS-307**

- [ ] 购买扣钱、加库存；金币不足时不扣钱不加库存
- [ ] 各道具价格与设计文档一致（120/150/200/250/300/350）
- [ ] 金币扣到 0 时仍可继续游戏，但补给与购买被拒
- [ ] 库存与存档一致，重启不丢

**SYS-308**

- [ ] 3 星首通：金币 = 150，浮动在 150–210 之间
- [ ] 1 星首通：金币 = 50，浮动在 50–70 之间
- [ ] 经验**不浮动**：1★ = 150、3★ = 250
- [ ] 同一关同一 seed 跑两次，`RewardBundle` 完全一致
- [ ] 重玩只拿保底，`chest` 与 `souvenir` 为 `None`
- [ ] 连续 6 关未触发额外棋子 → 第 7 关必出，计数器归零
- [ ] 浮动掉的棋子等级不高于当前可得的最高级
- [ ] 失败奖励固定 5 金币，不推进保底

## 7. 待定

1. 宝箱（3 星）是否应该也有保底？当前**没有**，因为它是纯增益而非进度。
2. 金币是否设上限（如 9999）？当前不设，用 `i32`。
3. 道具是否允许「回购/退款」？当前不允许，避免存档与库存的复杂回滚。
