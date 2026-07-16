# interview-experience-breakdown

一个用于 [Claude Code](https://claude.com/claude-code) 的 skill,帮助你把散乱的实习/项目工作记录拆解成可讲、可被追问的面试素材。

## 它能做什么

给它两样东西:

1. **原始工作记录**——按日期组织的流水文本(通常是每日笔记、日报、飞书文档摘录)
2. **简历上已经写好的实习经历**——通常 2-3 条 bullet

Skill 会按 4 步顺序执行,每步等你确认:

1. **总结项目经历**:从工作记录中提取指定项目相关内容,按时间线组织成完整总结(不丢细节、不错拼、不编造)
2. **8 维度拆解**:按背景 / 价值 / 角色 / 负责内容(体现主动思考)/ 问题及解决方案 / 项目结果 / 个人产出 / 复盘 8 个维度拆解
3. **2-3 分钟面试讲稿**:叙述风格,第一人称口语化,附节奏切分、重音词、可能被追问的点
4. **模拟面试官挖坑提问**:15-20 个由浅入深的问题,分 6 组组织,每题附"面试官想考察什么 + 回答注意事项",末尾附"雷区清单"

## 安装

把 `SKILL.md` 放到 Claude Code 的 skills 目录:

```bash
mkdir -p ~/.claude/skills/interview-experience-breakdown
curl -o ~/.claude/skills/interview-experience-breakdown/SKILL.md \
  https://raw.githubusercontent.com/00menghui00/interview-experience-breakdown/main/SKILL.md
```

或者直接 clone:

```bash
git clone https://github.com/00menghui00/interview-experience-breakdown.git \
  ~/.claude/skills/interview-experience-breakdown
```

## 使用

在 Claude Code 里明确调用:

> 用 interview-experience-breakdown skill 拆解一下这段经历
>
> 【工作记录】
> ...(粘贴按日期组织的流水记录)
>
> 【简历经历】
> ...(粘贴简历上的 2-3 条 bullet)

Skill 会按 4 步顺序执行,每步都会停下来问你"这份 X 准确吗?确认后进入下一步"——你可以随时打断、修正、微调。

## 为什么这样设计

- **分步停顿**:每一步输出都很长,且后续依赖前一步的准确性。一次跑完 4 步,早期错误没机会修正。
- **红线明确**:不丢细节、不错拼、不编造、保留原词、诚实反映实习生身份。写在 skill 底部,4 步都要遵守。
- **挖坑题重表述真实性**:简历上每一个"漂亮的措辞"(0-1 / 深度 / 显著 / 成功推动 / 主导)都是挖坑点。这个 skill 会明确追问这些词背后的真实性。

## 触发方式

**只在明确调用时触发**,不会被"帮我准备面试"这类模糊表述带偏。

## License

MIT
