# EM-Core AD 全系统统一接口规范 V1.0

> 版本：V1.0
> 定稿日期：2026-05-19
> 原创提出者：文波福
> 开源协议：CC BY 4.0
> 所属体系：EM-Core AD 自动驾驶认知系统
> 配套仓库：EM-Core-AD-Spec（总规范）｜ AD-mlnf-mem（记忆中枢）｜ AD-ecc-brain（认知大脑）｜ AD-mcc-cerebellum（运动小脑）


## 一、文档定位

本文档为 EM-Core AD 三大核心模块之间所有通信接口的**唯一标准化定义**。涵盖：

- **消息格式规范**：通用信封、字段类型、命名规则
- **总线契约**：MemoryBus / CerebellumBus 的读写权限与数据类型
- **标准化数据结构**：所有跨模块消息的完整字段定义
- **校验规则**：字段合法性、取值范围、超时处理

与《全系统数据流定义》的关系：数据流定义描述“谁在什么时候给谁发什么消息”，本接口规范定义“消息具体长什么样”。


## 二、通用消息信封

### 2.1 MemoryBus 消息信封

```
MessageEnvelope {
    msg_id:          String(32),        // 全局唯一消息ID，格式 "msg-{12位hex}"
    source_module:   String(16),        // 来源模块编号，如 "ad-01", "ECC-04"
    target_module:   String(16),        // 目标模块编号
    msg_type:        MessageType,       // 消息类型枚举
    priority:        MessagePriority,   // CRITICAL / HIGH / NORMAL / LOW
    timestamp:       Float64,           // UTC时间戳（秒，毫秒精度）
    correlation_id:  String(32)|Null,   // 关联请求ID，用于请求-响应匹配
    payload:         Dict,              // 消息体，见各消息定义
    checksum:        String(16)         // payload的MD5哈希（前16位）
}
```

### 2.2 CerebellumBus 消息信封

```
CerebellumEnvelope {
    msg_id:          String(32),
    source_module:   String(16),        // "ECC-12" 或 "MCC-01"
    target_module:   String(16),        // "MCC-01" 或 "ECC-12"
    msg_type:        CerebellumMsgType,
    priority:        MessagePriority,   // 通常为 CRITICAL
    timestamp:       Float64,
    sequence_num:    UInt32,            // 序列号，用于检测丢帧
    payload:         Dict,
    checksum:        String(16)
}
```

### 2.3 优先级定义

| 优先级 | 用途 | 延迟上限 |
|:---:|------|:---:|
| **CRITICAL** | 安全事件、紧急熔断、模式切换 | 10ms |
| **HIGH** | 经验查询、法规查询、情绪查询、执行回执 | 50ms |
| **NORMAL** | 周期性状态上报、统计报告、日志写入 | 200ms |
| **LOW** | 调试信息、非关键通知 | 500ms |


## 三、MemoryBus 标准化消息定义

### 3.1 世界模型查询 WM_QUERY

**方向**：ECC → ad-44
**优先级**：HIGH
**超时**：50ms

```
WM_QUERY_Payload {
    query_id:        String(32),        // 查询唯一ID
    query_type:      Enum("target"|"scene"),
    // 目标查询模式
    entity_ids:      List[String(64)]|Null,  // 目标ID列表
    // 场景查询模式
    scene_features:  {
        road_level:  Enum("高速公路"|"城市快速路"|"城市主干道"|"次干道"|"支路"|"未分级"),
        road_type:   Enum("沥青"|"水泥"|"泥土"|"碎石"|"沙土"|"积水"|"结冰"|"积雪"),
        lane_count:  UInt8(1-8),
        weather:     Enum("晴"|"雨"|"暴雨"|"雪"|"暴雪"|"雾"|"大雾"|"沙尘暴"),
        lighting:    Enum("日间"|"夜间"|"隧道"|"微光"|"无光"),
        traffic_sign_density: Enum("高"|"中"|"低"|"无"),
        special_flags: List[Enum("施工区"|"事故现场"|"临时管制"|"积水"|"结冰")]|Null
    }|Null,
    source_module:   String(16)          // 请求来源模块
}
```

**响应**：`WM_QUERY_RESPONSE`

```
WM_QUERY_RESPONSE_Payload {
    query_id:        String(32),
    success:         Bool,
    // 目标查询结果
    entities:        List[EntityInfo]|Null,
    // 场景查询结果
    scene_category:  Enum("highway_cruise"|"urban_intersection"|"parking_low_speed"|
                          "special_environment"|"general_driving"|"rural_road")|Null,
    scene_confidence: Float32(0.0-1.0),
    message:         String|Null
}

EntityInfo {
    entity_id:       String(64),
    target_class:    Enum("CLASS_1"|"CLASS_2"|"CLASS_3"|"CLASS_4"|"CLASS_5"),
    risk_vector: {
        occurrence_prob:      Float32(0.0-1.0),
        lane_intrusion_prob:  Float32(0.0-1.0),
        damage_severity:      Float32(0.0-1.0),
        composite_score:      Float32(0.0-1.0)
    },
    physical_attrs: {
        hardness:             UInt8(1-5),
        brittleness:          UInt8(1-5),
        mass:                 UInt8(1-5),
        friction_coefficient: Float32(0.0-1.0),
        movable:              Bool,
        max_speed:            Float32|Null
    }
}
```

### 3.2 经验查询 EXPERIENCE_QUERY

**方向**：ECC → ad-01
**优先级**：HIGH
**超时**：50ms

```
EXPERIENCE_QUERY_Payload {
    query_id:        String(32),
    scene_label:     String(64),         // 场景标签
    query_conditions: {
        slot_id:          UInt8|Null,    // 限定分槽
        min_i_value:      Float32(0.0-1.0)|Null,
        max_results:      UInt8(1-100),
        force_majeure_only: Bool|Null,
        result_label_filter: Enum("成功优化"|"策略失误"|"不可抗力场景")|Null
    },
    driving_mode_mark: Enum("manual"|"autonomous"|"emergency_takeover"),
    source_module:   String(16)
}
```

**响应**：`EXPERIENCE_QUERY_RESPONSE`

```
EXPERIENCE_QUERY_RESPONSE_Payload {
    query_id:        String(32),
    matched_entries: List[ExperienceEntry],
    importance_sorted: Bool,
    total_matched:   UInt16
}

ExperienceEntry {
    entry_id:        String(32),
    i_value:         Float32(0.0-1.0),
    s_value:         Float32(0.0-1.0),
    v_value:         Float32(0.0-1.0),
    c_value:         Float32(0.0-1.0),
    current_layer:   Enum("L1"|"L2"|"L3"|"L4"|"L5"),
    scene_label:     String(64),
    result_label:    String(32),
    force_majeure:   Bool,
    source_slot_id:  UInt8,
    summary:         String(256)         // 经验摘要
}
```

### 3.3 经验写入 EXPERIENCE_WRITE

**方向**：ECC → ad-03
**优先级**：HIGH

```
EXPERIENCE_WRITE_Payload {
    entry_id:        String(32),
    scene_label:     String(64),
    experience_content: {
        behavior_type:    Enum("跟车"|"变道"|"制动"|"加速"|"减速"|"转弯"|"路口通行"|"让行"|"停车"|"起步"),
        decision_action:  Dict,           // 决策动作参数
        scene_features:   {               // 场景特征
            road_level:   String(32),
            road_type:    String(32),
            weather:      String(16),
            lighting:     String(16),
            ttc:          Float32,
            target_class: String(16)
        },
        execution_result: Enum("成功优化"|"策略失误"|"不可抗力场景"),
        force_majeure:    Bool
    },
    i0_value:        Float32(0.05-0.90),
    s_value:         Float32(0.0-1.0),
    v_value:         Float32(0.0-1.0),
    c_value:         Float32(0.0-1.0),
    source_slot_id:  UInt8,
    timestamp:       Float64
}
```

### 3.4 模式切换 MODE_SWITCH

**方向**：ECC → ad-01
**优先级**：CRITICAL
**超时**：500ms

```
MODE_SWITCH_Payload {
    switch_type:     Enum("manual_to_autonomous"|"autonomous_to_manual"|"emergency_takeover"),
    source_funnel:   Enum("funnel_one"|"funnel_two"|"both"),
    target_funnel:   Enum("funnel_one"|"funnel_two"|"both_readonly"),
    safety_params: {
        switch_timeout_ms:    UInt16(500),
        both_readonly_during: Bool,
        force_lock_emergency: Bool
    },
    timestamp:       Float64
}
```

### 3.5 安全事件 SAFETY_EVENT

**方向**：ECC → ad-01
**优先级**：CRITICAL

```
SAFETY_EVENT_Payload {
    event_type:      Enum("emergency_stop"|"collision"|"shutdown"|"degraded"),
    severity:        Enum("CRITICAL"|"HIGH"|"WARNING"),
    source_module:   String(16),
    trigger_reason:  String(256),
    affected_modules: List[String(16)],
    emergency_action: Enum("shutdown_all"|"pause_writes"|"lock_readonly"|"log_only"),
    timestamp:       Float64
}
```


## 四、CerebellumBus 标准化消息定义

### 4.1 行驶意图 DRIVING_INTENT

**方向**：ECC → MCC
**优先级**：CRITICAL
**频率**：100Hz
**超时**：10ms

```
DRIVING_INTENT_Payload {
    intent_type:     Enum("CRUISE"|"BRAKE"|"LANE_CHANGE"|"TURN"|"PARK"|"CHARGING"),
    target_lane:     UInt8(1-8)|Null,      // 目标车道编号
    target_speed_kmh: Float32(0-200),       // 目标车速
    // 纵向约束
    max_accel_ms2:   Float32(0-5.0),        // 最大加速度
    max_brake_ms2:   Float32(0-10.0),       // 最大制动减速度（紧急制动可达10）
    // 横向约束
    max_lateral_jerk_ms3: Float32(0-3.0),   // 最大横向冲击度
    target_steering_angle_deg: Float32|Null, // 目标方向盘转角（变道/转弯时）
    // 安全约束
    constraints: {
        follow_time_gap_s:  Float32(1.5-4.0),  // 跟车时距
        min_ttc_s:          Float32(1.0-5.0),  // 最小碰撞时间
        speed_limit_kmh:    Float32,            // 当前路段限速
        no_lane_change:     Bool                // 禁止变道（降级时）
    },
    // 灯光指令
    light_commands: {
        turn_signal:     Enum("OFF"|"LEFT"|"RIGHT"|"HAZARD"),
        headlight:       Enum("OFF"|"LOW"|"HIGH"|"AUTO"),
        brake_light:     Bool
    },
    sequence_num:    UInt32
}
```

### 4.2 执行状态回传 EXECUTION_STATUS

**方向**：MCC → ECC
**优先级**：HIGH
**频率**：100Hz

```
EXECUTION_STATUS_Payload {
    // 实际执行值
    actual_speed_kmh: Float32,
    actual_steering_deg: Float32,
    actual_accel_ms2: Float32,
    actual_brake_pressure_mpa: Float32,
    // 偏差
    speed_deviation_kmh: Float32,           // 实际-目标
    lateral_deviation_m: Float32,           // 横向位置偏差
    // 状态标记
    is_degraded:     Bool,                  // MCC是否处于降级模式
    active_safety_system: Enum("NONE"|"ABS"|"ESC"|"AEB"|"TCS"),
    // 故障码
    fault_codes:     List[String(16)]|Null,
    timestamp:       Float64,
    sequence_num:    UInt32                 // 与DRIVING_INTENT的sequence_num对应
}
```

### 4.3 降级指令 DEGRADE_INSTRUCTION

**方向**：ECC → MCC
**优先级**：CRITICAL

```
DEGRADE_INSTRUCTION_Payload {
    degrade_level:   Enum("NONE"|"LEVEL_1"|"LEVEL_2"|"LEVEL_3"),
    speed_limit_kmh: Float32,               // 强制限速
    no_lane_change:  Bool,                  // 禁止变道
    hazard_lights:   Bool,                  // 开启双闪
    pull_over:       Bool,                  // 靠边停车
    reason:          String(256),
    timestamp:       Float64
}
```

### 4.4 紧急熔断 EMERGENCY_SHUTDOWN

**方向**：ECC → MCC
**优先级**：CRITICAL（最高）
**超时**：5ms 内必须执行

```
EMERGENCY_SHUTDOWN_Payload {
    shutdown_type:   Enum("IMMEDIATE_BRAKE"|"CONTROLLED_STOP"|"HOLD_POSITION"),
    max_brake_ms2:   Float32,               // 目标减速度
    hazard_lights:   Bool,                  // 强制开启双闪
    trigger_reason:  Enum("COLLISION_IMMINENT"|"SYSTEM_FAULT"|"HUMAN_OVERRIDE"|"LOSS_OF_CONTROL"),
    timestamp:       Float64
}
```


## 五、消息校验规则

### 5.1 通用校验规则

| 校验项 | 规则 | 处理 |
|--------|------|------|
| 消息ID唯一性 | msg_id 在 24 小时内不重复 | 重复消息丢弃 |
| 优先级合法性 | priority ∈ {CRITICAL, HIGH, NORMAL, LOW} | 非法值降级为 LOW |
| 时间戳合理性 | timestamp 与当前时间偏差 ≤ 1s | 偏差过大上报告警 |
| checksum 校验 | payload MD5 前16位 = checksum | 校验失败丢弃 |
| 模块编号合法性 | source_module / target_module 在注册表中 | 非法编号丢弃 |

### 5.2 字段合法性校验

| 校验项 | 规则 |
|--------|------|
| Float32 范围 | 所有概率值 ∈ [0.0, 1.0] |
| UInt8 范围 | 所有等级值 ∈ [1, 5] |
| Enum 合法性 | 必须在枚举定义范围内 |
| 必填字段 | source_module, target_module, msg_type 不可为空 |

### 5.3 超时处理

| 消息类型 | 超时 | 处理 |
|----------|:---:|------|
| WM_QUERY | 50ms | 降级返回通用标签 |
| LAW_QUERY | 30ms | 降级使用内置规则 |
| EXPERIENCE_QUERY | 50ms | 返回空列表 |
| MODE_SWITCH | 500ms | 重试，双漏斗锁定只读 |
| DRIVING_INTENT | 10ms | 使用上一帧指令 |


## 六、模块间总线契约总表

| 消息类型 | 发送方 | 接收方 | 总线 | 读/写 | 优先级 | 频率 |
|----------|--------|--------|------|:---:|:---:|:---:|
| WM_QUERY | ECC-01 | ad-44 | MemoryBus | 读 | HIGH | ~20Hz |
| WM_QUERY_RESPONSE | ad-44 | ECC-01 | MemoryBus | 写 | HIGH | ~20Hz |
| WM_UPDATE | ECC-01 | ad-44 | MemoryBus | 写 | NORMAL | 事件驱动 |
| LAW_QUERY | ECC-03/05 | ad-45 | MemoryBus | 读 | HIGH | ~20Hz |
| EMOTION_QUERY | ECC-03 | ad-46 | MemoryBus | 读 | HIGH | 事件驱动 |
| EXPERIENCE_QUERY | ECC-04 | ad-01 | MemoryBus | 读 | HIGH | ~10Hz |
| EXPERIENCE_WRITE | ECC-08 | ad-03 | MemoryBus | 写 | HIGH | ~10Hz |
| MODE_SWITCH | ECC-12 | ad-01 | MemoryBus | 写 | CRITICAL | 事件驱动 |
| SAFETY_EVENT | ECC-05 | ad-01 | MemoryBus | 写 | CRITICAL | 事件驱动 |
| DRIVING_INTENT | ECC-12 | MCC-01 | CerebellumBus | 写 | CRITICAL | 100Hz |
| EXECUTION_STATUS | MCC-36 | ECC-12 | CerebellumBus | 读 | HIGH | 100Hz |
| DEGRADE_INSTRUCTION | ECC-12 | MCC-01 | CerebellumBus | 写 | CRITICAL | 事件驱动 |
| EMERGENCY_SHUTDOWN | ECC-12 | MCC-01 | CerebellumBus | 写 | CRITICAL | 事件驱动 |
| STATUS_REPORT | ad-01 | ECC-12 | MemoryBus | 写 | NORMAL | 1Hz |


## 七、版本历史

| 版本 | 日期 | 变更内容 |
|:---:|------|------|
| V1.0 | 2026-05-19 | 初始版本，定义 MemoryBus 8种消息 + CerebellumBus 4种消息的完整格式 |


## 八、开源协议

本架构（含理论、定义、规则、消息格式等全部内容）采用 **CC BY 4.0**（知识共享署名 4.0 国际许可证）进行全球开源授权。

- 任何个人、团队、企业均可自由使用、修改、扩展、集成及商业化落地
- 必须显著保留原作者署名：**文波福**
- 不得抹去、隐藏或弱化原作者署名
- 架构首创权永久归属原作者，不可剥夺、不可转移

完整的许可证文本见：https://creativecommons.org/licenses/by/4.0/legalcode


## 九、文档元信息

| 项 | 内容 |
|----|------|
| 文档名称 | EM-Core AD 全系统统一接口规范 |
| 文档版本 | V1.0 |
| 所属仓库 | EM-Core-AD-Spec |
| 配套仓库 | AD-mlnf-mem / AD-ecc-brain / AD-mcc-cerebellum |
| 原创提出者 | 文波福 |
| 定稿日期 | 2026-05-19 |
| 底层架构 | EM-Core 具身AGI总架构 + MLNF-Mem 多级嵌套漏斗记忆与经验中枢 |
| 开源协议 | CC BY 4.0 |
| 首发平台 | Gitee: expanding-research / GitHub: WenBofu-cy |


*本文档为 EM-Core AD 全系统统一接口规范 V1.0，与《全系统数据流定义》互补。数据流定义描述“谁在什么时候给谁发什么消息”，本文档定义“消息具体长什么样”。是 ECC 和 MCC 模块代码骨架的接口协议依据。*