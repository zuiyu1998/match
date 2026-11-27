# 12 表现层：回放 · 渲染 · HUD · 特效

> 覆盖系统：SYS-401、SYS-402、SYS-403、SYS-404
> 服务里程碑：M2
> 依赖：SYS-003 音频、SYS-106 连锁、SYS-201/202/204 状态

## 1. 职责边界

**负责**：把逻辑层产出的**事件流**播放成画面与声音；HUD 双向（读状态、收事件）。

**不负责**：

- 任何规则判定。表现层**不得修改棋盘、积分、三维**。
- 事件的生产与排序（顺序由逻辑层定，表现层只消费）。

一句话：**表现层是「事件流的播放器」，不是参与者。** 这是整个架构最重要的一条纪律。

## 2. 数据结构

```rust
pub struct AnimQueue {
    items: VecDeque<AnimItem>,
}

pub struct AnimItem {
    pub t: f32,              // 该条已播放时长
    pub dur: f32,            // 总时长（可被「跳过」缩放）
    pub kind: AnimKind,
    pub event: BoardEvent,
}

pub enum AnimKind {
    SwapMove { from: IVec2, to: IVec2 },
    SwapBack { a: IVec2, b: IVec2 },
    Pop { cells: Vec<IVec2> },          // 缩放消失
    Fall { moves: Vec<(IVec2, IVec2)> },
    Spawn { cells: Vec<IVec2> },
    ItemFx { id: ItemId, targets: Vec<IVec2> },
    VitalFloat { kind: VitalKind, delta: i16 },
}
```

HUD 数据全部**只读**：

```rust
pub struct HudModel {
    pub points: u32, pub target: u32,
    pub moves: u32,
    pub vitals: Vitals,
    pub items: Vec<CarriedItem>,
    pub gold: i32,
}
```

## 3. 接口

```rust
// SYS-401
pub fn push(q: &mut AnimQueue, events: &[BoardEvent]);
pub fn step(q: &mut AnimQueue, dt: f32, fast_forward: bool) -> Vec<BoardEvent>;  // 返回本帧播完的
pub fn is_done(q: &AnimQueue) -> bool;
pub fn skip_scale(fast: bool) -> f32;   // 1.0 / 0.4

// SYS-402
pub fn sync_tiles(board: &Board, view: &mut TileViewPool);   // 按 TileId 复用
pub fn set_holes(layout: &BoardLayout);

// SYS-403
pub fn render_hud(model: &HudModel);
pub fn flash_vital(kind: VitalKind, low: bool);

// SYS-404
pub fn on_event(e: &BoardEvent);   // 震屏、粒子、音效
pub fn combo_banner(step: u32);
```

## 4. 时序

```text
逻辑层一次性产出 [Swap, Matched, Cleared×N, Fell×N, Spawned×N, …]
  → SYS-401 全部入队
  → 每帧 step(dt)：按固定时长推进，一条播完就发下一个
  → 队列空 → SYS-205 解锁输入
```

### 时长表（来自设计文档 §3.11）

| 动作 | 时长 |
| --- | --- |
| 交换位移 | 120 ms |
| 无效回弹 | 180 ms |
| 消除缩放消失 | 150 ms |
| 下落 | 80 ms / 格 |
| 连锁间隔 | 100 ms |
| 积分数字滚动 | 250 ms |
| 结算面板延迟 | 600 ms |

**跳过 = 时长 ×0.4，不是置 0。** 置 0 会让玩家看不到发生了什么，等于剥夺反馈。

## 5. 边界与异常

| 情况 | 处理 |
| --- | --- |
| 事件流为空 | 立即解锁，不空转 |
| 一次入队 200+ 事件（超长连锁） | 队列不设上限，但单条时长随队列长度动态压缩（最低 40 ms） |
| 暂停中 | `step` 不推进，队列冻结 |
| `TileId` 找不到对应视图 | 新建一个（防御性），并记 warning |
| 洞的位置有视图 | 隐藏，不销毁（复用时再显示） |
| 窗口缩放 | 棋盘保持 64 px 整数倍，UI 按锚点重排 |
| 事件顺序错乱（不该发生） | 按入队顺序播，不重排——重排会掩盖逻辑层的 bug |

## 6. 验收清单

- [ ] 动画时长改动后，最终积分与盘面完全不变
- [ ] 快速点击：总时长缩到约 40%，事件不丢
- [ ] 队列非空时输入被吞（与 SYS-205 联合验收）
- [ ] 200 条事件的连锁能播完，不卡死、不丢事件
- [ ] `TileId` 稳定：同一棋子下落时视图跟着移动，而不是销毁重建
- [ ] 洞的位置不渲染图块
- [ ] 三维 < 25 时对应条闪烁；金币 < 120 时数字变红
- [ ] 连锁 ≥3 时中央提示出现且音高递增
- [ ] 道具生效有专属音效与瞄准高亮

## 7. 待定

1. 超长连锁的动态压缩是否需要「跳过按钮」？当前靠连续点击。
2. 震屏幅度是否随连锁递增（1–3 px）？当前是，需实测是否晕。
3. HUD 是否需要显示「离三星还差多少分」？当前只显示目标，待玩家反馈再定。
