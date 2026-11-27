# 14 工具与质量：调试 · 单测 · 数值模拟

> 覆盖系统：SYS-501、SYS-502、SYS-503
> 服务里程碑：M1（最小版）、M8（完整版）
> 依赖：L1 全部（SYS-101~110）

## 1. 职责边界

**负责**：让团队能「复现问题」「验证规则」「调数值」这三件在游戏开发里最容易拖延的事。

**不负责**：

- 面向玩家的任何东西（这些工具不进正式包，或用作弊码 / 开发构建隔离）
- 替代真实玩家测试

一句话：**没有这三件工具，后面所有平衡工作都会变成拍脑袋。**

## 2. 数据结构

### 2.1 调试面板（SYS-501）

```rust
pub struct DebugState {
    pub seed_pinned: Option<u64>,   // 固定后每次开局用同 seed
    pub level_jump: Option<(CareerId, u32)>,
    pub god_mode: bool,             // 三维不判负
    pub points_cheat: u32,          // 直接加分（测星级）
    pub show_events: bool,          // 屏上滚动事件流
}
```

### 2.2 单测夹具（SYS-502）

```rust
/// 用字符画盘面，测试里最省事
pub fn board_from_ascii(s: &str, kinds: usize) -> Board;
// "1123\n2213\n3331" —— 每字符是一个元素索引，'#' 表示洞

pub fn apply_moves(board: &mut Board, moves: &[(IVec2, IVec2)]) -> Vec<BoardEvent>;
```

### 2.3 数值模拟（SYS-503）

```rust
pub struct SimReport {
    pub level_id: String,
    pub runs: u32,
    pub win_rate: f32,
    pub three_star_rate: f32,
    pub avg_points: f32,
    pub avg_moves_used: f32,
    pub fail_reasons: HashMap<LoseReason, u32>,   // 步数 / 体力 / 心情 各占比
}
```

## 3. 接口

```rust
// SYS-501：仅开发构建
debug.pin_seed(20261127);
debug.jump_to("chef", 7);
debug.set_vitals(stamina = 1);      // 用来卡失败线
debug.dump_events_to_file(path);    // 事件流落盘，用于「回放一局」

// SYS-502：cargo test
// 见 §6 验收清单，逐条对应一个 #[test]

// SYS-503：命令行
simulate --career chef --level 3 --runs 1000 --relics narrow_lane,piecework --items recolor
```

模拟器的关键参数：**是否带遗物、是否带道具、是否固定 seed**。这三项决定了它能不能回答「改造类道具是不是过强」（systems.md 风险 #6）。

## 4. 时序

- 调试面板：随 `Playing` 状态常驻，输入独占一层（不阻塞正常输入，只额外监听快捷键）。
- 单测：不进游戏循环，直接构造 `Board` 调 L1 函数。
- 模拟器：脱离渲染，跑 `try_swap` + `score_clear` 的循环，用简单启发式 AI 选步（见下）。

模拟 AI 的最小实现（够用即可，别做成真的 AI）：

```text
1. 枚举所有可行交换，按「本次消除格数 × 连锁倍率」估值
2. 有道具时：按固定概率（如 10%）尝试换色石 / 升阶器
3. 选估值最高的一步，执行
4. 直到积分达标或步数耗尽
```

这个 AI 不追求最优，只要求**可重复**——同一 seed 跑两次结果一致，否则报告没有意义。

## 5. 边界与异常

| 情况 | 处理 |
| --- | --- |
| 正式构建 | `debug` 模块整体编译排除（`#[cfg(debug_assertions)]`），不留后门 |
| 模拟器跑死循环 | 每局设最大步数上限（`moves + 50`），超了记 `Runaway` 并跳过 |
| 模拟器读不到配置 | 报错退出，不静默用默认值 |
| 事件流落盘过大 | 只保留最近一局，循环覆盖 |
| 单测依赖随机 | 一律用固定 seed，禁止 `thread_rng` |

## 6. 验收清单

**SYS-501**

- [ ] 固定 seed 后，同一关卡开局盘面逐格一致
- [ ] 跳关不破坏存档（跳过的关卡不标记为已通关）
- [ ] `god_mode` 下体力/心情归零不判负
- [ ] 事件流可落盘并重新回放，回放结果与原始一致

**SYS-502**（对应设计文档 §9.11 与本文档各系统第 6 节）

- [ ] 盘面生成、匹配、特殊棋子、连锁、死局、障碍、积分、道具、三维、遗物、存档、随机奖励全部有用例
- [ ] 全部用例在**无引擎运行时**的环境下通过（`cargo test` 即可）
- [ ] 至少 3 个用例是「回归用例」——由真实 bug 转化而来，注释里写明原始 issue

**SYS-503**

- [ ] 能对单个关卡跑 1000 局并输出 `SimReport`
- [ ] 同一 seed + 同参数跑两次，`win_rate` 完全一致
- [ ] 能对比「带遗物 / 不带遗物」的 `three_star_rate` 差值
- [ ] 能对比「带道具 / 不带道具」的通关率差值（用于道具定价）

## 7. 待定

1. 模拟 AI 是否要支持「长链优先」策略（当前只看单步估值，会低估能造出特殊棋子的走法）。
2. 模拟器的结果是否要落一张 CSV，供表格工具画曲线（现在只打印）。
3. 是否需要「关卡目标自动标定」——给定目标三星率，反解出 `target_points`。这是数值工作的终局工具，但优先级低于前三项。
