# 06 三维状态与胜负判定

> 覆盖系统：SYS-201、SYS-202、SYS-203
> 服务里程碑：M5
> 依赖：SYS-110 积分、SYS-109 障碍、SYS-105 消除

## 1. 职责边界

**负责**：体力 / 心情 / 金币的增减与夹取；补给（喝咖啡 / 散心）；四条判定的优先级与失败原因码。

**不负责**：

- 金币的跨关持久化（SYS-002 存档、SYS-307 经济）
- 三维条的显示（SYS-403 只读 `Vitals`，靠 `VitalChanged` 驱动）
- 关卡目标积分的设定（SYS-001 配置）

一句话：**它决定「这一关还能不能继续打下去」，以及「输了是因为什么」。**

## 2. 数据结构

```rust
#[derive(Clone, Copy, Debug)]
pub struct Vitals {
    pub stamina: i16,   // 0..=100
    pub mood: i16,      // 0..=100
    pub gold: i32,      // >=0，跨关继承
}

#[derive(Clone, Copy, PartialEq, Eq)]
pub enum VitalKind { Stamina, Mood, Gold }

#[derive(Clone, Copy, PartialEq, Eq)]
pub enum LoseReason { OutOfMoves, Exhausted, BurnedOut }

pub struct LevelOutcome {
    pub won: bool,
    pub reason: Option<LoseReason>,
    pub points: u32,
    pub target: u32,
}
```

### 常量表（集中在一处，禁止散落）

```rust
const TURN_STAMINA: i16   = -2;   // 每回合
const PER_5_TILES: i16    = -1;   // 每消除 5 格
const FATIGUE_TURN: i16   = -5;   // 每格疲惫
const REJECT_MOOD: i16    = -2;   // 无效交换
const DISTRACT_MOOD: i16  = -5;   // 分心触发
const BACKLOG_MOOD: i16   = -2;   // 积压每格
const BACKLOG_GOLD: i32   = -3;
const CASCADE_MOOD: i16   = 6;    // 连锁 >=3
const CASCADE_GOLD: i32   = 10;
const SPECIAL_MOOD: i16   = 4;    // 生成特殊棋子
const COMBO_MOOD: i16     = 10;
const COMBO_GOLD: i32     = 15;
const SHUFFLE_MOOD: i16   = -8;
const SUPPLY_COST: i32    = 60;
const SUPPLY_GAIN: i16    = 30;
const SUPPLY_LIMIT: u8    = 2;
```

## 3. 接口

```rust
// SYS-201
pub fn apply(v: &mut Vitals, kind: VitalKind, delta: i32, cause: VitalCause) -> VitalChanged;
pub fn clamp_all(v: &mut Vitals);   // stamina/mood 0..=100，gold >=0

// SYS-202
pub enum SupplyKind { Coffee, Rest }
pub enum SupplyError { NotEnoughGold, LimitReached, AlreadyFull }
pub fn supply(v: &mut Vitals, kind: SupplyKind, used: &mut [u8; 2]) -> Result<VitalChanged, SupplyError>;

// SYS-203
pub fn judge(run: &LevelRun) -> Option<LevelOutcome>;
```

### 判定顺序（不可调整）

| 顺序 | 条件 | 结果 |
| --- | --- | --- |
| 1 | `stamina <= 0` | 失败 `Exhausted` |
| 2 | `mood <= 0` | 失败 `BurnedOut` |
| 3 | `points >= target` | 胜利 |
| 4 | `moves_left == 0` | 失败 `OutOfMoves` |
| 5 | 其余 | 继续 |

**硬线优先于胜利。** 同帧既达标又累倒 → 判失败。理由写在设计文档 §6.6：宁可严一点，也不能出现「通关了但人倒了」。

### 教学豁免

```rust
fn vitals_enabled(level_index: u32) -> bool { level_index > 2 }
```

前两关（每职业第 1、2 关）三维**照常结算、照常显示**，但第 1、2 条判定被跳过。用 `level_index` 而不是 `career_progress` 判断，避免「重玩第 1 关时意外解除豁免」。

## 4. 时序

```text
settle_vitals（每回合一次）：
  1. 体力 += TURN_STAMINA
  2. 体力 += PER_5_TILES × (本回合消除格数 / 5)
  3. 体力 += FATIGUE_TURN × 场上疲惫格数
  4. 心情/金币 += 连锁、特殊棋子、组合的奖励
  5. clamp_all
  6. 逐项发 VitalChanged
→ check_level_state（判胜负）
```

「本回合消除格数」由 SYS-105 累计到 `LevelRun.cleared_this_turn`，结算后清零。**道具造成的消除也计入**——因为那确实消耗了体力。

## 5. 边界与异常

| 情况 | 处理 |
| --- | --- |
| 体力已 1，本回合又要扣 6 | 夹到 0 并发 `VitalChanged`，不出现负数 |
| 金币 0 时点补给 | 返回 `NotEnoughGold`，不扣钱、不消耗次数 |
| 心情 100 时点散心 | 返回 `AlreadyFull`，不扣钱（避免手滑浪费 60 金币） |
| 补给次数用尽 | 返回 `LimitReached`，按钮置灰 |
| 教学关内三维归零 | 不判负，但数值停在 0，HUD 显示 0（玩家的确「累了」，只是不结束） |
| 失败与胜利同帧 | 按顺序表处理，失败优先 |
| 存档里没有 `gold` | 迁移时补默认值 200，不报错 |

## 6. 验收清单

- [ ] 24 步、清除 150 格、无疲惫的关卡：体力从 100 降到 22（−48 −30）
- [ ] 疲惫 1 格的关卡多跑 3 回合：额外 −15 体力
- [ ] 连锁 ≥3 时心情 +6、金币 +10；第 2 次连锁不重复触发（每回合只加一次）
- [ ] 无效交换心情 −2；连续 50 次无效交换后心情归零并判负（非教学关）
- [ ] 死局洗牌心情 −8
- [ ] 心情边界：70 → ×1.10、69 → ×1.00、40 → ×1.00、39 → ×0.90、0 → 失败
- [ ] 补给：2 次上限、第 3 次被拒、金币不足被拒且不扣钱、满值时被拒
- [ ] 同帧 `points >= target` 且 `stamina <= 0` → 判失败且 `reason == Exhausted`
- [ ] 教学关（第 1、2 关）体力归零不判负，第 3 关起判负
- [ ] 金币归零不判负，但补给与购买被禁用

## 7. 待定

1. 「每消除 5 格 −1 体力」的取整方式：按回合累计后整除，不是逐次消除各取整（避免小数被反复抹掉）。
2. 教学豁免是否应该延伸到第 3 关的「软性提示」而不是硬判负？等实测玩家在第 3 关的失败率再定。
3. 心情恢复手段是否只有「散心」和「连锁」？当前是，若实测心情过脆，可加「消除特殊棋子回心情」。
