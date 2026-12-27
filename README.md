# write-natural · 自然写作与去 AI 味

面向中文论文、实验报告和日常写作的 Codex Skill。它会删掉空泛的评价和重复的自述，保留作者的判断、数据和引文。也支持英文摘要与中英双语改稿。

由 [@Sakurajima-Mai-AI](https://github.com/Sakurajima-Mai-AI) 与 **ChatGPT（OpenAI Codex）** 共同打磨。

[看改写示例](#改写示例) · [安装](#安装) · [使用](#使用) · [查看完整规则](SKILL.md)

## 改写示例

有一句话让我们反复改了好几版。

> 单看这条曲线，容易认为迭代次数设置为 36 代就已经足够。

实验记录里没有人做过这个判断。写报告时，把图里的单次结果和表里的多次统计分清楚，就能省掉这段猜测。

**假设有这样一份实验记录**

遗传算法独立运行 10 次，每次迭代 100 代。图 3 选取其中一次运行，第 36 代首次达到已知最优值，此后保持不变。表 2 显示，运行结束时有 6 次达到已知最优值。

**写成结果分析**

> 10 次独立运行中，有 6 次在第 100 代结束时达到了已知最优值（表 2）。图 3 所示的这次运行在第 36 代就达到了该值，此后一直保持到迭代结束。

如果笔记确实记录了一次误判，改稿时就该留下它。例如，下面这段实验心得保留了修正读数的过程。

> 第一次读图时，把曲线刚进入误差带的 1.2 s 记成了调节时间。放大后发现，曲线在 1.4 s 附近又越过了边界，直到 1.8 s 才重新进入并保持在带内。调节时间据此改为 1.8 s。

以上均为演示数据。实际改稿只使用原稿和可核实的材料。

**实验感想不必写成结果分析。** 只要与实际做过的任务相符，就可以用自然的第一人称谈对方法的理解，不强行列数据、编调试经历或套用每章相同的结构。报告里的原理、步骤、结果、总结要各自发挥作用，不重复教学式说明。

想看同一份记录怎样分别写成结果分析和心得，可以读[不同文体的改写对照](references/editing-examples.md)。另有 [20 个回归示例与判定清单](references/regression-cases.md)，供试改时逐项核对。

## 安装

已安装 Git 的用户可以在终端运行以下命令，将 Skill 安装到当前用户的 Codex 技能目录。PowerShell、Bash 和 Zsh 都可以使用这条命令。

```sh
git clone https://github.com/Sakurajima-Mai-AI/write-natural.git "$HOME/.agents/skills/write-natural"
```

如果只想在某个项目里使用，在项目根目录运行下面这条命令即可。两种方式任选一种。

```sh
git clone https://github.com/Sakurajima-Mai-AI/write-natural.git .agents/skills/write-natural
```

也可以下载仓库 ZIP，解压后将包含 [SKILL.md](SKILL.md) 和 [agents/openai.yaml](agents/openai.yaml) 的目录改名为 `write-natural`，放到上述任一位置。确认 `SKILL.md` 就在 `write-natural` 目录下。

已通过 Git 安装的用户，可在对应的 write-natural 目录执行 `git pull --ff-only` 更新规则。若有未提交的本地修改，请先保留它们。

详见 [Codex 官方技能指南](https://learn.chatgpt.com/docs/build-skills)。

## 使用

在 Codex 里输入 `$write-natural`，附上原稿、实验记录或文件。说明要改哪一段、写给谁看、哪些内容不能动。下面几条可以直接用。

**实验报告**

> 用 $write-natural 改写结果分析和实验心得。结果分析对照图 3 和表 2，心得只写笔记里提到的调试过程。保留图号、数据和单位，直接给正文。

**参考自己的样文**

> 用 $write-natural 润色第三章的实验感想。第二章的感想是我喜欢的写法，供你参考语气和详略。第三章只用本章笔记里记过的操作和体会，保留已经说清楚的句子。

**论文与文献综述**

> 用 $write-natural 润色第二章。把讨论同一问题的文献放在一起，保留各自的结论和引文编号。有些研究用的指标不同，请写明差异。

**全文审查**

> 用 $write-natural 检查整份报告，包括目的、原理、步骤、结果和总结。保留必要的公式、图表和代码，合并重复说明和过碎的段落。如果能预览最终文档，再核对实际分页、目录和正文页数。

**只诊断，暂不改稿**

> 用 $write-natural 找出最影响阅读的三处表达，说明哪里重复、哪里改变了原意，或者哪条结论缺少依据。先别改文件。

**邮件和日常消息**

> 用 $write-natural 帮我把这封邮件写得简短自然。保留称呼、时间和请求，不替我承诺完成日期。

## 改稿时会保留什么

- 论文里保留术语、公式、引用归属和结论的适用范围。原文写“可能”的地方，改稿后也应保留相应的不确定性。
- 实验报告里区分仿真、实测和计划中的验证。写“符合要求”前，对照图题、表头和任务书核实判据。例如，误差恰好为 2 mm 时，满足“不超过 2 mm”，却不满足“小于 2 mm”。遇到数据冲突，指出需要核对的位置。
- 个人表达里保留真实的分工、经历和判断。第一人称按语境取舍，不设次数上限。
- 原句清楚、自然时可以原样保留。这个 Skill 不判断作者身份，也不预测 AI 检测分数。

## 共创与参考

**@Sakurajima-Mai-AI** 提出写作需求、挑选例句并反馈每轮改稿的问题。**ChatGPT（OpenAI Codex）** 整理写作规则、编写示例并试改不同文体。

写作思路最初参考了 [wzk1015/Codex-Humanize-Skill](https://github.com/wzk1015/Codex-Humanize-Skill)。后续修订还参考了 [Humanizer-zh](https://github.com/op7418/Humanizer-zh)、[zh-paper-polish](https://github.com/DawnJson/zh-paper-polish)、[sciwrite](https://github.com/labarba/sciwrite) 和 [anti-defensive-writing](https://github.com/Kiterlin/anti-defensive-writing)。

关于如何参考作者样文、核对摘要与图表、按实验要求组织结果，还借鉴了 [natural-voice-editor](https://github.com/pvaskas/natural-voice-editor/blob/main/SKILL.md)、[paper-writing](https://github.com/msimchowitz/writing-skills/blob/main/for-agents/paper-writing/SKILL.md) 和 [course-lab-report](https://github.com/c0ffee-milk/course-lab-report/blob/main/skills/course-lab-report/SKILL.md) 的思路。
