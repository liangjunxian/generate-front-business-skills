# SKILL.md 模板

> 给被生成的 skill 用的完整骨架。generate-front-business-skills 必须按这个骨架填空,
> 然后交给用户做最终复述确认(见 interview-questions.md Q9)。

---

```markdown
---
name: <slug-kebab-case>
description: >-
  <一句话,说明触发场景与产出。包含触发信号词。>
---

# <Title>

## 运行时执行协议(强制,先于任何写操作)

简单且无争议:第一行写`直接调整`,不展开 6 步。条件在常驻规则第 0 步。直改闭环:改完 lint → 按 `code-review-gates` 走查提示词只查 `+` 行并贴结论。
其余每轮第一行:`当前闸门: N/6 <共识|架构预检|TDD 红绿重构|跑完即删|Lint|走查>`。
停步条文在 `.cursor/rules/<slug>.mdc`,每轮已注入,此处不重复。未过当前闸门禁止写文件。

## 何时使用

- <触发场景 1>
- <触发场景 2>
- <触发场景 3>

## 落点

- **Cursor 技能**:`<project>/.cursor/skills/<slug>/`
- **Cursor 常驻闸门**:`<project>/.cursor/rules/<slug>.mdc`(`alwaysApply: true`)
- **走查闸门**:`<project>/.cursor/rules/code-review-gates.mdc`(`alwaysApply: true`,第 6 步,含走查提示词)
- **业务说明**(仅老工程且用户同意):`<project>/.cursor/skills/task-business-brief/`、`<project>/.cursor/rules/task-business-brief.mdc`、`<project>/.cursor/skills/<domain-slug>/`
- 默认只有走查与编码闸门这几处。用户同意业务说明或改了 Q10,才追加对应目录;默认不写 Claude Code,不写 sync 脚本。

## 本栈

> 只填扫描命中的那一个主栈。从 tech-stack-adapters 摘这几行,禁止抄 12 栈全表。

- **主栈**:<命中的栈>
- **测试**:`<目录>` / `<一条命令>`
- **Lint**:只对本轮改过的文件收口。有 eslint 则 `npx eslint <这些文件>`,不跑全仓
- **类型检查**:`<一条命令,或「无」>`
- **走查**:Lint 后按 `code-review-gates` 走查提示词只查本轮 diff 的 `+` 行,对外贴中文结论;有阻断先修
- **落点**:<UI / 接口 / 状态 / 工具各一行,只写本栈路径>

## 第 1 步要确认的点

一次只问一个,写进共识四行。不要另开一套问答流程。若已启用业务说明,先按 `task-business-brief` 产出四块梳理,再写共识四行。

- <本技能特有的一个确认点>
- <最多再列 4 条>

## [条件规则] 业务说明

> 仅老工程且用户同意时写入。非直改先读域说明再核对代码,产出短文档、分支表、`stateDiagram-v2`、执行建议,再写共识四行。
> 有阻断歧义只问一个问题。无阻断则等用户确认或写明「按此执行」。域说明与代码冲突时以代码为准。

## [条件规则] 业务落点变动触发提示词补充

> 如果业务逻辑或工程结构代码发生变动导致代码落点变化,提示词缺失或者需要补充,
> 也需要询问用户是否补充调整。

## 环境状态

> 三项都正常时,删除本节。降级或延后时各写一行,写明第几步怎么做。

- TDD:<删除 / 降级为最小自检 / 延后,命令 `...`>
- Lint:<删除 / 仅做结构校验 / 延后,命令 `...`>
- 类型检查:<删除 / 不跑 tsc / 延后>

## 输出 / 产物

- ...

## 反模式

- ❌ 未声明 `当前闸门: N/6`,或用户未确认就写文件。简单无争议的直改除外,直改第一行写 `直接调整`
- ❌ 没失败测试就写实现;字段或接口入参不清楚就猜。直改除外
- ❌ 简单无争议却展开 6 步;有歧义或改字段、改结构时走直改
- ❌ 用全仓 eslint 做收口
- ❌ 留下本次 `local-tests/`;本轮改过的文件仍有 lint error 就宣称完成
- ❌ Lint 过了未走查就宣称完成
- ❌ 已启用业务说明却未贴短文档、分支表、`stateDiagram-v2`、执行建议就进入后续闸门
- ❌ 改了共识以外的文件

## references / 子目录

> 默认不建。只有本栈命令放不进上面几行时,才加一个 references 文件,SKILL.md 里留一行链接。
```

---

## 填空检查清单(落盘前过一遍)

```
Template Fill:
- [ ] frontmatter name 与目录名一致,kebab-case;description ≤ 1024,含触发场景
- [ ] 默认只落 Cursor:`SKILL.md` + `cursor-rule.mdc` → `.cursor/rules/<slug>.mdc`(`alwaysApply: true`)
- [ ] 另写含走查提示词的 `code-review-gates.mdc` → `.cursor/rules/code-review-gates.mdc`(`alwaysApply: true`);`{allRule}` 从目标工程规则抽取
- [ ] 用户未改 Q10 时,产物里没有 Claude Code 目录,也没有 sync 脚本
- [ ] 一级标题后第一节是「运行时执行协议」,含 `当前闸门: N/6` 与禁止写文件,且不重复常驻规则全文
- [ ] `cursor-rule.mdc` 含第 0 步直改、6 步顺序(含走查)、四行共识、确认前禁止写文件、先失败测试、删除 `local-tests/`、只 lint 本轮改过的文件、禁止猜字段
- [ ] 「本栈」只有命中的那一栈,没有 12 栈全表
- [ ] 没有与闸门平行的「多轮一对一问答」或「强制工作流」索引
- [ ] 环境正常时没有 TDD/Lint/类型检查状态大段;降级时各一行
- [ ] 若老工程且用户同意业务说明 → 业务说明小节在,并已落盘 task-business-brief 与域说明;业务落点变动原文总是在
- [ ] SKILL.md 宜 ≤ 80 行。更长通常是把生成器文档或全栈表抄进去了
- [ ] 若用户选了 ≥2 个编辑器且策略 = A/D,才生成 scripts/sync.ps1 + scripts/sync.sh
```
