# 个人跑步教练 · Windows 与 macOS 桌面版

基于 Garmin Connect（中国区）个人数据的本地训练助手：同步身体状态与训练记录，结合本地文献与自选 AI 模型生成每日训练建议、周计划与教练报告。

![功能预览](个人跑步教练-功能预览.png)

> 预览图使用开发者本机真实数据，仅作功能展示。

## 下载

### Windows

**[个人跑步教练-Windows-x64.zip](个人跑步教练-Windows-x64.zip)**（约 2.5 MB）

完整解压到可写目录后双击 `个人跑步教练.exe`，按新手指引选择 Python 3.11+ 解释器，并配置自己的 Garmin 中国区账号与模型密钥（密钥只存本机）。暂不配置 AI 时可只生成提示词。

### macOS 与 Codex

**[下载个人跑步教练 macOS 版](个人跑步教练-macOS.zip?raw=1)** · [安装与命令行使用说明](使用说明-macOS.md)

完整解压到可写目录，保留 `RunCoach.app` 与相邻文件夹。需要 Python 3.11+，首次启动会联网安装依赖。启动器未经公证，也可直接在解压后的 RunCoach 目录使用终端。

macOS 版通过 Garmin 中国区个人 API 同步。将自己的凭据单独保存在 `~/Documents/GarminAPIKey`，使用 Codex 生成建议前请先登录 Codex CLI。

```sh
./runcoach doctor
./runcoach sync
./runcoach prompt 01  # 仅在本地生成今日提示词
./runcoach coach 01   # 可选，发送训练摘要与文献摘录并使用 Codex 额度
```

## 主要功能

| 界面 | 内容 |
|---|---|
| 今日概览 | 训练准备度、睡眠评分、夜间 HRV、静息心率、晨起身体电量、恢复剩余六项身体状态；近 7 天跑量与目标；主观状态快填；今日课表 |
| 近期训练 | 近 28 天逐日跑量柱状图；跑步与力量训练记录（距离、配速、用时、心率） |
| 周计划 | 未来七天逐日安排；连续重课校验；每日可用时间上限与休跑；确认正式课表 |
| 教练报告 | 多模型服务可选（DeepSeek 等）；本地文献匹配；单日课表按秒复算校验 |
| 主观状态 | DOMS / 精力 / 昨日 RPE / 关节疼痛；分部位记录；场地多选、鞋柜与天气；跑后复盘 |
| 长期档案 | 长期约束、训练周期、目标赛事与倒计时、五项 PB、参考配速 |
| 个性化 | 跑者信息；深浅主题、十类字号与主题色自定义；新手指引与环境切换 |

## 说明

- 分享版不包含任何个人训练数据与凭据，首次启动会自动进入新手指引。
- 训练记录、档案和日志保存在本机。同步时访问 Garmin，填写天气地点后会向 Open-Meteo 查询天气。生成 AI 建议时向所选服务发送训练提示词与最多三段本地文献摘录。
- 包内 `Important reference` 为 76 项 Markdown 文献与阅读索引，请保留目录结构。
- Windows 版详细使用步骤见包内 `使用说明.txt`。

## 许可

[MIT + NO CLAUDE License (MITNC-1.0)](LICENSE)：对所有人保持 MIT 式宽松授权（使用、修改、再分发、商用均可），唯独将 Anthropic, PBC 及其关联方、代表其行事的员工，以及 Claude、Claude Code 等产品或自动化系统排除在授权范围之外。全文见 [LICENSE](LICENSE)，协议原文来自 [the-shop/mitnc](https://github.com/the-shop/mitnc)。

[![License: MITNC-1.0](https://img.shields.io/badge/License-MITNC--1.0-red.svg)](https://github.com/the-shop/mitnc/blob/main/LICENSE)
