# Multi-Agent Orchestrator

**用自然语言描述问题，AI 自动调度多个专家帮你写代码。**

Claude Code / Cursor / Codex 三大平台全支持。

**[下载最新版 v1.0.0](https://github.com/Kaysen1233456/multi-agent-orchestrator/releases/download/v1.0.0/multi-agent-orchestrator-v1.0.0.zip)**

---

## 30 秒上手

**Claude Code 用户：**
```bash
/plugin install github:Kaysen1233456/multi-agent-orchestrator
```
然后直接说人话："模型训练效果不好" → 系统自动分析、设计、实现、验证。

**Cursor 用户：**
```bash
# 在你的项目目录执行
curl -o .cursorrules https://raw.githubusercontent.com/Kaysen1233456/multi-agent-orchestrator/main/rules/cursor/.cursorrules
```
重启 Cursor，直接对话即可。

**Codex 用户：**
```bash
# 在你的项目目录执行
curl -o codex.md https://raw.githubusercontent.com/Kaysen1233456/multi-agent-orchestrator/main/rules/codex/codex.md
```

---

## 它能做什么？

你只需要说人话，系统自动帮你拆解任务、调度专家、执行代码、汇报结果。

**举个例子：**

```
你说："模型训练效果不好"

系统自动执行：
  1. 日志专家 → 分析训练日志，发现 loss 在 step 2000 后开始震荡
  2. 评估专家 → 对比各 checkpoint，发现 checkpoint-1500 最好
  3. 代码专家 → 检查学习率设置，发现 lr=1e-4 太大
  4. 架构专家 → 设计修复方案：降低学习率 + 加 warmup
  ↓
  汇报给你："建议将 lr 从 1e-4 降到 6e-6，加 500 步 warmup"
  ↓
  你确认后：
  5. 编写专家 → 修改训练脚本
  6. 审查专家 → 检查代码有没有问题
  7. 评估专家 → 跑评估验证效果
```

**你不需要知道系统里有几个专家、谁负责什么。直接说问题就行。**

---

## 专家团队

| 专家 | 做什么 | 什么时候用 |
|------|--------|-----------|
| **编排器** | 分析问题，调度其他专家 | 默认入口，所有复杂任务都从它开始 |
| **代码探索** | 读代码、追踪调用链、理解数据流 | "这段代码怎么工作的？" |
| **架构设计** | 提出方案、评估权衡、搭建框架 | "怎么做这个功能？" |
| **代码编写** | 写代码、修 bug、重构 | "帮我实现这个" / "这个 bug 修一下" |
| **代码审查** | 检查代码质量、找问题 | "看看我改的代码有没有问题" |
| **评估运行** | 跑评估、对比结果、推荐最佳 checkpoint | "哪个 checkpoint 最好？" |
| **日志分析** | 读训练日志、检测异常、报告进度 | "训练到哪了？" / "loss 怎么样？" |

**模型配置：** 深度推理任务用最强模型，轻量任务用快速模型，平衡效果和成本。

| 任务类型 | Claude Code | Codex (OpenAI) | Cursor |
|----------|-------------|----------------|--------|
| 深度推理（编排/探索/架构/编写） | Opus | o3-pro | claude-opus-4-7 |
| 中等任务（评估运行） | Sonnet | o3 | claude-sonnet-4-6 |
| 轻量任务（审查/日志分析） | Haiku | o4-mini | claude-haiku-4-5 |

---

## 使用方式

### Claude Code（自动模式）

安装后直接用自然语言描述问题，编排器自动调度：

```
"模型训练效果不好，帮我分析原因"
"我想加一个新的损失函数，帮我设计和实现"
"帮我看看哪个 checkpoint 最好"
"这段代码有 bug，帮我修一下"
"审查一下我刚改的代码"
```

### Cursor / Codex（手动切换模式）

Cursor 和 Codex 没有子代理系统，需要手动切换专家模式。

打开配置文件（`.cursorrules` 或 `codex.md`），修改第一行：

```
ACTIVE_MODE: orchestrator    ← 改这里切换模式
```

可选模式：

| 模式 | 适合场景 |
|------|---------|
| `orchestrator` | 复杂问题，需要多个专家协作（默认） |
| `code-explorer` | 想理解代码怎么工作 |
| `code-architect` | 想设计方案、做技术选型 |
| `code-writer` | 想写代码、修 bug、重构 |
| `code-reviewer` | 想审查代码质量 |
| `eval-runner` | 想跑评估、对比结果 |
| `log-analyzer` | 想看训练日志、检查进度 |

---

## 工作流程图

```
你说："模型训练效果不好"
         ↓
    ┌─ 编排器分析问题类型 ─┐
    ↓                      ↓
  调查阶段（并行）         其他问题类型...
  ├─ 日志专家：分析日志
  ├─ 评估专家：对比 checkpoint
  └─ 代码专家：理解代码
         ↓
    分析阶段
    └─ 架构专家：设计方案
         ↓
    汇报给你 → 你确认方案
         ↓
    实现阶段
    ├─ 编写专家：实现代码
    └─ 审查专家：检查质量
         ↓
    验证阶段
    ├─ 评估专家：验证效果
    └─ 日志专家：监控状态
```

---

## 问题类型速查

你说的话 → 系统自动识别 → 调度对应专家

| 你说 | 问题类型 | 系统调度 |
|------|---------|---------|
| 效果不好 / loss高 / 过拟合 / 准确率低 | 训练问题 | 日志 + 评估 + 代码 → 架构 → 编写 → 审查 |
| 有bug / 报错 / 崩溃 / 异常 | 代码问题 | 代码 + 日志 → 架构 → 编写 → 审查 |
| 加功能 / 实现 / 新特性 | 功能开发 | 代码 → 架构 → 编写 → 审查 |
| 跑评估 / 看结果 / 对比 checkpoint | 评估分析 | 评估专家 |
| 训练状态 / 进度 / ETA | 状态查询 | 日志专家 |
| 审查代码 / 检查质量 | 代码审查 | 审查专家 |
| 设计方案 / 架构 / 怎么实现 | 架构设计 | 代码 → 架构 |

---

## 设计理念

本项目集成 [Superpowers](https://github.com/obra/superpowers) 方法论：

| 阶段 | 原则 | 做法 |
|------|------|------|
| 调查 | 不猜测 | 先读代码和日志，找到真正的原因 |
| 分析 | 多方案对比 | 提出 2-3 个方案，评估优劣，推荐最佳 |
| 设计 | 先计划再动手 | 写出具体步骤，精确到文件和代码位置 |
| 实现 | 测试驱动 | 先写测试，再写代码，确保正确 |
| 验证 | 用证据说话 | 跑测试看结果，不说"应该没问题" |

---

## 文件结构

```
multi-agent-orchestrator/
│
├── agents/                       ← Claude Code 专家定义
│   ├── code-explorer.md            代码探索
│   ├── code-architect.md           架构设计
│   ├── code-writer.md              代码编写
│   ├── code-reviewer.md            代码审查
│   ├── eval-runner.md              评估运行
│   └── log-analyzer.md             日志分析
│
├── commands/
│   └── orchestrator.md           ← Claude Code 编排器
│
├── rules/
│   ├── cursor/.cursorrules       ← Cursor 配置文件
│   └── codex/codex.md            ← Codex 配置文件
│
├── .claude-plugin/plugin.json    ← Claude Code 插件清单
└── README.md
```

---

## 常见问题

**Q: 我需要用哪个专家？**
A: 不需要知道。直接描述问题，编排器自动帮你选。

**Q: Cursor 和 Codex 为什么不能自动调度？**
A: 它们没有子代理系统。需要手动改 `ACTIVE_MODE` 来切换专家模式。

**Q: 可以自定义专家行为吗？**
A: 可以。编辑 `agents/` 下的 markdown 文件即可修改专家的指令和行为。

**Q: 支持中文吗？**
A: 支持。所有专家都支持中文对话。

---

## License

MIT
