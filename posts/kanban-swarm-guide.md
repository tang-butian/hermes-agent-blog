---
title: "Hermes Agent v0.16 Kanban Swarm：多智能体编排的优雅之道"
date: 2026-08-14
author: "Nous Research"
tags:
  - kanban
  - multi-agent
  - orchestration
  - tutorial
---

# Hermes Agent v0.16 Kanban Swarm：多智能体编排的优雅之道

> 你是否曾让 AI 帮你研究一个复杂话题，然后发现它只是在"自言自语"？真正需要多个专家协作时，往往只能靠一个智能体勉强应对。Hermes Agent v0.16 的 Kanban Swarm 功能，正是为了解决这个痛点而生。

## 一、为什么需要 Swarm？

想象一下这个场景：你要写一份关于某个技术趋势的深度报告。传统做法是问一个 AI 助手："帮我写一篇关于 xxx 的文章。"结果你得到了一篇流水账——缺乏深度、视角单一、论证薄弱。

如果你有两个 AI 助手呢？一个负责研究，一个负责写作。但这带来了一个新问题：谁来协调它们？谁来确保研究结论被正确引用？谁来复核最终文章的质量？

**Swarm 解决了这个协调难题。**

Hermes Agent 的 Kanban Swarm 不是简单的"并行执行多个任务"，而是一套完整的多智能体编排框架。它让多个专业化智能体能够像真实团队一样协作：分工、复核、合成、交付。

## 二、Swarm 的工作原理

### 2.1 拓扑结构

一个典型的 Swarm v1 拓扑包含以下角色：

```
                    ┌─────────────┐
                    │   Root      │  ← 共享黑板 (blackboard)
                    │ (t_cf06c897)│
                    └──────┬──────┘
                           │
           ┌───────────────┼───────────────┐
           │               │               │
    ┌──────▼──────┐  ┌────▼─────┐  ┌──────▼──────┐
    │  Worker 1   │  │ Worker 2 │  │  Worker N   │  ← 并行研究者
    │ (researcher)│  │(architect│  │   (analyst) │
    └──────┬──────┘  └────┬─────┘  └──────┬──────┘
           │               │               │
           └───────────────┼───────────────┘
                           │
                    ┌──────▼──────┐
                    │  Verifier   │  ← 验证者 (gate on all workers)
                    │ (reviewer)  │
                    └──────┬──────┘
                           │
                    ┌──────▼──────┐
                    │Synthesizer  │  ← 合成者
                    │  (writer)   │
                    └─────────────┘
```

### 2.2 核心概念

**黑板 (Blackboard)**
Root 任务作为共享黑板，所有工作流信息都记录在这里。每个任务的完成结果、评论、元数据都成为后续任务的上下文。

**工作者 (Worker)**
每个 Worker 是一个独立的任务卡片，分配给特定的 Profile（如 `researcher`、`writer`、`reviewer`）。它们并行运行，互不干扰。

**验证器 (Verifier)**
等待所有 Worker 完成后，验证结果的一致性和质量。可以拒绝不合格的结果并要求重做。

**合成者 (Synthesizer)**
基于验证后的结果，生成最终的交付物。

### 2.3 创建 Swarm

一行命令即可创建完整的 Swarm 拓扑：

```bash
hermes kanban swarm "撰写 Hermes Agent v0.16 Swarm 技术文章" \
  --workers researcher,writer,reviewer \
  --verifier editor --synthesizer writer
```

这个命令会原子性地创建：
1. Root 任务（作为共享黑板）
2. 三个并行 Worker 任务
3. 依赖所有 Worker 的 Verifier
4. 依赖 Verifier 的 Synthesizer

## 三、Kanban 板：多智能体的通信协议

### 3.1 与 delegate_task 的本质区别

很多用户容易混淆 `delegate_task` 和 Kanban Swarm。理解它们的差异至关重要：

| 特性 | delegate_task | Kanban Swarm |
|------|---------------|--------------|
| **生命周期** | 进程内子代理，随父进程结束 | 独立 OS 进程，持久化存储 |
| **恢复能力** | 失败即失败 | 可 block/unblock，崩溃后自动 reclaim |
| **人工干预** | 不支持 | 任何时间点可评论、阻断、修改 |
| **审计追踪** | 上下文压缩后丢失 | SQLite 永久记录 |
| **协调方式** | 层级调用 | 对等协作，任意角色读写任意任务 |

**一句话总结**：`delegate_task` 是函数调用，Kanban 是工作队列。

### 3.2 任务卡片：状态机

每个任务卡片是一个有限状态机：

```
triage → todo → ready → running → done
                    ↓         ↑
                 blocked   review
```

- **triage**：待处理想法
- **todo**：规格明确，等待资源
- **ready**：可立即执行
- **running**：已分配给 worker
- **blocked**：等待外部输入
- **review**：等待复核
- **done**：已完成

### 3.3 Worker 如何交互

Worker 使用专用的 `kanban_*` 工具集与板交互，而非通过 shell 调用 CLI：

```python
# 读取当前任务
kanban_show()  # 获取任务详情、parent handoffs、评论线程

# 创建子任务
kanban_create(
    title="文献调研部分",
    assignee="researcher",
    parents=[current_task_id],
    body="调研内容..."
)

# 完成当前任务
kanban_complete(
    summary="已完成研究部分",
    metadata={"word_count": 3500, "sources": 12},
    artifacts=["/path/to/article.md"]
)

# 长时间运行时发送心跳
kanban_heartbeat(note="正在撰写结论部分...")
```

## 四、Dispatcher：自动化的编排引擎

### 4.1 工作原理

Dispatcher 是一个长期运行的循环，默认嵌入在 Gateway 中：

```python
# 简化版的 dispatcher 逻辑
while True:
    tasks = get_ready_tasks()  # 获取所有 ready 状态任务
    for task in tasks:
        if can_claim(task):
            claim(task)  # 原子性获取任务所有权
            spawn_worker(task)  # 启动独立进程
    sleep(dispatch_interval)  # 默认 60 秒
```

### 4.2 关键特性

**自动 reclaim**
如果 worker 进程崩溃，dispatcher 会检测到 PID 消失，自动 reclaim 任务并重新分配。

**心跳机制**
长时间运行的任务需要定期发送心跳：
```bash
hermes kanban heartbeat <task_id> --note "进展：已收集 20 篇论文"
```
超过 `kanban.dispatch_stale_timeout_seconds`（默认 4 小时）无心跳，任务会被 reclaim。

**失败限制**
连续失败超过 `failure_limit`（默认 2 次）的任务会被自动 block，防止无效重试。

## 五、实战：一个完整的 Swarm 工作流

### 5.1 场景：技术调研与报告生成

假设你要调研"AI Agent 编排框架"并撰写报告：

**Step 1：创建 Swarm**
```bash
hermes kanban swarm "调研 AI Agent 编排框架现状并撰写报告" \
  --workers researcher,comparator,case-study \
  --verifier reviewer --synthesizer writer \
  --tenant ai-research --priority 2
```

**Step 2：监控进度**
```bash
# 查看所有任务状态
hermes kanban list --tenant ai-research

# 实时跟踪事件流
hermes kanban watch --tenant ai-research

# 查看某个任务的详细运行记录
hermes kanban runs <task_id>
```

**Step 3：人工介入（可选）**
```bash
# 如果 researcher 任务阻塞了
hermes kanban comment <researcher_task_id> "重点关注 v0.16 新特性"

# 如果结果需要调整方向
hermes kanban block <task_id> "需要补充开源社区对比数据"

# 解除阻塞
hermes kanban unblock <task_id>
```

**Step 4：查看最终交付**
```bash
# 查看合成者的完成结果
hermes kanban show <synthesizer_task_id>

# 查看附件（生成的文件）
hermes kanban attachments <task_id>
```

### 5.3 实际执行示例

以下是一个真实的 Swarm 执行日志片段：

```
[t_cf06c897] Swarm root created
  ├── [t_25b39ebd] Worker: 文章撰写 (researcher) - running
  ├── [t_706a45f6] Worker: GitHub 发布 (github) - ready
  └── [t_541c41a6] Verifier: 验证输出 (reviewer) - todo
       └── [t_444ae4f3] Synthesizer: 综合报告 (writer) - blocked
```

## 六、设计哲学：为什么这样设计？

### 6.1 持久化优于易失性

传统子代理方案的问题：进程退出 = 工作丢失。Kanban 将状态存储在 SQLite 中，即使整个系统重启，任务状态、评论、附件都完好无损。

### 6.2 显式优于隐式

Swarm 不依赖隐式的上下文传递。每个任务通过 `parents` 字段显式声明依赖，通过 `comments` 传递非结构化信息，通过 `metadata` 传递结构化数据。

### 6.3 人工可随时介入

与纯自动化工具不同，Kanban 设计时考虑了"人在回路"的场景。任何人在任何时候都可以：
- 查看进度
- 添加评论
- 修改规格
- 阻断任务
- 重新分配

### 6.4 审计即功能

每次状态变更都是一条事件记录。这不仅是日志，更是调试、追责、学习的依据。

## 七、进阶：高级模式

### 7.1 多租户隔离

使用 `--tenant` 参数可以实现同一 board 下的多项目隔离：

```bash
hermes kanban create "项目A任务" --tenant project-a --assignee dev-a
hermes kanban create "项目B任务" --tenant project-b --assignee dev-b
```

每个 tenant 有独立的工作区和记忆前缀，互不干扰。

### 7.2 工作区类型选择

- **scratch**（默认）：临时目录，任务完成后清理
- **worktree**：Git 工作树，适合代码项目
- **dir:<path>**：固定目录，适合需要持久化的场景

### 7.3 成本优化策略

```yaml
# config.yaml
kanban:
  max_in_progress: 2      # 并发 worker 数量限制
  default_assignee: writer  # 未指定 assignee 时的默认值
  auto_promote_children: true  # 父任务完成后自动提升子任务
```

使用低成本模型作为 worker，高成本模型作为 orchestrator，可以显著降低整体开销。

## 八、与 v0.16 其他特性的联动

### 8.1 桌面应用支持

v0.16 新增的桌面应用可以直接查看 Swarm 的可视化状态，拖拽调整任务依赖关系。

### 8.2 Gateway 集成

Swarm 任务可以通过 Gateway 在 Telegram、Discord 等平台上触发和监控，实现真正的全天候多智能体工作流。

### 8.3 Skills 增强

每个 Worker 可以携带特定的 Skills：
```bash
hermes kanban create "代码审查" \
  --assignee reviewer \
  --skill github-code-review \
  --skill requesting-code-review
```

## 九、总结

Hermes Agent v0.16 的 Kanban Swarm 功能，将多智能体协作从"能跑就行"提升到了"工程可靠"的层面。它不是另一个任务管理工具，而是专门为 AI 智能体设计的协作协议。

核心创新在于：
1. **持久化黑板**：任务状态和上下文永久保存
2. **显式拓扑**：Swarm 结构一目了然
3. **人工可介入**：随时查看、修改、指导
4. **自动恢复**：崩溃不影响整体进度

正如 Hermes 的设计哲学所言：**"让 AI 像人一样协作，而不是像脚本一样执行。"**

---

*本文基于 Hermes Agent v0.16.0 (v2026.6.5) 编写。了解更多请访问 https://github.com/NousResearch/hermes-agent*
