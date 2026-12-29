<p align="center">
  <img src="docs/figs/hero-banner.svg" width="100%" alt="completion-learn" />
</p>

中文 · [English](README.en.md) · [设计笔记](docs/three-axis-evolution.md) · [SKILL.md](SKILL.md)

AI 帮我把 bug 修好了。下次遇到同样的报错，我知道第一眼该看哪里吗？

`completion-learn` 是我用来复盘人机协作的 skill。**任务完成后，明确叫它才会开始。** 它会回看这次对话，找出一个值得自己保留的判断，再设计一次少给点提示的练习，看看下次能不能独立做出来。

## 一次排错之后

假设你让助手反复改日期格式，最后才发现，导出少一天是因为两端用了不同的时区。留在刚才的会话里说一句就够了。

> 用 completion-learn 复盘刚才的排错过程。只给建议，不改文件。

一份简短的复盘可能这样写。

| 顺序 | 这次值得记住什么 |
| --- | --- |
| Self · 自己 | 你拿出跨午夜的那条记录后，差异才显现出来。下次先找一条能区分两种解释的数据。 |
| Collaboration · 协作 | 让助手先列出“解析格式错了”和“时区不同”各自会造成什么结果，再决定改哪段代码。 |
| Tool · 工具 | 在现有导出测试里加一个跨日用例就够了，暂时不用为这次排错新建 skill。 |

**留下一条规则**　两种原因都说得通时，先找一个能让它们给出不同预测的例子。

**下次试一次**　如果周报里周日的记录跑到了周一，先自己写下要对照的两个时间值，再让助手检查判断。

如果关键线索一直是助手给的，练习就缩小到独立找出一条异常记录。如果你已经能自己定位原因，就换个相邻问题试试。复盘会据此调整难度。一次修复成功能说明问题解决了，能否独立复现判断，还得留到下一次验证。

## 安装和调用

在支持 skill 的客户端里，保留整个 [references/](references/) 目录。下面是 [Codex 首次安装](https://learn.chatgpt.com/docs/build-skills)示例，已有同名 skill 时先检查本地内容。

```bash
git clone https://github.com/cnfjlhj/completion-learn.git
# Codex
mkdir -p ~/.agents/skills/completion-learn
cp -R completion-learn/SKILL.md completion-learn/references ~/.agents/skills/completion-learn/
```

[Claude Code](https://code.claude.com/docs/en/skills) 用户可以改用以下目录。要使用 `/learn-complete`，再单独复制[命令文件](commands/learn-complete.md)。

```bash
mkdir -p ~/.claude/skills/completion-learn ~/.claude/commands
cp -R completion-learn/SKILL.md completion-learn/references ~/.claude/skills/completion-learn/
cp completion-learn/commands/learn-complete.md ~/.claude/commands/
```

可直接按名字请求复盘，也可以指定关注点。

```text
/learn-complete
/learn-complete debugging
/learn-complete collaboration
```

任务还在进行、只想看进度或继续排错时，照常工作即可。复盘会在你明确要求、任务也已结束时进行。

## 想改成自己的版本

[输出示例](references/sample-output.md)展示一份完整复盘。[练习与提问](references/question-bank.md)可以用来换角度。[工具改进规则](references/tool-evolution-routing.md)解释了什么时候修改已有 skill、什么时候值得新建，以及什么时候只保留建议。

从 [ai-collab-playbook](https://github.com/cnfjlhj/ai-collab-playbook) 拆出，采用 [MIT 许可](LICENSE)。
