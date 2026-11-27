# 07 道具与回合驱动

> 覆盖系统：SYS-204、SYS-205
> 服务里程碑：M2（回合驱动）、M4（六种道具）
> 依赖：SYS-104 匹配、SYS-108 死局、SYS-201 三维、SYS-401 事件回放

## 1. 职责边界

**负责**：六种道具的携带、瞄准、校验与结算；局内子状态机（`Idle → … → Idle`）与输入锁。

**不负责**：

- 道具的购买与库存（SYS-307 经济）
- 道具栏的布局（SYS-403 只读 `LevelRun.carried_items`）
- 道具图标与特效（SYS-404 按 `ItemUsed` 事件播）

一句话：**它管「什么时候能操作、操作什么」，是所有输入的唯一闸门。**

## 2. 数据结构

```rust
#[derive(Clone, Copy, PartialEq, Eq)]
pub enum ItemId { Hammer, Shuffle, ExtraMoves, Recolor, TeleSwap, Promote }

#[derive(Clone, Copy, PartialEq, Eq)]
pub enum ItemKind { Utility, BoardEdit }   // 容错 / 改造

#[derive(Clone, Copy)]
pub struct CarriedItem { pub id: ItemId, pub kind: ItemKind }

#[derive(Clone, Copy, PartialEq, Eq)]
pub enum SubState {
    Idle,
    Swapping,
    Resolving,
    Falling,
    Refilling,
    Checking,
    TargetItem { item: ItemId },   // 瞄准模式
    ApplyingItem,
}
```

`items_used: [u8; 6]` 按 `ItemId` 下标计数，每种上限 1。

## 3. 接口

```rust
// SYS-204
pub fn begin_target(state: &mut SubState, id: ItemId) -> bool;     // 进入瞄准
pub fn cancel_target(state: &mut SubState);                        // Esc / 右键
pub fn legal_targets(id: ItemId, board: &Board, obst: &ObstacleField) -> Vec<IVec2>;
pub fn preview(id: ItemId, target: IVec2, board: &Board) -> Preview;
pub fn use_item(
    run: &mut LevelRun, board: &mut Board, obst: &mut ObstacleField,
    id: ItemId, targets: &[IVec2],
) -> Result<ItemEffect, ItemError>;

// SYS-205
pub fn tick(sub: &mut SubState, queue: &AnimationQueue, input_locked: bool) -> bool; // 是否接受输入
```

### 合法性矩阵（**这是最容易写错的一张表**）

| 道具 | 目标数 | 可作用于洞 | 可作用于石头格 | 可作用于锁定格 | 无效操作 |
| --- | --- | --- | --- | --- | --- |
| 锤子 | 1 | ✗ | ✓（减 1 层/破碎） | ✓ | — |
| 洗牌 | 0 | — | — | — | 盘面无普通棋子 |
| +3 步 | 0 | — | — | — | 步数已 ≥ 99 |
| 换色石 | 1 | ✗ | ✗ | ✓ | 选成本色 |
| 天换笔 | 2 | ✗ | ✗ | ✗（两端都不行） | 两端同一格 |
| 升阶器 | 1 | ✗ | ✗ | ✓ | 目标已是特殊棋子 |

**无效操作一律不消耗次数**，且确认按钮直接禁用（设计文档 §7.3）。

## 4. 时序

子状态迁移（全部在 `Idle` 之外不接受交换）：

```text
Idle ──点击道具──► TargetItem ──确认──► ApplyingItem ──► Resolving ──► … ──► Idle
  │                    │
  │                    └──Esc/右键──► Idle（不消耗）
  └──拖拽/点击两格──► Swapping ──► Resolving ──► Falling ──► Refilling ──► Checking
                                                        ↑                      │
                                                        └──有连锁──────────────┘
```

输入锁规则：

| 条件 | 是否接受输入 |
| --- | --- |
| `SubState::Idle` 且动画队列空 | ✓ |
| 非 `Idle`（任何过渡态） | ✗（输入被吞掉，不排队） |
| `TargetItem` 期间 | 只接受「确认目标 / 取消」，不接受交换 |
| `Paused` 顶层状态 | ✗（棋盘逻辑完全不推进） |

**跳过动画不等于跳过锁**：快速点击只把动画时长缩到 40%，队列清空后才解锁。

## 5. 边界与异常

| 情况 | 处理 |
| --- | --- |
| 动画播放中疯狂点击 | 全部吞掉，不缓存（缓存会在解锁瞬间连锁执行，玩家会「莫名其妙消了一片」） |
| 瞄准时目标格被消除（不应发生） | 每帧重算 `legal_targets`，目标失效则退出瞄准并提示 |
| 道具生效后盘面无匹配 | 直接回 `Idle`，不进入 `Resolving` |
| 锤子敲掉最后一个普通棋子 | 触发死局检测（SYS-108），可能立刻洗牌 |
| 洗牌道具在死局时使用 | 正常执行，与自动洗牌走同一函数 |
| +3 步在用完步数后使用 | 允许（这正是它的用途），但要在 `check_level_state` 判负**之前**生效 |
| 同一帧既点交换又点道具 | 第 3 步与第 4 步互斥：先到先得，后到的意图丢弃 |

## 6. 验收清单

**SYS-204**

- [ ] 六种道具的合法目标集合与 §3 矩阵完全一致
- [ ] 换色石选成本色 / 天换笔选同一格：确认按钮禁用，次数不变
- [ ] 天换笔任一端为锁定格时被拒；换色石作用于锁定格时成功
- [ ] 使用道具后：`moves_left` 不变、`stamina`/`mood` 不变、`points` 只因引发的消除增加
- [ ] 换色造出的三连走完整连锁，倍率从 ×1 起算
- [ ] 每种道具每关只能用 1 次，第 2 次返回 `LimitReached`
- [ ] 携带栏位 1 时，只显示 1 个道具（SYS-403 读到的数组长度为 1）
- [ ] 未携带的道具在局内不可见、不可用

**SYS-205**

- [ ] 动画队列非空时所有输入被吞，队列清空后恢复
- [ ] `TargetItem` 期间交换被拒，但取消可用
- [ ] 跳过动画（缩至 40%）不改变最终积分与盘面
- [ ] `Paused` 时棋盘不推进、不给输入
- [ ] 从任何子状态出发都能回到 `Idle`（无死锁）

## 7. 待定

1. 道具是否允许在 `TargetItem` 状态直接切到另一个道具？当前**不允许**，必须先取消。理由：减少误触。
2. 携带栏位为 0（异常配置）时，道具栏显示什么？当前显示空槽 + 提示，不隐藏整栏。
3. 是否需要「道具快捷键」？当前只有鼠标/触屏操作，键盘留给设置。
