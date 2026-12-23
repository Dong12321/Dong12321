![Dong12321 · AI 应用开发与 Agent 工程](./assets/profile.svg)

# AI Native 应用开发与 Agent 工程

计算机硕士在读 · 关注 AI Native 应用、Agent 编排与 Harness 工程、多模态检索与评测驱动迭代。

做 AI 应用时，我习惯从用户的下一句话开始想：

- 训练计划排好了，用户说“今天只有 15 分钟”——哪些条件可以沿用，哪些必须重新确认？
- 连续发了三张照片，其中一张识别失败——怎样让用户只重试那一张，而不打断整段记录？
- 设计师说“客厅沙发也照刚才的风格”——如何承接上文意图，在数千件资产里稳定换出同品类候选？

下面这些项目，都是围绕这类真实边界问题做出的工程实践。

## [循练](https://github.com/Dong12321/fittrace-sport-agent) · 私人运动训练 Agent https://fittrace.icu/

面向健身、羽毛球和篮球场景，把训练计划生成、打卡与复盘收进同一段对话。当用户中途调整时长、场地或状态时，系统沿用已有约束，只追问缺失条件，而不是推倒重来。

用 LangGraph 编排追问、检索与计划生成，通过 MCP 读取当前运动项目的个人档案与历史记录。每次调整计划后，程序自动重检时长、器材与场地约束；**只有用户确认过的最新草稿才能生效。**

[系统架构与对话样例](https://github.com/Dong12321/fittrace-sport-agent/blob/ec939bf3583d79f3d10c4ffc62574239cba40aae/docs/系统架构与业务样例.md) · [多轮复训测试](https://github.com/Dong12321/fittrace-sport-agent/blob/ec939bf3583d79f3d10c4ffc62574239cba40aae/evals/tests/integration/test_return_to_training.py)

## DocMind · 企业制度问答与财报分析（私有项目）

面向企业制度查询与财报分析，把“数据核对”和“正文归因”拆成两步，避免模型在长文本里直接心算或混淆口径。

面对同比变化与原因解释这类复合问题，DocMind 先核对表头与报告期，从财报表格抽取多期原始数据并交由程序计算，再回到正文定位管理层说明。回答附上**取数页码、计算过程和原文出处**，方便直接复算与核对。

## [家居资产智能搭配](https://github.com/Dong12321/asset_matching_agent) · 多轮对话与图文检索

面向多轮软装搭配场景，支持在连续对话中继承上一轮已确认的风格条件，同时切换目标房间或家具品类，完成图文混合检索与选型。

检索阶段将**目标品类设为硬约束**：结合参考图提取风格线索后，只在同品类资产内按标签召回，再综合标签匹配度与向量相似度排序。标签未命中时也不跨品类乱推，而是降级返回同品类的近似匹配并显式标注。

[按家具并行检索](https://github.com/Dong12321/asset_matching_agent/blob/main/backend/app/chat/agent/tools/style_match/stage2/search_per_asset.py) · [候选筛选与排序](https://github.com/Dong12321/asset_matching_agent/blob/main/backend/app/chat/agent/tools/style_match/stage2/multi_path_search.py)

## [食光与你](https://github.com/Dong12321/shiguang-with-you) · 双人相册与多模态记录助手

面向双人日常记录的微信小程序，支持通过“图片 + 附言”生成可编辑的相册草稿，确认保存后双方共享回看。解析时**优先保留用户显式写明的时间、标题和分类**，再由多模态模型结合图片补齐缺失信息。

针对批量发图下的局部识别失败，系统用消息 ID 关联原图、附言、时间与异步任务状态。单条任务失败时可直接原地重试并复用已上传文件，不影响同批次其他记录。

[任务编排与重试流程](https://github.com/Dong12321/shiguang-with-you/blob/main/小wer_Harness架构说明.md) · [多模态云函数](https://github.com/Dong12321/shiguang-with-you/blob/main/miniprogram/cloudfunctions/xiaowerAi/index.js)

## [多源数据与知识图谱](https://github.com/Dong12321/data_association) · 从文档提取到关系查询

针对线索分散在非结构化文档与多张业务表中的场景，将实体、事件与关联关系组织为知识图谱，支持从任意实体出发沿着关系链路追查相关记录。

文本提取在后台异步执行，支持查看任务进度与抽取结果。关系入库前按起点、关系类型和终点做校验与幂等去重，**同一份材料重复导入不会重复写入已有关系。**

[文本提取与事件入库](https://github.com/Dong12321/data_association/blob/main/app/text_extractor/text_tasks.py) · [关系查询与去重](https://github.com/Dong12321/data_association/blob/main/app/knowledge_graph/services/relation_instance_services.py)

## 怎样设计 Agent 评测

测 Agent 不能只看回复像不像人话。我做评测的核心原则，是同时对照**用户看到的回答、工具收到的参数、数据库里实际发生的变化**，确认系统真的做到了它说的事。

具体会按三层来拆：

| 评测维度 | 重点验证什么 | 典型做法 |
| --- | --- | --- |
| **边界与歧义提取** | 容易混淆的表达会不会被误判或错提 | 围绕单条误判补齐正例、负例与混淆项（例如区分“卧推 60 kg”“体重 72 kg”与“目标体重 60 kg”），固化为[对比回归集](https://github.com/Dong12321/fittrace-sport-agent/blob/ec939bf3583d79f3d10c4ffc62574239cba40aae/evals/tests/integration/test_nutrition_weight.py) |
| **多轮状态与工具调用** | 上下文继承、缺参追问与校验逻辑是否稳定 | 覆盖中途改条件、跨轮复训等长链路，验证旧约束是否保留、工具入参和程序硬校验是否按预期触发（如[多轮复训测试](https://github.com/Dong12321/fittrace-sport-agent/blob/ec939bf3583d79f3d10c4ffc62574239cba40aae/evals/tests/integration/test_return_to_training.py)） |
| **可控写入与异常恢复** | 边界或失败路径下会不会污染真实状态 | 验证未确认草稿不生效、旧草稿不覆盖新计划、重复写入幂等防重，以及局部失败后的状态隔离 |

遇到一次误判时，我不只改单条规则或 Prompt，而是先定位问题落在哪一层（路由截断、字段提取、检索约束还是工具校验），再把同类边界说法扩成一组对比用例并入回归集，避免修好一处、带坏另一处。
