# 中文论文去 AI 味 · paper-voice-zh

一个面向中文论文、数学建模和课程实验报告的 Codex Skill。用你自己改过的段落校准语气，找出哪些句子只有评价、没有证据，尽量少动已经写好的部分。无需安装 Python 依赖或配置检测平台。

## 看一个例子

原句：

> 实验结果充分证明，改进后的模型在各方面均取得了显著提升。

假设验证集准确率从 86% 升至 88%，单次推理时间从 12 ms 增至 19 ms。修改后：

> 验证集准确率提高了 2 个百分点，单次推理多用了 7 ms。

如果你只提供原句，它会指出缺少对照数据，不会补上这些数字。

## 安装

[下载当前分支 ZIP](https://github.com/8SH-str/Public/archive/refs/heads/paper-voice-zh.zip) 并解压。将里面的 `skills/paper-voice-zh` 整个文件夹复制到个人技能目录 `~/.codex/skills/` 下。自定义了 CODEX_HOME 时使用该目录下的 `skills`。确认文件层级为 `skills/paper-voice-zh/SKILL.md`。已有同名版本请先备份。若尚未识别，重启 Codex 后输入 `$paper-voice-zh`。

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

[核心规则](skills/paper-voice-zh/SKILL.md) · [改写对照](skills/paper-voice-zh/references/examples.md) · [实验报告约定](skills/paper-voice-zh/references/reports.md)

本工具不判断文章由谁撰写，不提供检测分数或过检保证。请按所在学校或期刊的规定披露 AI 辅助使用情况。
