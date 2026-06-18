# skill-forge

[English](./README.md) · [简体中文](./README.zh-CN.md)

> 元 skill：把"我想要一个能 XX 的 skill"变成一个真正能跑通验证的 skill。

## 这是什么

`skill-forge` 是给 [Claude Code](https://claude.com/claude-code) 用的一个 skill。它跑一个**验证驱动**的循环：

1. 收到用户一句话需求
2. 起草需求文档（含 agent 可判定的验证方法）
3. 用户审阅 → 锁定
4. 自主搜前人实现 + 读官方文档 + 写代码，验证通过才算完
5. 把"能跑通的操作"凝练成一个新 skill
6. 用独立子 agent 连续 N 次跑验证，全过才交付

skill-forge 自己就是一份 [`SKILL.md`](./SKILL.md) + 一份 [`templates/requirement.md`](./templates/requirement.md)。Claude Code 读这两份文件就能跑这个流程。

## 安装

```bash
git clone https://github.com/Crows12138/skill-forge.git ~/.claude/skills/skill-forge
```

下次新会话起,skill-forge 就出现在 skill 列表里。

## 使用

打开 Claude Code,对它说:

> 我想做一个 conventional commits 校验 skill

或者用 slash command:

> /skill-forge 帮我做一个 PDF 转 markdown 的 skill

之后 Claude Code 按 SKILL.md 的 7 步流程跑:先适用性筛查、再起草需求、等你审、自己实现、用子 agent 验证 N 次。**期间只在两个明确节点问你**(步骤 3 审需求文档、步骤 5 选安装位置),其他全自动。

## 核心硬约束

skill-forge 设计上不允许这些事发生:

1. **验证方法必须 agent 可判定**——脚本退出码、文件比对、输出包含特定字符串、子 agent 按 rubric 打分都行;纯主观 vibe check 不行
2. **验证通过是循环停止的唯一条件**——不许靠"试了很多次差不多就行了"收尾
3. **实现循环里不向用户提问**——唯一的逃生口是回头提议修改需求文档
4. **修改 skill 之前必须先输出"根因假设"段落**——禁止打补丁式加 if-else / 加防御性 prompt 凑过验证
5. **每一次产出都要能追溯到需求文档里的某条具体要求**——超出需求范围的"顺手优化"不做

任何一条违反都视为 skill-forge 自己失败。

## 流程概览

| 步骤 | 做什么 |
| --- | --- |
| 0 | 适用性筛查(不是所有需求都适合做成 skill)|
| 1 | 接收需求 |
| 2 | 起草需求文档(套 [`templates/requirement.md`](./templates/requirement.md))|
| 3 | 用户审阅 → 锁定 |
| 4 | 实现循环(搜前人实现 + 读官方文档 + 写 + 验证,不问用户)|
| 5 | 撰写新 skill 的 SKILL.md |
| 6 | 子 agent 连续 N 次验证(任何一次 fail 必须先做根因分析才允许改)|
| 7 | 交付 |

完整流程、每步细节、子 agent 用法约定见 [`SKILL.md`](./SKILL.md)。

## License

[MIT](./LICENSE)
