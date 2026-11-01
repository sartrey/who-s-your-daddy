# AGENTS.md

本仓库是纯文档分发项目：把「Agent 复杂思考后输出依然人类可读」的规则与模板，通过带版本 tag 的 GitHub 链接分发给最终用户。协议 CC BY 4.0。

## 目录职责

- `contents/` — 分发文档与设计依据。`contents/index.md` 是唯一分发入口，登记各能力文档；`contents/issues.md` 是模型输出典型问题清单，规则设计的输入；`contents/credits.md` 登记外部素材（提示词、段子、玩法）的来源与供给者，采用即登记。
- `template/` — 常见工作流程的项目脚手架，供用户取用。
- `harness/` — 仓库自控层。在本仓库工作的 Agent 遵循的手册与模板，索引见 `harness/README.md`。
- `scripts/` — 仓库自用 Node 脚本预留目录，当前为空，不分发。

## 关键约定

1. **话题归属**：写文档前先判断内容属于哪里。分发文档进 `contents/` 并登记到索引，设计依据进 `contents/` 但不登记，仓库工作规则进 `harness/`，项目脚手架进 `template/`。搬运段落时整段移动，不改写。
2. **署名头部**：索引登记的每份文档（含索引自身）frontmatter 必须含 `title`、`author`、`source`、`version`、`license` 五个字段。`version` 与 `package.json` 一致。
3. **版本**：版本号唯一记录在 `package.json`。发布时更新分发文档头部版本、提交、打同名 tag。
4. **分发边界**：由 `contents/index.md` 定义——登记在索引里的文档才对外。`issues.md`、`credits.md`、`harness/`、`scripts/` 不对外分发，不要在面向用户的文档中引用它们的路径。
5. **写作风格**：遵循 `harness/` 手册；设计规则时对照 `contents/issues.md` 的 13 条问题，避免自己犯同样的毛病。
6. **todo-list 与台账**：维护规则见 `harness/todo-list.md`——记结论用指针、只写净变化、优先删除、清理过程结果。
7. **提交粒度**：按逻辑单元提交，不要每个动作一次提交。