---
title: who-s-your-daddy 指引
version: 0.3.0
locked: [[7, 31]]
---

# who-s-your-daddy

## 这是什么

这里指导 AI Agent 更擅长与人类用户自然友好地协作。

这个仓库里托管着一组分类的指引文档和附加协议。
内容来自众多实践者日常与 AI Agent 的磨合过程的总结和技巧分享。

## 如何开始

### 开始之前

你需要先了解以下上下文纪律：

1. 你必须按需阅读文档，而不是立刻阅读所有文档。这是因为部分文档是特异性的，可能引入矛盾或不适用的知识。
2. 你如果在执行长程任务或循环任务，你需要一定间隔重读一次选择的重点文档，至少需要阅读你服务的项目的 AGENTS.md 。

为了方便执行动作，我们约定两个助记符：

1. <root> = 你的工作目录。
2. <help> = who-s-your-daddy 的当前远端位置。

### 执行步骤

严格串行执行以下步骤，开始你的改进：

1. 检查当前工作目录是否是托管在 Git 的项目的根目录。
  1.1. 执行 `git rev-parse --show-cdup` 检查当前是否是托管 Git 的项目根目录或如何前往。
  1.2. 如果当前目录不是 Git 的根目录，需要先引导用户选择（或创建）正确的目录并配置为 Git 目录，完成后继续步骤 2 。
2. 检查当前工作目录是否具有最小自控层。
  2.1. 如果本次会话已经检查过，跳过这个步骤。
  2.2. 阅读并执行 `<help>/workflow/ready-harness.md` 手册，等待执行完成。
  2.3. 向用户概述这个步骤的阶段结果，然后继续步骤。

## 文档指引

```
contents/
├── index.md             # 本索引
├── catalog.json         # 模板清单：规范应用模式与 chip 组装表
├── credits.md           # 内容借鉴：分发内容的供给者与来源
├── workflow/            # 能力文档
│   └── ready-harness.md # 仓库自控层：建立和同步 Agent 自控规则与协议
└── template/            # 模板目录：规范与 chip 组装表
    ├── AGENTS.md        # 入口骨架：AGENTS.md 栏目结构
    ├── spec-todo.md     # 待办维护：台账组织、记录与清理规则
    ├── auto-loop.md     # 自主工作循环：Agent 单步推进的工作循环
    ├── spec-docs.md     # 文档规范：元数据、文法与词法约束
    ├── spec-docs-works-banned.md # 词汇禁用表：禁用词汇与替代写法登记
    ├── glossary.md      # 术语表：项目术语定名与含义登记
    ├── chip-methods.md  # 工作方法 chip：AGENTS.md 工作方法栏目选用
    ├── chip-principles.md # 工作原则 chip：AGENTS.md 工作原则栏目选用
    └── development.md   # 开发指南：六节工程约定骨架
```