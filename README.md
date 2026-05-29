# EM-Core AD 总规范仓库

**EM-Core 自动驾驶认知系统 · 总架构规范与跨系统接口标准**

> 版本：V1.0
> 原创提出者：文波福
> 开源协议：CC BY 4.0（知识共享署名 4.0 国际许可证）
> 所属体系：EM-Core 具身AGI总架构
> 同源适配：与 EM-Core-HR 人形机器人认知系统底层逻辑同源，仅做行车场景专项适配


## 一、仓库定位

本仓库为 EM-Core 通用智能系统在 **自动驾驶领域** 的总架构规范仓库，承载整体架构设计文档、跨系统接口标准、数据流规范及世界模型认知底座。

EM-Core-AD 体系由四个独立仓库组成，采用“认知大脑-记忆中枢-运动小脑”三位一体架构，严格模拟人类驾驶员的认知分工：**常识与经验沉淀于记忆，实时推理在认知大脑，物理执行由运动小脑完成**。三层解耦，通过标准化总线通信，实现高可靠、可成长、安全可控的自动驾驶原生智能。


## 二、四仓库架构全景

```
EM-Core-AD-Spec（总规范仓库）
│
├── AD-ecc-brain（认知大脑 · 47模块）
│   ├── ECC-01~12 十二维度认知模块
│   ├── 决策输出 + 车辆状态管理 + 系统运维
│   └── 乡村道路/场景分类/路权调度/感知/安全等专项
│
├── AD-mlnf-mem（记忆中枢 · 51模块）
│   ├── 漏斗一：驾驶员画像漏斗（10模块）
│   ├── 漏斗二：自动驾驶自成长漏斗（30模块）
│   ├── 漏斗外挂扩展区（4模块）
│   └── 存储与系统运维（4模块）
│
├── AD-mcc-cerebellum（运动小脑 · 38模块）
│   ├── 顶层总控中枢（3模块）
│   ├── 转向/动力/制动控制集群（14模块）
│   ├── 车身姿态稳定（4模块）
│   ├── 灯光/档位/驻车（6模块）
│   ├── 硬件异常应急防护（4模块）
│   ├── 多车型自适应适配（4模块）
│   └── 执行反馈与日志（3模块）
│
└── docs/（架构规范文档）
    ├── EM-Core-Arch-Spec-V1.0.md
    ├── cerebellum-control-protocol.md
    ├── system-data-flow.md
    ├── unified-interface-spec.md
    └── world-model/
        └── em-core-ad-world-model-v1.0.md
```


## 三、各仓库索引

| 仓库 | 定位 | 模块数 | 关键文件 |
|------|------|:---:|------|
| [**AD-ecc-brain**](https://gitee.com/expanding-research/ad-ecc-brain) | 认知大脑，全局感知、导航规划、意图预判、能源管理、安全降级、终局返航 | 47 | `spec/ad-ecc-01~47.md` / `src/ad-ecc-01~47.py` / `bus.py` / `main.py` |
| [**AD-mlnf-mem**](https://gitee.com/expanding-research/ad-mlnf-mem) | 双漏斗记忆中枢，驾驶员画像+自动驾驶自成长经验 | 51 | `spec/ad-01~51.md` / `src/ad-01~51.py` / `bus.py` / `main.py` |
| [**AD-mcc-cerebellum**](https://gitee.com/expanding-research/ad-mcc-cerebellum) | 运动小脑，方向盘/油门/制动/灯光/档位毫秒级物理执行 | 38 | `spec/ad-mcc-01~38.md` / `src/ad-mcc-01~38.py` / `bus.py` / `main.py` |
| **本仓库** | 总架构规范、跨系统接口标准、世界模型认知底座 | — | `docs/` 目录下各规范文档 |


## 四、与 EM-Core-HR（人形机器人）的同源对照

EM-Core-AD 与 EM-Core-HR 共享相同的底层理论根基，两者在核心架构上保持“思想同源、逻辑同源、架构同源”，仅针对不同物理载体与任务场景完成差异化适配。

| 设计维度 | EM-Core-HR（人形机器人） | EM-Core-AD（自动驾驶） |
|----------|--------------------------|--------------------------|
| **认知大脑** | 12模块 × 112子单元，复杂人机交互 | 12模块 × 47子单元，聚焦行车决策 |
| **记忆中枢** | 单漏斗，个体经验与人格沉淀 | **双漏斗物理隔离**（漏斗一懂人、漏斗二练己） |
| **运动小脑** | 54模块，全身肢体协同与生命质感 | 38模块，横纵向解耦的车辆控制 |
| **核心创新** | 宏观自收敛、经验驱动人格涌现 | 人机数据隔离、三道安全仲裁、终局自动返航 |
| **安全底线** | 三大安全公理 + ECC-05最高否决权 | 固定知识底座优先 + ECC-05最高否决权 + 三级降级 |
| **轻量化** | 终身记忆 1–10GB | 终身记忆总量 ≤ 500MB |

**关键异构适配**：
- HR 的“生命质感运动控制” → AD 的“平顺防点头制动、生物惯性模拟”
- HR 的“社会心智交互” → AD 的“道路参与者情绪意图感知接口”
- HR 的“12号资源调度” → AD 的“五层障碍物清障分级求助 + V2X 协同通信”


## 五、跨系统通信协议

三大中枢通过两条标准化总线进行解耦通信：

| 总线 | 通信双方 | 承载内容 |
|------|----------|----------|
| **MemoryBus** | ECC ↔ MLNF-Mem | 经验查询请求/回执、场景模板、用户偏好、安全规则 |
| **CerebellumBus** | ECC ↔ MCC | 标准化行驶意图指令、执行状态反馈、偏差告警、模式切换 |

所有跨系统消息通过 ECC-12 资源全域调度模块作为唯一对外网关统一中转，禁止模块间直连。


## 六、完整模块清单

| 中枢 | 仓库 | 模块数 |
|------|------|:---:|
| 认知大脑 | AD-ecc-brain | 47 |
| 记忆中枢 | AD-mlnf-mem | 51 |
| 运动小脑 | AD-mcc-cerebellum | 38 |
| **合计** | | **136** |

各仓库详细模块列表见对应 `spec/README.md` 或 `module_registry.py`。


## 七、快速导航

| 想了解什么？ | 从哪里开始？ |
|-------------|-------------|
| 整体架构设计 | [EM-Core-Arch-Spec-V1.0.md](docs/EM-Core-Arch-Spec-V1.0.md) |
| 认知大脑如何决策？ | [AD-ecc-brain/spec/README.md](https://gitee.com/expanding-research/ad-ecc-brain/blob/master/spec/README.md) |
| 双漏斗记忆系统如何运作？ | [AD-mlnf-mem/spec/README.md](https://gitee.com/expanding-research/ad-mlnf-mem/blob/master/spec/README.md) |
| 运动小脑如何执行操控？ | [AD-mcc-cerebellum/spec/README.md](https://gitee.com/expanding-research/ad-mcc-cerebellum/blob/master/spec/README.md) |
| ECC与MCC的接口标准？ | [unified-interface-spec.md](docs/unified-interface-spec.md) |
| 系统数据流如何流转？ | [system-data-flow.md](docs/system-data-flow.md) |
| 运动小脑控制协议？ | [cerebellum-control-protocol.md](docs/cerebellum-control-protocol.md) |
| 自动驾驶类脑世界模型？ | [em-core-ad-world-model-v1.0.md](docs/world-model/em-core-ad-world-model-v1.0.md) |


## 八、版本声明

| 项 | 内容 |
|----|------|
| 版本号 | V1.0 |
| 阶段定位 | 四仓库模块划分、接口规格、代码实现标准化定稿 |
| 配套仓库 | AD-mlnf-mem（51模块）/ AD-ecc-brain（47模块）/ AD-mcc-cerebellum（38模块） |


## 九、开源协议

本仓库及所有配套仓库内容均采用 **CC BY 4.0**（知识共享署名 4.0 国际许可证）进行全球开源授权。

- 任何个人、团队、企业均可自由使用、修改、扩展及商业化落地
- 必须显著保留原作者署名：**文波福**
- 不得抹去、隐藏或弱化原作者署名
- 架构首创权永久归属原作者，不可剥夺、不可转移


## 十、联系方式

- **原创提出者**：文波福
- **邮箱**：710705008@qq.com
- **首发平台**：知乎、CSDN、稀土掘金、GitHub
- **Gitee 组织**：拓研（expanding-research）


*本文档为 EM-Core AD 总规范仓库 V1.0 正式定稿，统领自动驾驶认知系统四个仓库的完整体系。*