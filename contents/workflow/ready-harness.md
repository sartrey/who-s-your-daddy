---
title: 建立和同步项目自控层
version: 0.2.0
locked: [[7, 17]]
---

# 建立和同步项目自控层

任何希望长久迭代运行的项目，都需要建立自控层。

本文指导如何为指定项目建立和同步 Agent 自控层，包括：项目目录、入口指引、必要规范、必要工具。

## 执行步骤

1. 检查 `<root>/harness/who-s-your-daddy.md` 记录的应用版本。
  1.1. 记录版本与 `<help>/index.md` 的 version 一致时，向用户概述自控层已就绪，结束执行。
  1.2. 没有记录或版本落后时，继续后续步骤。
2. 检查项目仓库的 `<root>/harness` 目录与规范文件，补齐缺失部分。
  2.1. 如果 `<root>/harness` 目录不存在，创建目录。
  2.2. 按 `<help>/catalog.json` 的规范清单检查文件。缺失的文件从 `<help>/template` 复制。canonical 模式文件的上游 locked 文段以上游为准还原，未锁定内容保留；adaptive 模式文件复制后由用户维护。
  2.3. 检查 `<root>/.gitignore` 是否存在会忽略 `harness` 目录和这些文件的规则。
    2.3.1. 如果存在，移除对应的忽略规则，确保 `<root>/harness` 目录可提交。
3. 检查项目仓库是否有 Agent 入口指引。
  3.1. 检查 `<root>/AGENTS.md` 是否存在。
  3.2. 如果 `<root>/AGENTS.md` 不存在，使用 `<help>/template/AGENTS.md` 作为模板创建文件。
    3.2.1. 指引用户提供简要的项目说明。
    3.2.2. 引导用户从 `<help>/catalog.json` 的 chips 清单选择工作方法表与工作原则表，按套组应用或按条组装，原文整合到 AGENTS.md 的对应栏目。
  3.3. 如果 `<root>/AGENTS.md` 存在，对照 `<help>/template/AGENTS.md` 检查关键要素。全部完备则通过；缺失要素按 3.2 的方式引导用户补充或跳过。
  3.4. 清理 `<root>/AGENTS.md` 因为模板引入的注释。
4. 检查项目仓库是否有待办台账。
  4.1. 检查 `<root>/harness/todo-*.md` 或 `<root>/todo-*.md` 是否存在。
  4.2. 如果都不存在，根据 `<root>/harness/spec-todo.md` 创建 `<root>/harness/todo-list.md`。
5. 引导用户建立术语表。
  5.1. 检查 `<root>/harness/glossary.md` 的术语登记表。为空时引导用户登记首批核心术语，可跳过。
6. 记录应用版本。
  6.1. 创建或更新 `<root>/harness/who-s-your-daddy.md`，记录来源仓库地址、协议 CC BY 4.0、应用版本（`<help>/index.md` 的 version）与本次应用的指引文档清单。