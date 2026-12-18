![Dong12321 · AI 应用开发与 Agent 工程](./assets/profile.svg)

# AI 应用开发与 Agent 工程

我做 AI 应用时，喜欢从用户的下一句话开始想。训练计划排好了，用户说“今天只有 15 分钟”，哪些条件需要重新确认？连续发了三张照片，其中一张没认出来，怎样让用户只重试那一张？

这两个问题分别来自我做的 **循练** 和 **食光与你**。

## 循练 · 私人运动训练 Agent

面向健身、羽毛球和篮球爱好者，把训练计划、打卡和复盘放进同一段对话。用户临时缩短训练时间时，助手会沿用已有的器材和场地信息，参考上次训练反馈，只追问缺少的条件。

- **从建议到执行**　用 LangGraph 编排追问、资料检索和计划生成，通过 MCP 读取当前用户的专项档案与训练记录。
- **让用户掌握写入权限**　区分“怎么记录”和“帮我记录”。计划通过时长、器材等条件校验，用户确认后才生效。旧草稿不能覆盖新计划，重复打卡只记一次。

[项目源码](https://github.com/Dong12321/fittrace-sport-agent) · [系统架构与业务样例](https://github.com/Dong12321/fittrace-sport-agent/blob/main/docs/系统架构与业务样例.md)

## 食光与你 · 双人相册与多模态记录助手

一款让两个人一起记录日常的微信小程序。发一张照片，附上一句“昨天晚上一起做的”，助手会结合照片、附言和可用的时间信息，拟好标题与描述。两个人可以在相册里回看确认保存的记录。

- **让助手少猜一点**　优先保留用户写明的标题、分类和时间，再由多模态模型补充缺失信息。每条记录先生成可编辑草稿。
- **单张失败，单张重试**　用消息 ID 关联原图、附言和任务状态。连续发图时，点失败消息即可找回对应照片和时间，复用已上传的文件，不影响其他记录。

[项目源码](https://github.com/Dong12321/shiguang-with-you) · [Harness 设计与重试流程](https://github.com/Dong12321/shiguang-with-you/blob/main/小wer_Harness架构说明.md) · [多模态云函数](https://github.com/Dong12321/shiguang-with-you/blob/main/miniprogram/cloudfunctions/xiaowerAi/index.js)

## 更多项目

| 项目 | 解决的问题 | 代码入口 |
| --- | --- | --- |
| [家居资产智能搭配](https://github.com/Dong12321/asset_matching_agent) | 设计师说“客厅沙发也照刚才的风格”，沿用上一轮的风格，重新定位家具，再结合参考图找出同品类候选。 | [按资产检索](https://github.com/Dong12321/asset_matching_agent/blob/main/backend/app/chat/agent/tools/style_match/stage2/search_per_asset.py) |
| [多源数据与知识图谱](https://github.com/Dong12321/data_association) | 把分散在文档和业务表中的事件、实体与关系组织成图谱，支持从一个实体追查相关记录。 | [文本处理](https://github.com/Dong12321/data_association/blob/main/app/text_extractor/text_tasks.py) · [关系处理](https://github.com/Dong12321/data_association/blob/main/app/knowledge_graph/services/relation_instance_services.py) |
