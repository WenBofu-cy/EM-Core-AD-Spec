# EM-Core AD 小脑运动控制协议规范 V1.0

> 版本：V1.0
> 定稿日期：2026-05-19
> 原创提出者：文波福
> 开源协议：CC BY 4.0
> 所属体系：EM-Core AD 自动驾驶认知系统
> 配套仓库：EM-Core-AD-Spec（总规范）｜ AD-mlnf-mem（记忆中枢）｜ AD-ecc-brain（认知大脑）｜ AD-mcc-cerebellum（运动小脑）


## 一、文档定位

本文档定义 EM-Core AD 自动驾驶认知系统中 **MCC 运动小脑** 的标准化输出规范。MCC 是 ECC 大脑下发行驶意图的唯一执行端，负责将所有高层驾驶意图转化为车辆物理操控指令。

本文档涵盖：

- **操控对象列表**：方向盘、油门、制动、灯光、档位、雨刮、车身稳定
- **标准化指令格式**：每种操控对象的目标值、单位、取值范围、控制频率
- **安全边界约束**：物理动力学极限、法规硬约束、舒适度软约束
- **执行回执格式**：MCC 向 ECC 回传的实际执行状态与偏差报告
- **降级与紧急模式**：降级等级对应的操控约束、紧急熔断的强制动作

与《全系统统一接口规范》的关系：接口规范定义了消息信封和通用格式，本协议定义 MCC 操控指令的**领域特定内容**。


## 二、MCC 全域操控职责清单

| 操控对象 | 控制频率 | 输出类型 | 安全边界约束 |
|----------|:---:|------|------|
| 方向盘转向 | 100Hz | 目标转角（度）+ 转角速率上限（度/秒） | 转角速率 ≤ 500°/s，横向冲击度 ≤ 3m/s³ |
| 油门控制 | 100Hz | 目标开度（0-100%）+ 加速度上限（m/s²） | 纵向冲击度 ≤ 5m/s³ |
| 制动系统 | 200Hz | 目标制动压力（MPa）+ 减速度上限（m/s²） | 紧急制动建立 ≤ 100ms |
| 灯光系统 | 10Hz | 转向灯/远近光/双闪/刹车灯指令 | 转向灯提前 ≥ 3秒开启 |
| 档位切换 | 事件触发 | P/R/N/D 切换指令 | 仅完全静止可切入P档 |
| 雨刮与外设 | 10Hz | 雨刮速度、环境灯自动调控 | — |
| 车身姿态稳定 | 200Hz | 基于IMU的毫秒级姿态闭环修正 | 侧向加速度 ≤ 0.85g |


## 三、标准化操控指令定义

### 3.1 方向盘转向指令

**控制频率**：100Hz（10ms/帧）
**安全边界**：转角速率 ≤ 500°/s，横向冲击度 ≤ 3m/s³

```
SteeringCommand {
    target_angle_deg:        Float32,        // 目标方向盘转角（度），正值=左转，负值=右转
    max_angle_rate_deg_s:    Float32,        // 最大转角速率（度/秒），默认500
    steering_mode:           Enum(           // 转向模式
                                "ANGLE",         // 角度控制（常规变道、转弯）
                                "OFFSET",        // 偏移控制（避障微调）
                                "RATE"           // 速率控制（紧急避让）
                            ),
    lateral_jerk_limit_ms3:  Float32,        // 横向冲击度上限（m/s³），默认3.0
    reason:                  String(64),     // 转向原因：变道/转弯/避障/修正
    timestamp:               Float64,        // UTC时间戳
    sequence_num:            UInt32          // 序列号，与上一帧连续
}
```

**示例**：
```json
{
    "target_angle_deg": 15.0,
    "max_angle_rate_deg_s": 200.0,
    "steering_mode": "ANGLE",
    "lateral_jerk_limit_ms3": 2.0,
    "reason": "变道-向左",
    "timestamp": 1716123456.789,
    "sequence_num": 12345
}
```

### 3.2 油门控制指令

**控制频率**：100Hz
**安全边界**：纵向冲击度 ≤ 5m/s³

```
ThrottleCommand {
    target_throttle_pct:     Float32(0-100), // 目标油门开度（%），0=完全关闭
    target_accel_ms2:        Float32,        // 目标加速度（m/s²）
    max_longitudinal_jerk_ms3: Float32,      // 最大纵向冲击度（m/s³），默认5.0
    throttle_mode:           Enum(           // 油门模式
                                "CRUISE",        // 巡航（平顺加速）
                                "URGENT",        // 紧急加速
                                "CREEP"          // 蠕行（极低速）
                            ),
    timestamp:               Float64,
    sequence_num:            UInt32
}
```

**示例**：
```json
{
    "target_throttle_pct": 35.0,
    "target_accel_ms2": 1.5,
    "max_longitudinal_jerk_ms3": 3.0,
    "throttle_mode": "CRUISE",
    "timestamp": 1716123456.789,
    "sequence_num": 12345
}
```

### 3.3 制动控制指令

**控制频率**：200Hz（紧急制动）、100Hz（常规制动）
**安全边界**：紧急制动建立目标压力 ≤ 100ms

```
BrakeCommand {
    target_brake_pressure_mpa: Float32,      // 目标制动主缸压力（MPa）
    target_decel_ms2:         Float32,        // 目标减速度（m/s²）
    brake_mode:               Enum(           // 制动模式
                                "COMFORT",       // 舒适制动（日常缓刹，防点头）
                                "NORMAL",        // 常规制动
                                "EMERGENCY"      // 紧急制动（极速响应）
                            ),
    is_emergency:             Bool,           // 是否紧急制动
    max_pressure_build_time_ms: UInt16,      // 最大建压时间（ms），紧急模式≤100
    timestamp:                Float64,
    sequence_num:             UInt32
}
```

**示例**：
```json
{
    "target_brake_pressure_mpa": 4.5,
    "target_decel_ms2": 5.0,
    "brake_mode": "EMERGENCY",
    "is_emergency": true,
    "max_pressure_build_time_ms": 80,
    "timestamp": 1716123456.789,
    "sequence_num": 12345
}
```

### 3.4 灯光控制指令

**控制频率**：10Hz 或事件触发
**法规约束**：转向灯提前 ≥ 3秒开启

```
LightCommand {
    turn_signal:              Enum("OFF"|"LEFT"|"RIGHT"|"HAZARD"),
    headlight:                Enum("OFF"|"LOW"|"HIGH"|"AUTO"),
    brake_light_override:     Bool,           // 刹车灯强制开启（紧急制动高频闪烁）
    drl:                      Bool,           // 日间行车灯
    fog_light:                Bool,           // 雾灯
    interior_light:           Enum("OFF"|"DIM"|"NORMAL"),
    timestamp:                Float64,
    sequence_num:             UInt32
}
```

**示例**：
```json
{
    "turn_signal": "LEFT",
    "headlight": "AUTO",
    "brake_light_override": false,
    "drl": true,
    "fog_light": false,
    "interior_light": "DIM",
    "timestamp": 1716123456.789,
    "sequence_num": 12345
}
```

### 3.5 档位控制指令

**控制频率**：事件触发
**安全约束**：仅完全静止可切入P档

```
GearCommand {
    target_gear:              Enum("P"|"R"|"N"|"D"),
    require_full_stop:        Bool,           // 是否需要完全静止（P档时为True）
    current_speed_kmh:        Float32,        // 当前车速（用于校验）
    timestamp:                Float64,
    sequence_num:             UInt32
}
```

**示例**：
```json
{
    "target_gear": "P",
    "require_full_stop": true,
    "current_speed_kmh": 0.0,
    "timestamp": 1716123456.789,
    "sequence_num": 12345
}
```

### 3.6 雨刮与外设控制指令

**控制频率**：10Hz

```
WiperCommand {
    wiper_speed:              Enum("OFF"|"INTERMITTENT"|"LOW"|"HIGH"|"AUTO"),
    washer_fluid:             Bool,
    defroster:                Enum("OFF"|"FRONT"|"REAR"|"BOTH"),
    timestamp:                Float64,
    sequence_num:             UInt32
}
```

### 3.7 车身稳定控制指令

**控制频率**：200Hz

```
StabilityCommand {
    target_yaw_rate_deg_s:    Float32|Null,    // 目标横摆角速度（度/秒）
    max_lateral_accel_g:      Float32,         // 最大侧向加速度（g），默认0.85
    esc_mode:                 Enum("OFF"|"NORMAL"|"SPORT"|"OFFROAD"),
    suspension_mode:          Enum("COMFORT"|"NORMAL"|"SPORT"|"OFFROAD"),
    timestamp:                Float64,
    sequence_num:             UInt32
}
```


## 四、MCC 执行状态回传

### 4.1 通用执行状态

**控制频率**：100Hz
**方向**：MCC → ECC

```
MCC_Status_Report {
    // 实际执行值
    actual_speed_kmh:         Float32,
    actual_steering_deg:      Float32,
    actual_throttle_pct:      Float32,
    actual_brake_pressure_mpa: Float32,
    current_gear:             Enum("P"|"R"|"N"|"D"),
    // 偏差
    speed_deviation_kmh:      Float32,          // 实际车速-目标车速
    steering_deviation_deg:   Float32,          // 实际转角-目标转角
    lateral_offset_m:         Float32,          // 横向位置偏差
    // 运动状态
    longitudinal_jerk_ms3:    Float32,
    lateral_jerk_ms3:         Float32,
    yaw_rate_deg_s:           Float32,
    lateral_accel_g:          Float32,
    // 安全系统状态
    abs_active:               Bool,
    esc_active:               Bool,
    aeb_active:               Bool,
    tcs_active:               Bool,
    // 故障信息
    fault_codes:              List[String(16)]|Null,
    is_degraded:              Bool,
    degrade_level:            Enum("NONE"|"LEVEL_1"|"LEVEL_2"|"LEVEL_3"),
    // 能源状态
    soc_pct:                  Float32|Null,     // 电池SOC（电动车）
    fuel_level_pct:           Float32|Null,     // 燃油量（燃油车）
    remaining_range_km:       Float32,
    timestamp:                Float64,
    sequence_num:             UInt32
}
```

### 4.2 偏差告警阈值

| 指标 | 告警阈值 | 处理 |
|------|:---:|------|
| 速度偏差 | > 3km/h | 上报告警至 ECC-08 |
| 横向位置偏差 | > 0.3m | 触发修正指令 |
| 转角偏差 | > 5° | 上报告警，检查转向系统 |
| 制动压力偏差 | > 10% | 上报告警，检查制动系统 |


## 五、降级模式操控约束

| 降级等级 | 车速上限 | 加速度限制 | 变道 | 灯光 | 触发条件 |
|:---:|:---:|:---:|:---:|:---|------|
| **一级降级** | 限速-20% | 正常上限×0.8 | 须额外确认（TTC>5s） | 正常 | C_total < 0.7 |
| **二级降级** | ≤40km/h | 正常上限×0.5 | **禁止** | 开启双闪 | C_total < 0.4 |
| **三级降级** | 缓减速至0 | 仅制动 | **禁止** | 开启双闪 | C_total < 0.2 |


## 六、紧急熔断强制动作

| 熔断类型 | 目标减速度 | 灯光 | 转向 | 制动建压时间 |
|----------|:---:|------|------|:---:|
| **碰撞迫在眉睫** | ≥8m/s² | 刹车灯高频闪烁+双闪 | 保持当前车道 | ≤50ms |
| **系统故障** | 3-5m/s² | 双闪 | 缓靠右 | ≤100ms |
| **人工接管** | 0（保持） | 双闪 | 维持 | — |
| **失控保护** | ≥5m/s² | 双闪 | 最小风险路径 | ≤80ms |


## 七、工程量化约束参数

| 参数 | 数值 | 来源 |
|------|:---:|------|
| 方向盘最大转角速率 | 500°/s | 转向系统物理极限 |
| 最大纵向冲击度 | 5m/s³ | 舒适度基准 |
| 最大横向冲击度 | 3m/s³ | 舒适度基准 |
| 最大侧向加速度 | 0.85g | 乘用车侧翻临界 |
| 极限制动减速度 | 1.0g | 轮胎摩擦圆极限 |
| 紧急制动建压时间 | ≤100ms | 制动系统响应基准 |
| 碰撞迫在眉睫建压 | ≤50ms | 紧急安全基准 |
| 转向灯提前时间 | ≥3秒 | 道路交通安全法 |
| P档切入条件 | 车速=0 | 变速箱安全基准 |
| 非铺装路面加速度限制 | 铺装路面的60% | 稳定性基准 |


## 八、版本历史

| 版本 | 日期 | 变更内容 |
|:---:|------|------|
| V1.0 | 2026-05-19 | 初始版本，定义7种操控指令格式、执行回执、降级约束、紧急熔断、工程参数 |


## 九、开源协议

本架构（含理论、定义、规则、指令格式等全部内容）采用 **CC BY 4.0**（知识共享署名 4.0 国际许可证）进行全球开源授权。

- 任何个人、团队、企业均可自由使用、修改、扩展、集成及商业化落地
- 必须显著保留原作者署名：**文波福**
- 不得抹去、隐藏或弱化原作者署名
- 架构首创权永久归属原作者，不可剥夺、不可转移

完整的许可证文本见：https://creativecommons.org/licenses/by/4.0/legalcode


## 十、文档元信息

| 项 | 内容 |
|----|------|
| 文档名称 | EM-Core AD 小脑运动控制协议规范 |
| 文档版本 | V1.0 |
| 所属仓库 | EM-Core-AD-Spec |
| 配套仓库 | AD-mlnf-mem / AD-ecc-brain / AD-mcc-cerebellum |
| 原创提出者 | 文波福 |
| 定稿日期 | 2026-05-19 |
| 底层架构 | EM-Core 具身AGI总架构 + MLNF-Mem 多级嵌套漏斗记忆与经验中枢 |
| 开源协议 | CC BY 4.0 |
| 首发平台 | Gitee: expanding-research / GitHub: WenBofu-cy |


*本文档为 EM-Core AD 小脑运动控制协议规范 V1.0，是 ECC 大脑向 MCC 小脑下发操控指令的唯一标准化依据。MCC 模块代码骨架的所有输入输出格式均依据本文档定义。*