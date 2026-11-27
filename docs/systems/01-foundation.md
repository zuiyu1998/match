# 01 基础设施：配置 · 存档 · 音频 · 输入

> 覆盖系统：SYS-001、SYS-002、SYS-003、SYS-004
> 服务里程碑：M4
> 依赖：无（本层被所有人调用，不主动触发玩法）

## 1. 职责边界

**负责**：启动与配置加载、存档读写与迁移、音频总线与音效池、输入到意图事件的翻译。

**不负责**：

- **不主动触发玩法**：存档什么时候写由 SYS-301/307 决定，本层只提供 `save()`。
- 不做任何规则判定（连「金币够不够」都不在这里）。

一句话：**它是管道，不是大脑。**

## 2. 数据结构

```rust
// SYS-001
pub struct GameConfig {
    pub careers: HashMap<CareerId, CareerConfig>,
    pub levels: HashMap<(CareerId, u32), LevelConfig>,
    pub relics: HashMap<RelicId, RelicConfig>,
    pub items: HashMap<ItemId, ItemConfig>,
}

pub struct LevelConfig {
    pub id: u32, pub rank: u8, pub name: String,
    pub moves: u32, pub target_points: u32,
    pub stars: (u32, u32),                  // (2星, 3星)
    pub vitals: (i16, i16),                 // (stamina, mood)
    pub obstacles: Vec<ObstacleSpec>,
    pub seed: u64,
    pub lines: (String, String, String),    // intro / win / lose
}

// SYS-002
pub struct SaveFile {
    pub version: u32,
    pub careers: Vec<CareerProgress>,
    pub pieces: PieceCollection,
    pub relics: RelicBook,
    pub inventory: Inventory,
    pub gold: i32,
    pub pity_counter: u32,
    pub settings: Settings,
    pub seen_events: HashSet<EventId>,
}

// SYS-004
pub enum Intent {
    Swap { a: IVec2, b: IVec2 },
    SelectItem(ItemId),
    ConfirmTarget(Vec<IVec2>),
    CancelTarget,
    Pause,
}
```

## 3. 接口

```rust
// SYS-001
pub fn load_all(root: &Path) -> Result<GameConfig, ConfigError>;
// 错误必须具体：Err(ConfigError::MissingField { file, field })

// SYS-002
pub fn load(path: &Path) -> Result<SaveFile, SaveError>;
pub fn save(path: &Path, s: &SaveFile) -> Result<(), SaveError>;   // 原子写

// SYS-003
pub fn play_sfx(id: SfxId, bus: Bus, pitch: f32);
pub fn set_bus_volume(bus: Bus, v: f32);
pub fn pitch_for_cascade(step: u32) -> f32;   // 连锁升调

// SYS-004
pub fn poll(input: &InputState) -> Option<Intent>;
pub fn lock();   // 由 SYS-205 在非 Idle 状态调用
```

### 存档原子写

```text
1. 写 <path>.tmp
2. fsync
3. rename <path>.tmp → <path>
4. 旧文件保留为 <path>.bak
```

断电只会丢最后一次写，不会产生半截 JSON。**禁止**「先删旧文件再写新文件」。

## 4. 时序

- `Boot` 状态：`load_all` → `load(save)` → 失败则用默认档并提示。
- `Playing`：`poll` 每帧产出至多一个 `Intent`，交给 SYS-205 决定是否接受。
- 存档写入：仅在「通关结算后」「购买后」「退出时」三处，由上层调用。

## 5. 边界与异常

| 情况 | 处理 |
| --- | --- |
| 存档损坏（JSON 解析失败） | 尝试 `.bak`；仍失败则新档 + 明确提示，不静默覆盖 |
| 存档版本高于当前 | 拒绝加载并提示「存档来自更新的版本」 |
| 配置缺字段 | 报错到具体文件与字段名，启动失败（不带病运行） |
| 配置里元素表为空 | 同上 |
| 音频设备缺失 | 静音运行，不崩，日志记一次 |
| 同一音效 20 次/秒 | 超过并发上限的请求丢弃（连锁时会瞬间触发大量） |
| 拖拽距离很小 | 视为点击（阈值 8 px） |
| 输入锁期间点击 | 直接丢弃，不缓存 |

## 6. 验收清单

- [ ] 配置文件缺字段时，报错信息包含文件名与字段名
- [ ] 强杀进程后重启，存档可正常加载（不出现半截文件）
- [ ] 旧版本存档迁移后，关卡进度、金币、棋子、遗物全部保留
- [ ] 存档损坏时自动降级到 `.bak`
- [ ] 连锁 5 次时音效音高依次递增且不破音
- [ ] 输入锁期间点击不产生 `Intent`
- [ ] 拖拽 8 px 以内按点击处理

## 7. 待定

1. 存档是否加密/校验（防手改）？当前**不加密**，只做结构校验。单机游戏手改属玩家自由。
2. 是否需要多存档位？当前单档。
3. 音效并发上限的具体数值（当前 32）需实测。
