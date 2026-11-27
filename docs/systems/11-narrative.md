# 11 叙事：人生事件与结局

> 覆盖系统：SYS-309
> 服务里程碑：M7
> 依赖：SYS-301 职级、SYS-307 金币

## 1. 职责边界

**负责**：关卡之间的「人生事件」（二选一）触发与效果落地；职业结局卡的生成与记录。

**不负责**：

- 关卡内台词（`lines` 在关卡配置里，SYS-405 直接读）
- 剧情分支树（**不做**，见设计文档 §7.4）

一句话：**它是「人生模拟」的那层皮，且必须随时可跳过。**

## 2. 数据结构

```rust
pub struct LifeEvent {
    pub id: EventId,
    pub title: String,
    pub body: String,
    pub options: Vec<EventOption>,
}

pub struct EventOption {
    pub label: String,
    pub effect: EventEffect,
    pub hint: String,          // 玩家能看到的后果说明
}

pub enum EventEffect {
    NextLevelMoves(i32),       // +2 步 / -5% 目标
    NextLevelTarget(f32),      // 倍率
    Gold(i32),
    Exp(u32),
    GrantRelic(RelicId),
    GrantItem(ItemId),
}

pub struct CareerEnding {
    pub career: CareerId,
    pub title: String,         // 「米其林三星主厨」
    pub body: String,
    pub stars_total: u32,
}
```

## 3. 接口

```rust
pub fn maybe_trigger(
    career: CareerId, cleared_level: u32, rng: &mut BoardRng,
) -> Option<LifeEvent>;

pub fn apply(
    opt: &EventOption, pending: &mut PendingModifiers, vitals: &mut Vitals, progress: &mut CareerProgress,
);

pub fn ending_for(career: CareerId, stars_total: u32) -> CareerEnding;
```

### 触发规则

| 项 | 规则 |
| --- | --- |
| 时机 | 通关第 2 关之后，每 2–3 关一次（`cleared_level % 3 == 2`） |
| 频率 | 每职业 3 次左右（8 关内） |
| 可跳过 | 是，跳过则视为「不选」，不留任何效果 |
| 效果范围 | **只影响下一关**，关内即消耗掉，不累积 |
| 文案量 | MVP 每人 6–8 条，按职业各写一套 |

## 4. 时序

```text
通关 → 结算面板 → [人生事件]（若触发）→ 进关准备 RelicSelect → 下一关
```

- 事件必须发生在**结算之后、进关准备之前**，因为它的效果要体现在下一关的起始条件里。
- `pending_modifiers` 只存活一关，进关时被 `LevelRun` 读取并清空。

## 5. 边界与异常

| 情况 | 处理 |
| --- | --- |
| 玩家跳过事件 | 不应用任何效果，不影响后续触发概率 |
| 同一关反复重玩 | 不再触发（只在首次通关后触发一次） |
| 事件给的金币导致超额 | 正常累加，无上限 |
| 事件给的遗物已拥有 | 折算成 100 金币（复用 SYS-305 的重复处理） |
| 结局卡在最后一关后生成 | 只生成一次，重复通关不再弹 |
| 文案缺失（配置漏写） | 用占位文本「……」并记 warning，不崩 |

## 6. 验收清单

- [ ] 每职业 8 关内触发 2–3 次，不会连续两关都触发
- [ ] 跳过事件后下一关的起始条件与未触发时一致
- [ ] 「下一关 +2 步」只生效一关，第二关恢复
- [ ] 「下一关目标 -5%」与遗物的目标修正**可叠加**，且 UI 显示合计值
- [ ] 事件给的金币/经验立即写入进度
- [ ] 最后一关通关后弹出结局卡，标题与职业匹配
- [ ] 结局卡重复通关不再弹出

## 7. 待定

1. 事件是否要按职业写不同文案？当前**是**（每职业一套），但结构共用。
2. 是否允许「不选」作为第三种选项（等于放弃）？当前跳过即放弃，不再单独给第三项。
3. 结局是否要按星级分档（3 星「传奇厨师」/ 1 星「普通厨师」）？当前只有一档，加档会显著增加文案量。
