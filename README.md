![Dong12321 · AI 应用开发与 Agent 工程](./assets/profile.svg)

# AI Native 应用开发与 Agent 工程

我做 AI 应用时，习惯先写下用户可能说的**第二句话**。

> “今天只有 15 分钟。”　“沙发也照刚才的风格。”　“第二张没识别出来，再试一次。”

用户只说了变化的部分。对我来说，AI Native 应用要让人能这样自然地改主意。Agent 负责记住仍然有效的条件，调用工具接着做，只追问缺失的信息，把关键决定留给用户。

## [循练](https://github.com/Dong12321/fittrace-sport-agent) · 私人运动训练 Agent

循练把健身、羽毛球和篮球的训练计划、打卡与复盘放在同一段对话里。用户拿到一份居家哑铃计划后说“今天只有 15 分钟”，助手就按新时长重排，依然用家里的哑铃。

我用 LangGraph 编排追问、检索和计划生成，通过 MCP 读取本人当前运动项目的档案和记录。每次改动后，程序重新检查时长、器材和场地。**只有用户确认过的最新草稿才能生效。**

[系统架构与对话样例](https://github.com/Dong12321/fittrace-sport-agent/blob/ec939bf3583d79f3d10c4ffc62574239cba40aae/docs/系统架构与业务样例.md) · [多轮复训测试](https://github.com/Dong12321/fittrace-sport-agent/blob/ec939bf3583d79f3d10c4ffc62574239cba40aae/evals/tests/integration/test_return_to_training.py)

## DocMind · 企业制度问答与财报分析（私有项目）

“这家公司去年营收增长了多少？管理层怎么解释？”

我把查证过程分成两步。DocMind 先核对表头和报告期，从表格里取出两期营收，交给程序计算同比增幅。接着，它回到财报正文，找出管理层给出的解释。回答附上**取数页码、计算过程和原文出处**，读者能自己复算，也能核对解释。

## [家居资产智能搭配](https://github.com/Dong12321/asset_matching_agent) · 多轮对话与图文检索

设计师选好一把椅子，又说“客厅沙发也照刚才的风格”。助手沿用上一轮的风格，把检索对象换成沙发。

我把**品类设为硬约束**。系统结合参考图提取风格线索，在同品类里按标签找候选，再结合标签匹配度和向量相似度排序。标签没有命中时，仍然只找沙发，并把结果标成近似匹配。

[按家具并行检索](https://github.com/Dong12321/asset_matching_agent/blob/main/backend/app/chat/agent/tools/style_match/stage2/search_per_asset.py) · [候选筛选与排序](https://github.com/Dong12321/asset_matching_agent/blob/main/backend/app/chat/agent/tools/style_match/stage2/multi_path_search.py)

## [食光与你](https://github.com/Dong12321/shiguang-with-you) · 双人相册与多模态记录助手

发一张照片，配上“昨天晚上一起做的”，小程序就会拟好一条相册记录。助手优先采用用户写明的时间、标题和分类，再结合图片补齐缺失信息。草稿可以编辑，确认保存后两个人都能回看。

连续发三张照片，第二张识别失败怎么办？我用消息 ID 关联原图、附言、时间和任务状态。点第二条消息重试，就能复用已上传的照片，另外两条记录不受影响。

[任务编排与重试流程](https://github.com/Dong12321/shiguang-with-you/blob/main/小wer_Harness架构说明.md) · [多模态云函数](https://github.com/Dong12321/shiguang-with-you/blob/main/miniprogram/cloudfunctions/xiaowerAi/index.js)

## [多源数据与知识图谱](https://github.com/Dong12321/data_association) · 从文档提取到关系查询

“这家机构参与过哪些事件？”线索散落在多份文档和业务表里。我把它们组织成图谱，让使用者可以从机构出发，沿着关系查到相关记录。

文本提取在后台异步执行，可以查看任务进度和提取结果。关系入库前，程序会核对起点、关系类型和终点。同一份材料重复导入时，已有的关系不会再写一次。

[文本提取与事件入库](https://github.com/Dong12321/data_association/blob/main/app/text_extractor/text_tasks.py) · [关系查询与去重](https://github.com/Dong12321/data_association/blob/main/app/knowledge_graph/services/relation_instance_services.py)

---

## 一次误判，怎样变成一组回归测试

有次给一份没填体重的档案做饮食计划，循练把“卧推 60 kg”当成了“体重 60 kg”。我修正了取值规则，把几种容易混淆的说法放进了[同一组回归测试](https://github.com/Dong12321/fittrace-sport-agent/blob/ec939bf3583d79f3d10c4ffc62574239cba40aae/evals/tests/integration/test_nutrition_weight.py)。

| 用户怎么说 | 系统应该怎样处理 |
| --- | --- |
| “卧推 60 kg，做了 3 组” | 体重仍然未知，需要时再问 |
| “体重 72 kg，卧推 60 kg” | 饮食计划使用 72 kg |
| “目标体重 60 kg” | 区分目标值和当前体重 |

我会对照**用户看到的回答、工具收到的参数、数据库里实际发生的变化**，检查 Agent 有没有做到它说的事。
