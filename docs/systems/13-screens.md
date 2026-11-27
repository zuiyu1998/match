# 13 界面：结算 · 主界面 · 引导

> 覆盖系统：SYS-405、SYS-406、SYS-407
> 服务里程碑：M4（界面）、M8（引导）
> 依赖：SYS-203 胜负、SYS-302/304/305 进度与遗物、SYS-308 奖励

## 1. 职责边界

**负责**：结算面板、主菜单、职业地图、进关准备（选遗物 + 选道具）、图鉴、设置、一次性机制引导。

**不负责**：

- 局内 HUD（SYS-403）
- 任何数值计算（全部来自其他系统的结果对象）

一句话：**界面只做三件事——展示既有数据、收集玩家选择、把选择交回逻辑层。**

## 2. 数据结构

```rust
pub struct ResultView {
    pub won: bool,
    pub reason: Option<LoseReason>,
    pub stars: u8,
    pub points: u32,
    pub target: u32,
    pub breakdown: Vec<(String, u32)>,     // 遗物贡献分项
    pub rewards: RewardBundle,
    pub line: String,                      // 该关 win/lose 台词
}

pub struct PrepView {                      // 进关准备
    pub level: LevelConfig,
    pub relics_unlocked: Vec<RelicId>,
    pub relics_equipped: Vec<RelicId>,
    pub slots: u8,
    pub items_owned: Vec<(ItemId, u32)>,
    pub items_carried: Vec<ItemId>,
    pub projected_target: u32,             // 含遗物修正后的目标
}

pub struct TutorialState {
    pub shown: HashSet<TutorialTopic>,     // 已提示过的机制
}

pub enum TutorialTopic {
    Cascades, Vitals, Supply, FirstObstacle, Specials, RelicSlot, BoardEdit,
}
```

## 3. 接口

```rust
// SYS-405
pub fn build_result(run: &LevelRun, outcome: &LevelOutcome, bundle: &RewardBundle) -> ResultView;
pub fn show_result(view: &ResultView) -> ResultAction;   // Replay / Next / Back

// SYS-406
pub fn build_prep(career: CareerId, level: u32, save: &SaveFile) -> PrepView;
pub fn confirm_prep(view: &PrepView) -> Result<PrepAction, PrepError>;  // 校验槽位与互斥

// SYS-407
pub fn maybe_show(topic: TutorialTopic, state: &mut TutorialState) -> Option<TutorialCard>;
```

### 结算面板必须回答的三个问题

| 问题 | 数据来源 |
| --- | --- |
| 我赢了吗、为什么输 | `won` + `reason`（四种原因四种文案） |
| 我的分是怎么来的 | `breakdown`（基础 / 遗物 / 心情 / 连锁四段） |
| 我拿到了什么 | `rewards`（金币、经验、棋子、纪念物、宝箱） |

## 4. 时序

```text
局内结束 → SYS-203 出 LevelOutcome → SYS-308 出 RewardBundle
        → SYS-405 build_result → 展示 → 玩家选择
        → [人生事件]（SYS-309）→ SYS-406 进关准备 → Playing
```

进关准备是**唯一允许改装备的地方**：确认后立刻快照进 `LevelRun`，之后界面不再写这些数据。

## 5. 边界与异常

| 情况 | 处理 |
| --- | --- |
| 结算时 `reason` 为空但 `won == false` | 显示通用失败文案，记 error（说明判定漏了一条） |
| 玩家在结算面板退出 | 奖励已落库，不重复发 |
| 进关准备时把遗物换成两个结构类 | 确认按钮禁用并说明原因 |
| 携带道具数 > 槽位 | 同上，禁用确认 |
| 图鉴里未获得的棋子 | 显示剪影，不显示名字 |
| 引导卡片与可操作区重叠 | 卡片放在棋盘外侧，禁止覆盖棋盘 |
| 同一机制触发两次 | `TutorialState.shown` 去重，只提示一次 |
| 玩家跳过所有剧情 | 引导照常出现（引导与剧情是两套开关） |

## 6. 验收清单

**SYS-405**

- [ ] 三种失败原因文案各不相同，且与关卡 `lose` 台词不冲突
- [ ] 结算分项之和等于显示的总分
- [ ] 奖励列表与实际落库一致（金币/棋子/纪念物）
- [ ] 「重玩」不清空已记录的最高星级

**SYS-406**

- [ ] 进关准备能同时改遗物与携带道具
- [ ] 结构类互斥、槽位上限在确认前就禁用
- [ ] 目标积分显示含遗物修正（如 12,600 (+5%)）
- [ ] 图鉴显示未获得项的剪影与获取来源
- [ ] 设置改音量立即生效，重启后保留

**SYS-407**

- [ ] 每个机制只提示一次；重启游戏不重复提示
- [ ] 引导卡片不遮挡棋盘与按钮
- [ ] 跳过剧情的玩家仍会看到引导
- [ ] 三职业都走一遍，提示不重复、不遗漏

## 7. 待定

1. 引导是弹窗卡片还是箭头指示？当前**卡片 + 高亮**，实现成本低但打断感强，需实测。
2. 图鉴是否需要「收藏进度」（如 12/15）？当前只显示单枚状态。
3. 是否允许在结算面板直接买道具（「再打一次」前顺手买）？当前**不允许**，必须回主界面，以免结算流程复杂化。
