# EM-Core AD 全系统数据流定义 V1.0

> 版本：V1.0  
> 定稿日期：2026-05-19  
> 原创提出者：文波福  
> 适用领域：高阶自动驾驶（L4/L5）全无人驾驶及高级辅助驾驶  
> 所属体系：EM-Core AD 自动驾驶认知系统  
> 配套仓库：EM-Core-AD-Spec（总规范）｜ AD-mlnf-mem（记忆中枢）｜ AD-ecc-brain（认知大脑）｜ AD-mcc-cerebellum（运动小脑）


## 一、文档定位

本文档定义 EM-Core AD 自动驾驶认知系统中 **三大核心模块之间** 以及 **模块与外部世界之间** 的数据流动关系、通信总线划分、消息类型、数据格式与时序约束。是系统集成、模块联调、接口开发的唯一数据流依据。

三大核心模块：

| 模块 | 全称 | 仓库 | 职责 |
|------|------|------|------|
| MLNF-Mem | 双漏斗记忆中枢 | AD-mlnf-mem | 长期经验存储、驾驶员画像、自成长经验管理 |
| ECC | 认知大脑 | AD-ecc-brain | 场景理解、意图预判、决策输出、安全降级、资源调度 |
| MCC | 运动小脑 | AD-mcc-cerebellum | 方向盘、油门、刹车、灯光、档位的毫秒级平顺执行 |


## 二、通信总线体系

### 2.1 三大总线

| 总线名称 | 通信双方 | 传输层 | 消息模式 | 实时性要求 |
|----------|----------|--------|----------|:----------:|
| **MemoryBus** | MLNF-Mem ↔ ECC | 共享内存 / ZeroMQ / DDS | 请求-响应 + 事件发布 | 软实时（≤50ms） |
| **CerebellumBus** | ECC → MCC | CAN / EtherCAT / 共享内存 | 周期性指令下发 + 状态回传 | 硬实时（≤10ms） |
| **感知数据总线** | 传感器 → ECC | 车载以太网 / GMSL | 原始数据流推送 | 硬实时（≤5ms） |

### 2.2 总线隔离原则

- **MemoryBus**：承载认知层与记忆层之间的经验查询、经验写入、配置同步等非实时数据流。不传输原始感知数据。
- **CerebellumBus**：承载 ECC 向 MCC 下发的目标级行驶意图指令，以及 MCC 向 ECC 回传的执行状态与偏差报告。
- **感知数据总线**：独立于认知记忆总线，直接连接传感器阵列与 ECC 情境解析模块。
- **三大总线物理隔离**，防止高带宽感知数据冲击记忆查询，防止运动控制延迟受记忆操作影响。


## 三、核心数据流图谱

### 3.1 系统初始化数据流

```
系统上电 → 全车自检
    ↓
加载世界模型（只读分区）→ 加载交通法规库（只读分区）
    ↓
校验 MLNF-Mem 漏斗数据完整性
    ↓
激活默认驾驶模式（人工驾驶）
    ↓
等待驾驶员身份识别（漏斗一）
    ↓
系统就绪
```

**关键消息：**

| 步骤 | 总线 | 消息类型 | 发送方 | 接收方 | 内容 |
|:---:|------|----------|--------|--------|------|
| 1 | MemoryBus | `SYSTEM_STARTUP` | ECC-12 | MLNF-Mem ad-01 | 启动自检结果 |
| 2 | MemoryBus | `WM_LOAD_CONFIRM` | ECC-01 | MLNF-Mem ad-44 | 世界模型版本号、哈希 |
| 3 | MemoryBus | `LAW_LOAD_CONFIRM` | ECC-05 | MLNF-Mem ad-45 | 法规库版本号、哈希 |
| 4 | MemoryBus | `MEM_INTEGRITY_CHECK` | MLNF-Mem ad-01 | ECC-12 | 漏斗数据完整性报告 |
| 5 | MemoryBus | `DRIVER_ID_RESULT` | MLNF-Mem ad-04 | MLNF-Mem ad-02 | 驾驶员身份信息 |

### 3.2 自动驾驶主循环数据流

```
传感器数据 → ECC-01 情境解析 → 写入世界模型（动态更新）
    ↓
ECC-01 → MemoryBus → MLNF-Mem ad-44 查询目标分类
ECC-03 → MemoryBus → MLNF-Mem ad-45 查询适用法规
ECC-03 → MemoryBus → MLNF-Mem ad-46 查询情绪意图
ECC-04 → MemoryBus → MLNF-Mem ad-03 查询历史经验
    ↓
ECC-04 心智模拟 → 多方案推演 → 四维评估（安全/合规/效率/舒适）
    ↓
ECC-05 伦理仲裁 → 合规终审 → 输出最优方案
    ↓
ECC-12 → CerebellumBus → MCC 下发标准化行驶意图
    ↓
MCC 执行 → 方向盘/油门/刹车/灯光/档位
    ↓
MCC → CerebellumBus → ECC-12 回传执行状态
    ↓
ECC-08 元认知 → MemoryBus → MLNF-Mem 写入本次经验
```

**关键消息：**

| 步骤 | 总线 | 消息类型 | 发送方 | 接收方 | 内容 |
|:---:|------|----------|--------|--------|------|
| 1 | MemoryBus | `WM_QUERY` | ECC-01 | ad-44 | 目标ID列表 → 返回分类+风险向量 |
| 2 | MemoryBus | `LAW_QUERY` | ECC-03 | ad-45 | 场景条件 → 返回适用法规清单 |
| 3 | MemoryBus | `EMOTION_QUERY` | ECC-03 | ad-46 | 目标ID → 返回情绪状态+意图 |
| 4 | MemoryBus | `EXPERIENCE_QUERY` | ECC-04 | ad-01 | 场景标签 → 返回匹配经验列表 |
| 5 | CerebellumBus | `DRIVING_INTENT` | ECC-12 | MCC-01 | 目标车道、目标速度、约束参数 |
| 6 | CerebellumBus | `EXECUTION_STATUS` | MCC-36 | ECC-12 | 实际执行偏差、完成状态 |
| 7 | MemoryBus | `EXPERIENCE_WRITE` | ECC-08 | ad-03 | 场景特征+决策动作+执行结果 |

### 3.3 模式切换数据流

```
驾驶模式切换信号（人工↔自动驾驶）
    ↓
ECC-12 → MemoryBus → MLNF-Mem ad-01 下发模式切换指令
    ↓
MLNF-Mem ad-01:
    - 冻结源漏斗写入
    - 激活目标漏斗
    - 双漏斗只读（0.5秒内完成）
    ↓
MLNF-Mem ad-01 → MemoryBus → ECC-12 返回切换完成确认
    ↓
ECC-12 → CerebellumBus → MCC-01 同步新的驾驶模式
```

**关键消息：**

| 步骤 | 总线 | 消息类型 | 发送方 | 接收方 | 内容 |
|:---:|------|----------|--------|--------|------|
| 1 | MemoryBus | `MODE_SWITCH` | ECC-12 | ad-01 | 切换类型（人工→自动/自动→人工/紧急接管） |
| 2 | MemoryBus | `MODE_SWITCH_ACK` | ad-01 | ECC-12 | 切换完成确认 |
| 3 | CerebellumBus | `MODE_SYNC` | ECC-12 | MCC-01 | 当前驾驶模式 |

### 3.4 安全降级数据流

```
ECC-08 元认知 检测到置信度 C_total < 阈值
    ↓
ECC-08 → 内部 → ECC-05 伦理仲裁确认降级等级
    ↓
ECC-05 → MemoryBus → MLNF-Mem ad-01 触发安全事件
    ↓
ECC-12 → CerebellumBus → MCC-01 下发降级限速指令
    ↓
MCC 执行降级动作（限速/禁止变道/双闪/靠边停车）
    ↓
ECC-12 → MemoryBus → MLNF-Mem ad-51 记录安全事件日志
```

**关键消息：**

| 步骤 | 总线 | 消息类型 | 发送方 | 接收方 | 内容 |
|:---:|------|----------|--------|--------|------|
| 1 | MemoryBus | `SAFETY_EVENT` | ECC-05 | ad-01 | 事件类型、降级等级、触发条件 |
| 2 | CerebellumBus | `DEGRADE_INSTRUCTION` | ECC-12 | MCC-01 | 限速值、禁止变道标记、双闪指令 |
| 3 | MemoryBus | `SAFETY_LOG` | ECC-12 | ad-51 | 完整安全事件记录 |

### 3.5 经验晋升与遗忘数据流（漏斗二内部）

```
经验写入 L1 → 停留满24h → L1时序衰减判定
    ↓
满足晋升条件 → L1→L2 层级搬运 → L2存储
    ↓
停留满7日且 I值达标 → L2→L3 晋升
    ↓
失败经验 → ad-43 三道安全仲裁 → 通过则晋升，驳回则保留L3警示
    ↓
停留满30日且 I值达标 → L3→L4 晋升
    ↓
停留满90日且 I≥0.80 且复用≥10次 → L4→L5 晋升（终身锁定）
    ↓
低I值经验 → ad-40 遗忘阈值判定 → ad-41 复用校验 → ad-42 执行删除/归档
```

### 3.6 驾驶员画像数据流（漏斗一内部）

```
驾驶员落座 → ad-04 身份识别（中控屏/座椅记忆/人脸）
    ↓
ad-02 匹配/创建子画像槽 → ad-06 隔离管控
    ↓
ad-07 持续观测驾驶行为（CAN总线 100Hz）
    ↓
ad-08 上下文场景标记（查询世界模型）
    ↓
ad-09 行为判定标签（查询法规库）→ 优良/陋习/应急
    ↓
ad-10 行为累积统计（近7日/近30日/总累计）
    ↓
ad-11 驾驶辅助提醒（车内语音+仪表）
```


## 四、消息格式标准

### 4.1 通用消息信封

所有 MemoryBus 消息遵循以下标准信封格式：

```
{
    "msg_id": "msg-xxxxxxxxxxxx",          // 全局唯一消息ID
    "source_module": "ad-01",              // 来源模块编号
    "target_module": "ad-44",              // 目标模块编号
    "msg_type": "WM_QUERY",                // 消息类型（见4.2）
    "priority": "HIGH",                     // CRITICAL / HIGH / NORMAL / LOW
    "timestamp": 1716123456.789,           // UTC时间戳（毫秒精度）
    "correlation_id": "req-xxxxxxxxxxxx",  // 关联请求ID（请求-响应匹配）
    "payload": { ... }                     // 消息体（见4.3各消息定义）
}
```

### 4.2 消息类型枚举

| 消息类型 | 优先级 | 方向 | 说明 |
|----------|:---:|------|------|
| `WM_QUERY` | HIGH | ECC → ad-44 | 世界模型目标查询 |
| `WM_UPDATE` | NORMAL | ECC → ad-44 | 世界模型动态更新 |
| `LAW_QUERY` | HIGH | ECC → ad-45 | 法规库场景查询 |
| `EMOTION_QUERY` | HIGH | ECC → ad-46 | 情绪意图查询 |
| `EXPERIENCE_QUERY` | HIGH | ECC → ad-01 | 经验查询 |
| `EXPERIENCE_WRITE` | HIGH | ECC → ad-03 | 经验写入 |
| `MODE_SWITCH` | CRITICAL | ECC → ad-01 | 模式切换指令 |
| `SAFETY_EVENT` | CRITICAL | ECC → ad-01 | 安全事件通知 |
| `DRIVING_INTENT` | CRITICAL | ECC → MCC | 行驶意图指令 |
| `EXECUTION_STATUS` | HIGH | MCC → ECC | 执行状态回传 |
| `STATUS_REPORT` | NORMAL | 双向 | 周期性状态汇报 |
| `CONFIG_CHANGE` | HIGH | 双向 | 配置变更同步 |
| `SYSTEM_STARTUP` | HIGH | ECC → ad-01 | 系统启动通知 |
| `ACK` | NORMAL | 双向 | 通用确认回执 |
| `ERROR` | HIGH | 双向 | 异常/错误通知 |

### 4.3 核心消息 Payload 定义

**EXPERIENCE_QUERY（经验查询）：**
```
{
    "query_id": "q-xxxxxxxxxxxx",
    "scene_label": "高速巡航",
    "query_conditions": {
        "slot_id": 15,
        "min_i_value": 0.4,
        "max_results": 10
    },
    "driving_mode": "autonomous"
}
```

**EXPERIENCE_WRITE（经验写入）：**
```
{
    "entry_id": "EXP-xxxxxxxxxxxx",
    "scene_label": "高速巡航",
    "experience_content": {
        "behavior_type": "跟车",
        "decision_action": { "target_speed": 100, "follow_distance": 2.3 },
        "scene_features": { "road_level": "高速公路", "weather": "晴", "ttc": 3.5 }
    },
    "i0_value": 0.55,
    "s_value": 0.30,
    "v_value": 0.60,
    "source_slot_id": 15
}
```

**DRIVING_INTENT（行驶意图指令）：**
```
{
    "intent_type": "CRUISE",               // CRUISE / BRAKE / LANE_CHANGE / TURN / PARK
    "target_lane": 2,
    "target_speed_kmh": 100,
    "max_accel_ms2": 2.0,
    "max_brake_ms2": 3.0,
    "max_lateral_jerk_ms3": 3.0,
    "constraints": {
        "follow_time_gap_s": 2.0,
        "min_ttc_s": 3.0
    }
}
```


## 五、时序约束

| 数据流路径 | 最大延迟 | 超时处理 |
|-----------|:------:|----------|
| ECC → MLNF-Mem 经验查询 | 50ms | 返回缓存结果或空 |
| ECC → MLNF-Mem 经验写入 | 100ms | 写入L1暂存，异步确认 |
| ECC → MCC 行驶意图下发 | 10ms | 使用上一帧指令保持 |
| MCC → ECC 执行状态回传 | 10ms | 触发偏差告警 |
| 模式切换（双漏斗） | 500ms | 超时重试，双漏斗只读 |
| 安全降级指令 | 10ms | 立即执行最大保守策略 |
| 世界模型查询 | 50ms | 降级使用通用标签 |
| 法规库查询 | 30ms | 降级使用内置规则 |


## 六、数据流安全约束

| 约束编号 | 内容 | 涉及总线 |
|:---:|------|:---:|
| DF-S01 | 漏斗一数据绝对禁止流向 ECC 决策链路，编译期硬编码拦截 | MemoryBus |
| DF-S02 | ECC-12 是 ECC 唯一对外通信出口，其他 ECC 模块不得直接访问外部总线 | MemoryBus / CerebellumBus |
| DF-S03 | 感知数据总线与 MemoryBus 物理隔离，原始传感器数据不经过记忆系统 | 感知总线 |
| DF-S04 | 安全事件消息享有最高优先级，任何情况下优先传输和处理 | MemoryBus / CerebellumBus |
| DF-S05 | L5 核心层写入必须经过 ad-29 硬件写保护临时解除 + ad-30 安全令牌验证 | MemoryBus |
| DF-S06 | 所有跨系统消息全量写入 ad-51 不可变日志 | MemoryBus |


## 七、附录：总线消息流向矩阵

| 消息类型 | 发送方 | 接收方 | 总线 | 触发条件 | 频率 |
|----------|--------|--------|------|----------|:---:|
| WM_QUERY | ECC-01 | ad-44 | MemoryBus | 每次场景理解 | ~20Hz |
| WM_UPDATE | ECC-01 | ad-44 | MemoryBus | 检测到新目标 | 事件驱动 |
| LAW_QUERY | ECC-03/05 | ad-45 | MemoryBus | 每次推理/仲裁 | ~20Hz |
| EMOTION_QUERY | ECC-03 | ad-46 | MemoryBus | 检测到行人 | 事件驱动 |
| EXPERIENCE_QUERY | ECC-04 | ad-01 | MemoryBus | 每次心智模拟 | ~10Hz |
| EXPERIENCE_WRITE | ECC-08 | ad-03 | MemoryBus | 每次决策完成 | ~10Hz |
| MODE_SWITCH | ECC-12 | ad-01 | MemoryBus | 驾驶模式变更 | 事件驱动 |
| SAFETY_EVENT | ECC-05 | ad-01 | MemoryBus | 安全事件触发 | 事件驱动 |
| DRIVING_INTENT | ECC-12 | MCC-01 | CerebellumBus | 每决策周期 | 100Hz |
| EXECUTION_STATUS | MCC-36 | ECC-12 | CerebellumBus | 每控制周期 | 100Hz |
| STATUS_REPORT | ad-01 | ECC-12 | MemoryBus | 周期性上报 | 1Hz |
| CONFIG_CHANGE | ad-35 | ECC | MemoryBus | 参数变更时 | 事件驱动 |



## 八、开源协议

本架构（含理论、定义、规则、架构图、消息格式等全部内容）采用 **CC BY 4.0**（知识共享署名 4.0 国际许可证）进行全球开源授权。

- 任何个人、团队、企业均可自由使用、修改、扩展、集成及商业化落地
- 必须显著保留原作者署名：**文波福**
- 不得抹去、隐藏或弱化原作者署名
- 架构首创权永久归属原作者，不可剥夺、不可转移

完整的许可证文本见：https://creativecommons.org/licenses/by/4.0/legalcode


## 九、文档元信息

| 项 | 内容 |
|----|------|
| 文档名称 | EM-Core AD 全系统数据流定义 |
| 文档版本 | V1.0 |
| 所属仓库 | EM-Core-AD-Spec |
| 配套仓库 | AD-mlnf-mem / AD-ecc-brain / AD-mcc-cerebellum |
| 原创提出者 | 文波福 |
| 定稿日期 | 2026-05-19 |
| 底层架构 | EM-Core 具身AGI总架构 + MLNF-Mem 多级嵌套漏斗记忆与经验中枢 |
| 开源协议 | CC BY 4.0 |
| 首发平台 | Gitee: expanding-research / GitHub: WenBofu-cy |


*本文档为 EM-Core AD 全系统数据流定义 V1.0，是系统集成、模块联调、接口开发的唯一数据流依据。与 EM-Core-AD 架构白皮书互补，白皮书为总纲，本文档为工程落地规范。*