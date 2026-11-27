# 02 棋盘内核：布局 · 生成 · 交换 · 匹配 · 消除下补 · 连锁

> 覆盖系统：SYS-101、SYS-102、SYS-103、SYS-104、SYS-105、SYS-106
> 服务里程碑：M1
> 依赖：无（本层是纯逻辑，不依赖引擎运行时）

## 1. 职责边界

**负责**：维护棋盘的全部逻辑状态——布局、棋子、匹配判定、消除下落补充、连锁计数与倍率。

**不负责**：

- 渲染、动画、音效（SYS-401~404）
- 积分计算（SYS-110 读本层的匹配结果自行计算）
- 特殊棋子的生成/触发语义（SYS-107 调用本层接口，规则在那边）
- 障碍的生命周期（SYS-109 挂在格子上，本层只负责「跳过不可用格」）
- 输入（SYS-004 只产出意图事件）

一句话：**本层只回答「盘面现在长什么样」「这一下消除了什么」，不回答「值多少分」「怎么演」。**

## 2. 数据结构

### 2.1 布局（SYS-101）

```rust
#[derive(Clone, Copy, PartialEq, Eq)]
enum CellKind { Playable, Hole }

pub struct BoardLayout {
    width: u32,               // 默认 8
    height: u32,              // 默认 8
    cells: Vec<CellKind>,     // 行优先，len = width * height
}

impl BoardLayout {
    fn index(&self, p: IVec2) -> usize;
    fn in_bounds(&self, p: IVec2) -> bool;
    fn is_playable(&self, p: IVec2) -> bool;      // 边界内且非洞
    fn neighbors(&self, p: IVec2) -> impl Iterator<Item = IVec2>;  // 仅四邻，只返回 playable
    fn iter_playable(&self) -> impl Iterator<Item = (IVec2, usize)>;
    fn playable_count(&self) -> u32;
}
```

**洞是布局属性，不是格子状态。** 这样「某格能不能用」只有一个答案来源，不会出现「棋子放在洞上」的非法态。

### 2.2 棋盘（SYS-101 持有）

```rust
pub struct Board {
    layout: BoardLayout,
    tiles: Vec<Option<TileId>>,   // 与 layout.cells 同下标；洞位置恒为 None
    next_tile: TileId,
}

pub struct Tile {
    id: TileId,
    kind: GemKind,          // 元素表的索引
    special: Option<Special>,
    pos: IVec2,
}
```

`TileId` 是稳定 ID（单调递增），表现层用它跟踪「同一个棋子从 A 落到 B」。**不要用坐标当身份**，否则下落动画会错位。

### 2.3 生成器配置（SYS-102）

```rust
pub struct GenConfig {
    kinds: u8,                 // 5 / 4 / 6（受遗物影响）
    weights: Vec<u32>,         // 与 kinds 等长，默认等权
    max_same_per_fill: u8,     // 默认 3，防止一次补充直接成三连
    max_attempts: u32,         // 默认 20
}
```

### 2.4 匹配结果（SYS-104 产出）

```rust
pub struct MatchGroup {
    pub cells: Vec<IVec2>,       // 本次要消除的格子（已去重）
    pub shape: MatchShape,       // Line3 / Line4 / Line5 / LT / Cross
    pub anchor: Option<(IVec2, Special)>,  // 该组应生成的特殊棋子（若有）
}
```

`anchor` 由 SYS-107 决定，本层只提供形态与候选位置。

## 3. 接口

```rust
// SYS-102
pub fn generate(layout: &BoardLayout, cfg: &GenConfig, rng: &mut BoardRng) -> Board;

// SYS-103
pub enum SwapResult { Rejected, Accepted { cascades: Vec<CascadeStep> } }
pub fn try_swap(board: &mut Board, a: IVec2, b: IVec2) -> SwapResult;

// SYS-104
pub fn find_matches(board: &Board, layout: &BoardLayout) -> Vec<MatchGroup>;

// SYS-105
pub fn clear(board: &mut Board, cells: &[IVec2]) -> Vec<ClearedTile>;
pub fn apply_gravity(board: &mut Board) -> Vec<FallMove>;   // (from, to, tile_id)
pub fn refill(board: &mut Board, cfg: &GenConfig, rng: &mut BoardRng) -> Vec<Spawn>;

// SYS-106
pub fn cascade_multiplier(step: u32, cap: u32) -> f32;
```

产出事件（见 systems.md §5.1）：`Matched`、`Cleared`、`Fell`、`Spawned`、`SpecialCreated`。

## 4. 时序

在 SYS-205 的回合驱动里被调用，顺序固定：

```text
try_swap → find_matches → clear → apply_gravity → refill → find_matches …
（循环直到 find_matches 为空）
```

一次 `try_swap` 内部就把整个连锁算完，**不跨帧**。表现层拿到的是一串完整事件，逐条回放（SYS-401）。

关键约定：`apply_gravity` 必须在**同一个 `BoardLayout` 上**逐列从下往上压缩，遇到洞就跳过那一格（不是跳过整列）。

## 5. 边界与异常

| 情况 | 处理 |
| --- | --- |
| 全洞棋盘（可用格 0） | 生成阶段直接报错拒绝加载该遗物组合（SYS-306 已保证 ≥40 格） |
| 某列全是洞 | 该列不产生下落，`apply_gravity` 返回空 |
| 补充时无可用格 | 跳过，不生成 |
| 交换两格都有特殊棋子 | 交给 SYS-107 判定组合效果，本层不参与 |
| 交换后两边都没匹配 | 回滚到操作前快照，返回 `Rejected`，发 `SwapRejected` |
| 回滚 | **必须先快照再试交换**，不要在失败后反向交换（特殊棋子会二次触发） |
| 连锁 > 32 次 | 强制停止并返回当前结果，不崩 |
| 生成 20 次仍无解 | 放宽为「允许初始三连」，并记一条 debug 日志 |

## 6. 验收清单

- [ ] 任意 width/height + 洞组合下，`neighbors` 只返回盘内且可用的格
- [ ] 8×8 无洞盘面 100 次生成：0 次出现初始三连，100 次都至少存在一步可行交换
- [ ] 同一 seed 连续生成两次，盘面逐格一致
- [ ] 4 元素盘（聚宝盆）与 6 元素盘（万花筒）都能正常生成与消除
- [ ] 9×9 盘（大平层）下落顺序正确，底部不会留空
- [ ] 带洞盘面：洞不接收补充、不被消除、不算进死局判定
- [ ] 十字形匹配只产出 1 个 `MatchGroup`，`cells` 为 5 格且不重复
- [ ] 非法交换后盘面与操作前逐格一致（含特殊棋子位置）
- [ ] 连锁倍率：1→×1.0，2→×1.5，3→×2.0，4→×3.0，5+→×4.0；cap=6 时为 ×6
- [ ] 连锁 33 次被强制收敛，不 panic

## 7. 待定

1. `apply_gravity` 是否需要支持「重力方向」配置（未来做「向上消」的关卡）。当前写死向下。
2. `max_same_per_fill` 按「全局计数」还是「每列计数」？当前按全局，偏保守。
