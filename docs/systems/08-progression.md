# 08 进度：职级 · 关卡地图 · 星级 · 棋子

> 覆盖系统：SYS-301、SYS-302、SYS-303、SYS-304
> 服务里程碑：M4
> 依赖：SYS-002 存档、SYS-110 积分、SYS-308 奖励

## 1. 职责边界

**负责**：玩家「走到哪一步了」的全部记录——职业经验与职级、关卡解锁、星级、棋子等级与图鉴。

**不负责**：

- 关卡内容本身（`assets/levels/*.ron`，SYS-001 加载）
- 奖励发放（SYS-308 计算，本系统只落库）
- 界面绘制（SYS-406）

一句话：**它是唯一拥有「进度」这份数据的系统，其他系统只能读。**

## 2. 数据结构

```rust
pub struct CareerProgress {
    pub career_id: CareerId,
    pub unlocked_level: u32,     // 已解锁到第几关（含）
    pub exp: u32,
    pub rank: Rank,
    pub stars: HashMap<u32, u8>, // 关卡号 → 最高星级
}

pub enum Rank { Apprentice, Skilled, Veteran, Master }

/// 棋子图鉴：每职业每元素各 1–3 级，0 表示未获得
pub struct PieceCollection {
    owned: HashMap<(CareerId, GemKind), u8>,
}
```

### 阈值表（与设计文档 §7.2 一致）

| 职级 | 经验 | 加成 |
| --- | --- | --- |
| 学徒 | 0 | 携带栏位 1 |
| 熟练 | 350 | 携带栏位 2 |
| 资深 | 800 | 开局送 1 枚随机特殊棋子 |
| 大师 | 1300 | 携带栏位 3 + 结局卡 |

## 3. 接口

```rust
// SYS-301
pub fn add_exp(p: &mut CareerProgress, gained: u32) -> Option<Rank>;   // 返回提升后的职级
pub fn rank_of(exp: u32) -> Rank;
pub fn item_slots(rank: Rank) -> u8;

// SYS-302
pub fn unlock_next(p: &mut CareerProgress, cleared: u32) -> bool;
pub fn can_play(p: &CareerProgress, level: u32) -> bool;

// SYS-303
pub fn stars_for(points: u32, two: u32, three: u32) -> u8;   // 1 / 2 / 3
pub fn record_stars(p: &mut CareerProgress, level: u32, stars: u8) -> bool;  // 返回是否刷新

// SYS-304
pub fn grant_piece(p: &mut PieceCollection, career: CareerId, kind: GemKind, tier: u8);
pub fn tier_of(p: &PieceCollection, career: CareerId, kind: GemKind) -> u8;
pub fn snapshot_tier_points(p: &PieceCollection, career: CareerId, kinds: &[GemKind]) -> [u32; 6];
```

### 星级规则

| 星级 | 条件 |
| --- | --- |
| 1 星 | `points >= target` |
| 2 星 | `points >= target × 1.25`（可被关卡配置覆盖） |
| 3 星 | `points >= target × 1.50` |

**只升不降**：重玩打出更低星级不覆盖记录。

### 棋子掉落表（每职业固定）

| 关卡 | 掉落 | 累计 |
| --- | --- | --- |
| 1 / 2 / 3 | T1 ×2 / ×2 / ×1 | T1 集齐 |
| 4 / 5 / 6 | T2 ×1 / ×2 / ×2 | T2 集齐 |
| 7 / 8 | T3 ×2 / ×3 | T3 集齐 |

**逐枚生效**，不要求集齐。掉落由 SYS-308 决定（含 20% 额外掉落），本系统只负责落库。

## 4. 时序

```text
通关 → SYS-308 算奖励（含棋子、经验、金币）
     → SYS-301 加经验、可能升职级
     → SYS-303 记录星级
     → SYS-302 解锁下一关
     → SYS-304 落库棋子
     → SYS-002 写存档
```

顺序固定：**先算后写**。中间任何一步失败都不写存档，避免「金币加了但棋子没给」的半截状态。

## 5. 边界与异常

| 情况 | 处理 |
| --- | --- |
| 打最后一关通关 | `unlocked_level` 不再增长，触发 `CareerEnding` |
| 重玩已通关关卡 | 只刷新星级与最高分，不重复发浮动奖励（SYS-308 判定） |
| 星级低于历史 | 忽略，返回 false |
| 棋子重复获得 | `grant_piece` 幂等，不叠加等级（等级只由掉落表推进） |
| 跨职业拿棋子 | `tier_of` 查不到 → 返回 0（未获得），不报错 |
| 经验溢出（超过大师） | 继续累加，仅用于显示，不再提升 |
| 存档里缺 `stars` 字段 | 迁移时补空表 |

## 6. 验收清单

- [ ] 经验阈值：349 → 学徒，350 → 熟练，799 → 熟练，800 → 资深，1300 → 大师
- [ ] 全 1 星通关 2 关后经验 300（未到 350），全 3 星通关 2 关后 500（已到熟练）
- [ ] 职级提升不改变 `unlocked_level`
- [ ] 通关第 N 关后 `can_play(N+1)` 为 true，`can_play(N+2)` 为 false
- [ ] 星级：`points = target×1.24` → 1 星；`×1.25` → 2 星；`×1.5` → 3 星
- [ ] 重玩拿 1 星不覆盖已有的 3 星
- [ ] 第 4 关必得 1 枚 T2；第 6 关后 T2 集齐 5 枚
- [ ] 厨师 T3 棋子不影响程序员关卡的 `tier_points`
- [ ] 棋子等级在**进关时**快照，局内 `tier_of` 变化不影响本局积分

## 7. 待定

1. 是否显示「距离下一职级还差多少经验」？设计文档 §7.7 的 HUD 底部条已经画了，需要确认文案格式。
2. 图鉴里的「纪念物」是否也归本系统？当前**归**（`stars` 相关的掉落），实现时可能需要单独一张表。
3. 职业结局后是否允许继续刷该职业的星级？当前允许，但没有额外奖励。
