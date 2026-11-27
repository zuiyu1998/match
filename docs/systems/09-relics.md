# 09 遗物

> 覆盖系统：SYS-305、SYS-306
> 服务里程碑：M6
> 依赖：SYS-001 配置、SYS-002 存档、SYS-101 布局、SYS-110 积分、SYS-201 三维

## 1. 职责边界

**负责**：16 枚遗物的解锁、装备（2 槽位、结构类互斥）、进关快照与效果应用。

**不负责**：

- 遗物的美术与描述文本（配置里给，UI 读）
- 遗物对三维的影响（**当前明确不做**，见设计文档 §12-10）

一句话：**它是「玩家自选的本局修饰层」，且只在进关那一瞬间生效一次。**

## 2. 数据结构

```rust
#[derive(Clone, Copy, PartialEq, Eq)]
pub enum RelicId {
    // 结构类 6
    NarrowLane, Flat9, Pillar, Cornucopia, Kaleidoscope, Inherited,
    // 积分类 6
    Piecework, PerformanceBonus, Compound, IronHand, FullAttendance, Minimalist,
    // 资源类 4
    YearEnd, Mentor, Overtime, Insurance,
}

pub enum RelicEffect {
    // 结构类
    Layout(LayoutPatch),          // 尺寸 / 挖洞 / 元素数
    StartSpecial(u8),             // 开局给 n 枚特殊棋子
    // 积分类
    FlatBonus(u32),
    Multiplier(f32),
    CascadeCap(u32),
    // 资源类
    GoldMul(f32),
    ExtraDrop(u8),
    ExtraMoves(u32),
    RefundOnLose(f32),
}

pub enum LayoutPatch {
    Resize { w: u32, h: u32 },
    Holes { count: u8 },
    KindCount(u8),                // 4 / 6
}

pub struct RelicBook {
    pub unlocked: HashSet<RelicId>,
    pub equipped: Vec<RelicId>,
    pub slots: u8,                // 1..=3
}
```

## 3. 接口

```rust
// SYS-305
pub fn unlock(book: &mut RelicBook, id: RelicId) -> bool;
pub fn equip(book: &mut RelicBook, id: RelicId) -> Result<(), EquipError>;
pub fn unequip(book: &mut RelicBook, id: RelicId);
pub fn validate(book: &RelicBook) -> Result<(), EquipError>;

// SYS-306（进关时调用一次）
pub fn apply_layout_patches(
    base: &BoardLayout, equipped: &[RelicId],
) -> Result<BoardLayout, PatchError>;      // 可用格 < 40 时返回 Err

pub fn build_score_context(
    equipped: &[RelicId], prices: &PieceCollection, career: CareerId, kinds: &[GemKind],
) -> ScoreContext;

pub fn resource_modifiers(equipped: &[RelicId]) -> ResourceMods;
```

### 互斥与配额

| 规则 | 校验点 |
| --- | --- |
| 装备数 ≤ `slots` | `equip` |
| 结构类 ≤ 1 | `equip` |
| 已解锁才可装备 | `equip` |
| 结构补丁后可用格 ≥ 40 | `apply_layout_patches` |
| 元素种类 ∈ {4, 5, 6} | `apply_layout_patches` |

## 4. 时序

**必须严格早于盘面生成**（设计文档 §9.4 的进关流程）：

```text
关卡配置 ⊕ 遗物 ──► BoardLayout ──► 生成盘面
                              └──► 快照 ScoreContext / ResourceMods
```

- 结构类：`apply_layout_patches` 在 `generate` **之前**。
- 积分类：`build_score_context` 在 `generate` **之后**、`Playing` **之前**。
- 局内任何时刻都不再读 `RelicBook`。这是「战斗中改装备无效」的实现方式——不是加锁，而是**数据已经不在回路里**。

## 5. 边界与异常

| 情况 | 处理 |
| --- | --- |
| 同时装备两个结构类 | `equip` 返回 `StructuralConflict` |
| 槽位已满再装 | 返回 `NoSlot`，UI 提示先卸一个 |
| 结构补丁算出 < 40 格 | `apply_layout_patches` 返回 `NotEnoughCells`，进关被拒，提示玩家换一个 |
| 关卡本身元素 4 种 + 聚宝盆 | 补丁无效果（不叠加、不报错） |
| 关卡 9×9 + 大平层 | 同上，取关卡配置为准 |
| 「复利」+ 关卡默认 cap | 取遗物值（6），不叠加 |
| 两个乘区遗物同时存在 | 依次连乘，顺序不影响结果（浮点误差 ±1 内） |
| 遗物未解锁但存档里有 | 加载时丢弃该条并记 warning |

## 6. 验收清单

**SYS-305**

- [ ] 装备上限随 `slots`（1/2/3）变化
- [ ] 结构类第 2 个装备被拒
- [ ] 未解锁的遗物不可装备
- [ ] 战斗中修改 `equipped` 不影响本局（因为已快照）
- [ ] 刷新界面后装备状态与存档一致

**SYS-306**

- [ ] 「窄巷」→ 8×7；「大平层」→ 9×9；「承重柱」→ 6 个洞且仍可解
- [ ] 「聚宝盆」→ 4 种元素；「万花筒」→ 6 种元素
- [ ] 「家底」→ 开局场上有 1 枚随机特殊棋子
- [ ] 「计件工资」进平加区，「绩效奖金」进平乘区，两者组合时先加后乘
- [ ] 「复利」把 cascade cap 改为 6，第 6 层仍是 ×6
- [ ] 目标积分**不因遗物变化**（对比无遗物时的 `target_points`）
- [ ] 可用格 < 40 的补丁组合被拒绝加载

## 7. 待定

1. 「承重柱」的 6 个洞位置：随机还是固定（居中 2×3）？当前**随机但避开边角**，需实测是否会出现不可解。
2. 遗物描述是否要动态显示当前生效值（如「目标 12,600（+5%）」）？当前 UI 侧计算，不在本系统。
3. 是否支持「遗物预设」（保存两套装备方案）？当前不做。
