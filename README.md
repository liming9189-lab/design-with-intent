# Design with Intent

A portable [Agent Skill](https://agentskills.io/specification) for designing and reviewing interfaces. Compare layouts with identical content, carry one visual idea into the interaction, then check the rendered result. Instructions are in Chinese. Responses follow the user's language.

[SKILL.md](SKILL.md) contains the full workflow. No package installation, API key or external script is required.

## Claude Code

Copy the file to `.claude/skills/design-with-intent/SKILL.md` in a project, or `~/.claude/skills/design-with-intent/SKILL.md` for personal use. Keep any existing customizations. See [Claude Code Skills](https://code.claude.com/docs/en/skills).

> /design-with-intent Compare two layouts for a festival timetable. Keep the lineup fixed. Make the next show easy to find on a phone.

## 中文使用说明

将 [SKILL.md](SKILL.md) 放到上述目录即可使用。其他支持 Agent Skills 的工具可按各自约定导入 design-with-intent 文件夹。普通对话中可附上文件并要求模型按其中的流程完成当次任务。

| 场景 | 可以这样说 |
| --- | --- |
| 探索 | 用同一份音乐节节目单做两个方案。一个方便查下一场，一个方便追踪喜欢的乐队。说明取舍。 |
| 实现 | 选最方便现场使用的一版实现，检查窄屏、长乐队名和同时开演的情况。 |
| 评审 | 只看截图，说出第一眼看到什么、下一步会点哪里。指出最影响选场的一处，给出最小改动。 |

只有文字或截图时，可获得设计建议。实际运行与视觉验证取决于工具和项目权限。

## Credit

Inspired by techniques 1–6 in the public portion of Anshu Chimala’s [How to turn your AI into a world-class designer](https://www.lennysnewsletter.com/p/how-to-turn-your-ai-into-a-world). This independent adaptation adds practical checks and examples.
