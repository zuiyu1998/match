# 03 特殊棋子与死局

> 覆盖系统：SYS-107、SYS-108
> 服务里程碑：M3
> 依赖：SYS-104 匹配、SYS-105 消除下补、SYS-101 布局

## 1. 职责边界

**负责**：特殊棋子（直线 / 炸弹 / 彩虹）的生成规则、触发范围、六种组合效果；死局检测与洗牌。

**不负责**：

- 特殊棋子长什么样、怎么闪（SYS-402/404）
- 它们的积分值（SYS-110 按「生成 / 触发 / 组合」三个计数器加分，不管具体是哪种棋子）
- 障碍（SYS-109 独立）

一句话：**它回答「消掉这一组之后，盘面上多出什么、又炸掉了什么」。**

## 2. 数据结构

```rust
#[derive(Clone, Copy, PartialEq, Eq)]
pub enum Special { LineH, LineV, Bomb, Rainbow }

/// 组合判定：两个特殊棋子相邻交换
pub enum ComboKind {
    Cross,          // 直线 + 直线
    TripleLines,    // 直线 + 炸弹 → 3 行 3 列
    Block5,         // 炸弹 + 炸弹 → 5×5
    ColorToLine,    // 彩虹 + 直线
    ColorToBomb,    // 彩虹 + 炸弹
    ClearAll,       // 彩虹 + 彩虹
}

pub struct SpecialSpawn {
    pub pos: IVec2,
    pub kind: Special,
    /// 被吃掉的匹配组，用于做「飞过去生成」的表现
    pub consumed: Vec<IVec2>,
}

pub struct ExpandResult {
    pub cleared: Vec<IVec2>,      // 本次连锁爆炸波及的全部格子
    pub triggered: Vec<(IVec2, Special)>,
    pub combo: Option<ComboKind>,
}
```

## 3. 接口

```rust
/// 根据匹配形态决定生成什么（含方向）
pub fn decide_spawn(group: &MatchGroup, board: &Board) -> Option<SpecialSpawn>;

/// 把特殊棋子的爆炸范围展开成「要消除的格子」，递归处理连锁引爆
pub fn expand(board: &Board, layout: &BoardLayout, seeds: &[IVec2]) -> ExpandResult;

/// 死局检测
pub fn has_any_move(board: &Board, layout: &BoardLayout) -> bool;

/// 洗牌：保留特殊棋子与障碍，只重排普通棋子
pub fn shuffle(board: &mut Board, layout: &BoardLayout, rng: &mut BoardRng) -> Vec<IVec2>;
```

### 生成规则表

| 匹配形态 | 生成物 | 位置 |
| --- | --- | --- |
| 横向 4 连 | `LineH` | 匹配组中间偏左那一格 |
| 纵向 4 连 | `LineV` | 中间偏上那一格 |
| 5 连（横或纵） | `Rainbow` | 匹配组正中 |
| L / T / ＋ 形 | `Bomb` | 交汇格 |
| 同时出现多组 | 每组各生成 1 枚，最多 4 枚 | — |

### 组合规则表

| 组合 | 效果 |
| --- | --- |
| 直线 + 直线 | 十字：整行 + 整列 |
| 直线 + 炸弹 | 3 行 + 3 列 |
| 炸弹 + 炸弹 | 5×5 |
| 彩虹 + 直线 | 场上该元素棋子全部转 `LineH` 并逐个引爆 |
| 彩虹 + 炸弹 | 场上该元素棋子全部转 `Bomb` 并逐个引爆 |
| 彩虹 + 彩虹 | 清空全部可用格 |

## 4. 时序

在 `resolve_board` 的每一轮里，顺序是：

```text
find_matches → decide_spawn（只标记，不落子）
→ score_clear → clear（含 expand 的波及格）
→ 落特殊棋子 → gravity → refill
```

`expand` 必须在 `clear` 之前完成：爆炸范围要包含被引爆的其他特殊棋子，形成递归。**递归深度上限 8**，超过就停（防彩虹 + 直线的自激循环）。

## 5. 边界与异常

| 情况 | 处理 |
| --- | --- |
| 匹配组靠边，取不到「中间」 | 取下取整（左侧/上侧） |
| 同一格被两组同时选为生成位置 | 只生成 1 枚，优先级：彩虹 > 炸弹 > 直线 |
| 爆炸范围含洞 | 跳过，不消耗、不报错 |
| 彩虹 + 直线时场上该元素为 0 枚 | 只清彩虹自身，效果退化为「单格消除」 |
| 洗牌后仍无解 | 交给 SYS-102 重新生成盘面（不在这里做） |
| 洗牌时盘面几乎全是特殊棋子 | 只重排普通棋子；若普通棋子 < 2 枚，直接判死局交给上层重生成 |
| 递归引爆成环（A 引爆 B、B 引爆 A） | 用 `visited` 集合去重，不靠深度兜底 |

## 6. 验收清单

- [ ] 横向 4 连 → `LineH`，纵向 4 连 → `LineV`，位置正确
- [ ] 5 连生成 `Rainbow`；L / T / ＋ 形生成 `Bomb`
- [ ] 一组匹配里同时满足 4 连与 L 形时，只生成 1 枚（取更高级）
- [ ] 六种组合逐条可复现，波及格数与形状符合规则表
- [ ] 彩虹 + 直线：场上该元素全部变为 `LineH` 并逐个引爆，不重复计入同一次 `cleared`
- [ ] 引爆链里同一格只被消一次
- [ ] 洗牌后特殊棋子位置不变、障碍不变、普通棋子集合不变
- [ ] 构造 5 个已知死局盘面，`has_any_move` 全部返回 false
- [ ] 构造 5 个有解盘面，`has_any_move` 全部返回 true
- [ ] 可用格 < 40 的盘面仍能正确判定死局（不越界、不 panic）

## 7. 待定

1. 彩虹 + 彩虹「清空全场」是否包括障碍下的棋子？当前**包括棋子、不包括障碍层**。
2. `LineH` / `LineV` 是否存在旋转（玩家点击切换方向）？当前不做，方向由生成时决定。
3. 同一回合生成 4 枚特殊棋子时，是否要播放「依次生成」的加长动画？当前交给 SYS-401 决定。
