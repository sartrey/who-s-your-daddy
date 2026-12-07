---
title: 建立和检查项目自控层
version: 0.1.0
locked: [[7, 18]]
---

# 建立和检查项目自控层

任何希望长久迭代运行的项目，都需要建立自控层。

本文指导如何为指定项目建立 Agent 自控层，包括：项目目录、入口指引、必要规范、必要工具。

## 执行步骤

1. 检查项目仓库是否存在 `<root>/harness` 目录。
  1.1. 如果 `<root>/harness` 目录不存在，创建 `<root>/harness` 目录。
  1.2. 从 `<help>/template` 复制最少必要规范文件到 `<root>/harness` 目录，包括：`spec-docs.md` 和 `spec-todo.md`。
  1.3. 检查 `<root>/.gitignore` 是否存在会忽略 `harness` 目录和这些文件的规则。
    1.3.1. 如果存在，移除对应的忽略规则，确保 `<root>/harness` 目录可提交。
2. 检查项目仓库是否有 Agent 入口指引。
  2.1. 检查 `<root>/AGENTS.md` 是否存在。
  2.2. 如果 `<root>/AGENTS.md` 不存在，使用 `<help>/template/AGENTS.md` 作为模板创建文件。否则前往步骤 2.3 。
    2.2.1. 指引用户提供简要的项目说明。
    2.2.2. 为用户提供来自 `<help>/catalog.json` 提供的模板选项，根据选项整合需要的文件到 AGENTS.md 的对应栏目。
  2.3. 如果 `<root>/AGENTS.md` 存在，为用户检查关键要素完备性。
    2.3.1. 模板 `<help>/template/AGENTS.md` 的关键要素都有检查是否已在 `<root>/AGENTS.md` 存在。
    2.3.2. 类似 2.2 步骤的子步骤提供交互式引导用户选择补充或跳过。
  2.4. 清理 `<root>/AGENTS.md` 因为模板引入的注释。
3. 检查项目仓库是否有待办台账。
  3.1. 检查 `<root>/todo-*.md` 是否存在。
  3.2. 如果 `<root>/todo-*.md` 不存在，根据 `<root>/spec-todo.md` 创建 `<root>/todo-list.md`。
