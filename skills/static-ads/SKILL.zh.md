# 电商投流静态广告图（Static Image Ads）

> 中文阅读指南。给 AI 执行的指令见同目录 `SKILL.md`，详细打法见 `references/`。

帮独立站和出海卖家低成本批量产出高转化、无「AI 塑料味」的投流静态广告图（默认美国市场，适配 Meta Feed / Stories、Instagram 与展示版位）：从异构概念排期、版式选择、冷流量遮图盲测，到保真 AI 生图提示词与设计师分镜单。

## 内容目录

| 需求 | 参考文件 |
|---|---|
| 8 种高转化静态广告版式、Andromeda 异构批次排期、冷流量「遮图盲测」标题法与直发/本土仓合规边界 | [formats-and-creative-diversity.md](references/formats-and-creative-diversity.md) |
| 去 AI 塑料味实操：官网字体参考表、禁描外观保真铁律、iPhone 真实生活质感与 `<200 词` 无状态坐标提示词 | [brand-fidelity-and-prompting.md](references/brand-fidelity-and-prompting.md) |
| 完整示例（CoreSeat B2C 3 套异构静态图 + Brightwell B2B 静态图）：参数表、无状态生图提示词与配套投放文案 | [coreseat-static-ads-example.md](references/coreseat-static-ads-example.md) |

## 核心规则

- **一图只打透一个切角**：禁止把所有卖点堆在一张图上；单图最多 1 条主钩子 + 1 条副标 + 简短标签，批量测款必须同时错开人群、动机与版式。
- **标题必须过「遮图盲测」**：把画面挡住只读主标题，陌生冷流量必须一秒看懂卖什么具体品类、给谁用、解决后的真实结果。
- **实拍原图与真实品牌字体锁死**：喂入真实商品抠图/实拍图时严禁在提示词里描写瓶身或产品外形（越描越重画变形），并用官网真实字体渲染一张字体样本图作为纯字形参考。
- **无状态重写提示词**：生图模型没有多轮对话记忆，每次微调都重新输出一段 200 词以内、带百分比坐标的完整终态提示词，不在聊天框追着修补。
