# AGENTS.md

## 项目简述

这个项目的目标是提供一系列工作方法和原则，指导 AI Agent 更擅长与人类自然友好地协作。
仓库托管一组分类的指引文档和附加协议，通过带版本 tag 的 GitHub 链接分发给最终用户。
内容来自日常与 AI Agent 磨合的总结，以及业界实践者公开分享的技巧。

## 制品约束

只提供可公开查阅的文档。刻意不提供 Skill、Plugin 等平台分发形式，不依赖任何运行时，不污染工程环境和个人配置。
协议 CC BY 4.0。
版本号唯一记录在 `package.json`。发布只需要提交合并到主干并添加 Git 标签 `publish/<version>`。
仅 `contents/**/*` 是可安全分发的，不要在面向用户的文档中引用分发范围以外的仓库文档路径。

## 工作方法

- **问题收集**：任何来源反馈的 AI Agent 行为问题可记入到 `harness/slop-list.md`。
- **分类解决**：关于反馈的 AI 问题先分类内容归属文档，推荐解决方案，人工选择修订后更新文档，必要时可新增文档。
- **验证测试**：文档完成后反馈给人类在实际工程验证。暂不支持统计学评测。

## 工作原则

- **显式优先**：显式用工程文档（或代码）可见的配置替代不可见的约定。
- **最小变更**：所有设计或实现的变更应最少文档、最少代码、最直接表达。遇到情况细分优先考虑合并删除，而不是分支扩展。
- **精致写作**：遵循 `harness/` 手册；编写文档时对照 `harness/spec-docs.md` 的约束。

## 特别原则

AGENTS.md 锁定自身。Agent 不得主动修改本文件，用户明确发起修改并校验过内容 diff 后才可执行。

## 目录结构

```
who-s-your-daddy/
├── AGENTS.md             # Agent 引导权威入口
├── CLAUDE.md             # 指向 AGENTS.md
├── README.md             # 中文 README
├── README.en.md          # 英文 README
├── package.json          # 版本号唯一记录
├── LICENSE               # CC BY 4.0
├── contents/
│   ├── index.md          # 唯一分发入口，登记能力文档
│   ├── catalog.json      # 模板清单：AGENTS.md 模板分包选项
│   ├── workflow/         # 能力文档与设计依据
│   │   └── …             # 能力文档，登记见 index.md
│   └── template/         # 模板目录：常见工作流程的协议
├── legacies/             # 已归档能力文档，不参与分发
├── harness/              # 仓库自控层：本仓 Agent 遵循的手册与模板
│   ├── todo-list.md      # 任务台账，按工作组分节
│   ├── spec-todo.md      # 待办台账的维护规则
│   ├── spec-docs.md      # 文档写作与审阅规范
│   ├── slop-list.md      # 日常记录 AI 问题的清单
│   └── todo-idea.md      # 待考察的社区提示词实践
└── scripts/              # 仓库自用 Node 脚本预留
```