# 中文论文润色与论文去AI味 · Paper-Voice-ZH

用于大学生论文写作、数学建模论文和实验报告的 **Codex 中文 Skill**。给它一段你亲自改过的文字，它会参考你的语气，找出空话、重复解释和缺少证据的判断。可以只检查，也可以只改指定章节。

[下载 ZIP](https://github.com/8SH-str/Paper-Voice-ZH/archive/refs/heads/main.zip) · [安装方法](#安装) · [改写对照](skills/paper-voice-zh/references/examples.md) · [核心规则](skills/paper-voice-zh/SKILL.md)

## 适合哪些任务

| 材料 | 重点检查 |
| --- | --- |
| 中文课程论文、毕业论文 | 让摘要回答研究问题，区分文献结论和个人推断，保留引文归属 |
| 数学建模论文 | 核对符号和约束，避免把找到的可行解写成已证明的最优解 |
| 课程实验报告 | 对照表格检查单位、分母和数据集，按需沿用 WPS 模板与颜色标注 |

## 看一个例子

原句：

> 实验结果充分证明，改进后的模型在各方面均取得了显著提升。

假设验证集准确率从 86% 升至 88%，单次推理时间从 12 ms 增至 19 ms。修改后：

> 验证集准确率提高了 2 个百分点，单次推理多用了 7 ms。

如果你只提供原句，它会指出缺少对照数据，不会补上这些数字。

## 安装

1. [下载仓库 ZIP](https://github.com/8SH-str/Paper-Voice-ZH/archive/refs/heads/main.zip) 并解压。无需安装额外的 Python 依赖或配置检测平台。
2. 将解压目录中 `skills/paper-voice-zh` 整个文件夹复制到 `~/.codex/skills/`。Windows 用户可在文件资源管理器中输入 `%USERPROFILE%\.codex\skills`。自定义了 `CODEX_HOME` 时使用该目录下的 `skills`。如有同名版本，先备份。
3. 确认文件层级为 `skills/paper-voice-zh/SKILL.md`。在 Codex 中输入 `$paper-voice-zh`，若未识别可重启 Codex。

## 三种用法

```text
$paper-voice-zh 只检查这篇论文哪里像 AI。按章节列出原句和修改建议，不保存文件。
```

```text
$paper-voice-zh 参考我改过的第二节，只精简第三节。保留公式、引文和限定条件，数据对不上就单列。
```

```text
$paper-voice-zh 根据表 4 续写问题二的分析。说明哪个方案更快，代价是什么。没有依据的原因先不写。
```

附上待改原稿即可开始。若有本人定稿、课程模板或原始结果，请标明各自用途。涉及隐私的材料请先脱敏，无需向本仓库提交论文。

## 关于论文降AI率和论文防AI检测

如果你关注 AIGC 痕迹优化，可以先让它标出哪些句子换到另一篇论文里也能照用，再对照实验记录或文献补足依据。它不判断文章由谁撰写，不提供检测分数或过检保证。请按所在学校或期刊的规定披露 AI 辅助使用情况。

发现改写后数字、引文或原意发生变化，可以[提交问题](https://github.com/8SH-str/Paper-Voice-ZH/issues)，附上脱敏的最小示例和期望结果。涉及报告格式时可参考[实验报告约定](skills/paper-voice-zh/references/reports.md)。
