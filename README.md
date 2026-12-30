# Zeal Bridge

**面向 Gaussian 用户的 Windows 桌面工作台**　·　07 公测　·　[English](README.en.md)

打开一份计算日志，就能把优化判据、分子结构和原文对应起来。选中某一步，查看当时的几何构型，再量一量关心的键长或键角。

**[下载 Windows x64 便携版 · 205.8 MiB](https://zealbridge.zeal0711.cn/download)**　｜　[在线试读](https://zealbridge.zeal0711.cn/guide)　｜　[07 发布说明](https://github.com/zeal0711/zeal-bridge/releases/tag/v07)　｜　[反馈问题](https://zealbridge.zeal0711.cn/feedback)

[![Zeal Bridge 结构页，显示一份含 93 个原子的铁卟啉衍生物示例输入](images/structure.png)](https://zealbridge.zeal0711.cn/)

*结构页实拍。演示用 GJF 含 93 个原子，尚未执行计算。*

## 先看一份三步的优化日志

[在线打开水分子练习](https://zealbridge.zeal0711.cn/guide)，无需安装。也可以下载 [练习日志](https://zealbridge.zeal0711.cn/guide/zb-water-demo.log) 和 [对应的输入文件](https://zealbridge.zeal0711.cn/guide/zb-water-demo.gjf) 在桌面端操作。

1. 在「诊断」里选第 2 步。两项力已经达标，两项位移仍超过阈值。切到第 3 步，四项全部达标。
2. 在「结构」里打开原子号，按住 **Ctrl** 依次选 H2、O1、H3。点「量测轨迹」，看 H–O–H 键角从 110.0° 变为 104.6°，最后为 104.5°。
3. 到「分析」导出 Excel，在「轨迹量测」表核对这三个角度。

练习文件是手写的合成示例，只供熟悉操作。它没有频率计算结果。

## 处理自己的计算

| 你想知道什么 | 从哪里看 |
| --- | --- |
| 同一个分子，不同多重度都算到哪一步了？ | 用「项目总览」查看作业矩阵，点格子展开计算历史。 |
| 作业停在哪里？ | 在「诊断」查看终止信息和收敛判据，对照相应的日志原文。 |
| 哪些原子在动？ | 在「结构」切换几何帧、量测距离与夹角。有振动位移数据时可查看振动模式。 |
| 想把结果放进表格？ | 在「分析」核对日志已输出的能量、自旋、轨道和热化学数据，再导出 Excel。 |
| 下一步的输入文件怎么改？ | 可选用 AI 助手讨论原因，检查 GJF 草稿，确认后另存。软件不会提交 Gaussian 计算。 |

<details>
<summary>看一个报错示例 · 为什么能量已接近平稳，优化仍然停了？</summary>

示例中第 10 步用完了优化步数。最大力和均方根力都已达标，两项位移仍超出对应的阈值。仅凭能量曲线很难看出差别。

![合成的 NO₂ 优化示例，能量曲线趋平，但两项位移未达标](images/diagnosis.png)

</details>

## 下载与首次运行

在[官网](https://zealbridge.zeal0711.cn/download)阅读使用条件并下载 `Zeal-Bridge-07-Windows-x64.zip`。对照 [SHA-256 校验清单](SHA256SUMS.txt)，完整解压到新目录，进入 `Zeal Bridge 07` 文件夹，双击 `Start.exe`。

> **07 版尚未签名。** Windows SmartScreen 可能阻止首次启动。若被拦截，请保留系统防护，通过[官网反馈页](https://zealbridge.zeal0711.cn/feedback)告诉我们 Windows 版本和提示原文。校验值只能核对文件是否一致。

GitHub 的 **Source code** 压缩包只包含这里的说明、截图和练习文件。Windows 程序从官网下载。[第三方源码及许可](https://zealbridge.zeal0711.cn/download#fingerprint)可单独获取。

## 资料与反馈

查看日志、结构和分析结果可以在本机完成，无需配置 AI。启用外部 AI 服务前，请在「设置」里核对服务和发送范围。发给模型的资料可能包含坐标、标题或原文。

[提交文字反馈](https://zealbridge.zeal0711.cn/feedback)时，写清操作步骤、预期结果和实际现象即可。请勿提交未公开研究数据、完整日志或密钥。[查看隐私说明](https://zealbridge.zeal0711.cn/privacy)
