# Task02：第 2 章 工具与执行（Agent Harness、MCP 与 Skills）

> **课程**：Datawhale 87 期组队学习《How-Agentic | 从零开始设计智能体》  
> **章节**：第 2 章 工具与执行  
> **实验环境**：Windows 11 + PowerShell + `uv` + Python 3.12 / 3.13  
> **使用服务**：阿里云百炼 `qwen3.8-flash`（Chat Completions + Tool Calling）、Tavily Search、高德地图官方 MCP（Web 服务）

---

## 一、核心知识梳理

第 2 章围绕一个真实可运行的**旅行助手（`travel_assistant`）**，展示了智能体如何从简单的“调用大模型”演进为工程上可控的 **Agent Harness**：

1. **工具登记与执行护栏（`registry.py` / `plan_tools.py`）**
   - 所有工具统一注册到 `ToolRegistry`，在执行前先做 **JSON Schema 参数校验**，把格式错误拦在执行之前。
   - 文件写入采用 **SHA-256 内容哈希版本号** 做乐观锁校验 + 临时文件原子替换，防止基于过期状态误覆盖。
   - 面对“响应丢失但实际可能已落盘”的未知结果，工具如实返回不确定状态，由行动循环先 `read_plan` 回读磁盘真实状态，再决定下一步，而不是盲目重试。
2. **统一行动循环 + 预算控制（`loop.py` / `harness.py` / `config.toml`）**
   - 核心循环保持极简：`调用模型 → 执行工具 → 回传结果 → 再次调用`。
   - 通过 `config.toml` 在本地 Harness 层控制预算上限（如 `max_calls = 10`、`max_tools = 16`、`max_searches = 4`），避免智能体失控循环消耗额度。
3. **能力扩展解耦：MCP、Skill 与按需工具发现（`plugins/`）**
   - **MCP**：以标准协议接入外部能力（本地资料 MCP、高德地图 MCP），统一注册到同一份 `ToolRegistry`。
   - **Skill**：初始只在系统提示中暴露简短摘要，需要时由模型主动调用 `load_skill` 按需加载完整操作指南，减少无关上下文干扰。
   - **按需工具发现（Discovery）**：初始仅展示工具目录，模型选定后再经 `discover_tools` 加载完整参数定义；但工具发现只是上下文裁剪策略，不能替代权限与参数校验。

---

## 二、环境搭建与踩坑记录

1. **依赖同步**：主程序与 5 个实验共用 `chapter02/travel_assistant/` 下的一套 `uv.lock` 锁定环境：
   ```powershell
   cd chapter02\travel_assistant
   uv sync --locked --extra mcp
   ```
2. **配置排查与踩坑**：
   - `BOOK_API_KEY`（大模型）与 `TAVILY_API_KEY`（网页搜索）是两个独立服务，不能混用；实验 2-3 ~ 2-5 不依赖 Tavily，仅主程序默认任务需要。
   - `AMAP_API_KEY` 必须填写高德开放平台中 **Web 服务** 对应的 32 位 Key（注意不要误填成应用名称）。
   - 主程序运行时模型提示“本次联网搜索额度只够完成 4 组检索”，排查后确认并非 Tavily 免费额度耗尽，而是 `config.toml` 中 `max_searches = 4` 的本地 Harness 预算上限生效。

---

## 三、完整实验复现与结果分析

### 1. 实验 2-1 & 2-2：本地工具保护机制（无需 API Key）

- **实验 2-1（参数校验与版本冲突）**：
  - 故意传入数值正文 → 被 Schema 格式校验直接拒绝（第 1 次预期失败）。
  - 模拟另一方更新返程要求后，携带旧版本哈希提交 → 参数虽合法，但被版本校验拦截（第 2 次预期失败）。
  - 重新 `read_plan` 获取最新版本、合并修改后再次 `save_plan` → 保存成功并保留返程要求。
- **实验 2-2（未知结果与回读恢复）**：
  - 首次 `save_plan` 实际已写入文件，但人为模拟响应丢失导致返回失败；
  - 按原参数盲目重试触发版本冲突；
  - 改用 `read_plan` 回读磁盘后确认目标内容已落盘，避免重复覆盖。

![实验 2-1 与 2-2 运行截图](../images/chapter02/exp2-1_2-2.png)

---

### 2. 旅行助手主程序基础版（`travel_assistant/run.py`）

运行默认杭州两日游任务，助手自动完成了：读取 `documents/A.md` 与 `B.md` → 发起 4 轮 Tavily 联网检索（达到 `max_searches = 4` 上限后停止）→ 对未查到的住宿价格、运河等项目诚实标注“估算/待确认”而非编造来源 → 将方案写入 `itinerary.md` 并回读核对。

![主程序基础版运行截图](../images/chapter02/main_run.png)

---

### 3. 实验 2-3：通过高德 MCP 查询真实步行路线

- 先执行 `run_experiment.py --check` 验证高德 MCP 连通性，成功发现 4 个地图工具：`maps_text_search`、`maps_search_detail`、`maps_direction_walking`、`maps_geo`。
- 正式运行共 6 轮模型调用（总计 `50,338` tokens），完整执行：
  `read_plan` → 3 次 `maps_text_search` → 3 次 `maps_search_detail` → 2 次 `maps_direction_walking` → `save_plan` → `read_plan`。
- 准确确认杭州“龙翔桥(地铁站) → 断桥残雪 → 平湖秋月”三个真实 POI 及两段步行路线，并保存回读至 `itinerary.md`。

![实验 2-3 高德 MCP 运行截图](../images/chapter02/exp2-3_mcp.png)

---

### 4. 实验 2-4：无 Skill vs 提供 Skill 对照

同一路线任务在相同地图工具下跑两组对照，唯一变量是是否启用 `travel-plan` 步行检查 Skill：

| 对照组 | 模型轮次 | Prompt Tokens | Completion Tokens | Total Tokens | 行为观察 |
| --- | :---: | :---: | :---: | :---: | --- |
| 组 1：无 Skill | 6 | 40,836 | 4,123 | 44,959 | 完成地点查询与行程保存，未按 3,000 米上限做显式核验 |
| 组 2：有 Skill | 7 | 51,872 | 4,784 | 56,656 | 首轮主动调用 `load_skill`，并真正采纳规则给出核验结论：“三站全程 2662 米，未超 3000 米上限，无需删站” |

**核心体会**：需要区分 Skill 的**“加载”**与**“采纳”**——调用 `load_skill` 成功只说明模型读到了文档，是否真正按规则检查步行上限并在超限时重查，必须看最终的查询轨迹和落盘内容。

![实验 2-4 Skill 对照运行截图](../images/chapter02/exp2-4_skill.png)

---

### 5. 实验 2-5：全量工具定义 vs 按需工具发现对照

同一地图任务对比“初始全量传入工具定义”与“初始仅提供目录 + `discover_tools` 按需加载”：

| 对照组 | 模型轮次 | Prompt Tokens | Completion Tokens | Total Tokens | 行为观察 |
| --- | :---: | :---: | :---: | :---: | --- |
| 组 1：全量工具定义 | 6 | 41,711 | 3,654 | 45,365 | 直接调用 `load_skill`、`read_plan` 与地图工具，流程顺畅 |
| 组 2：按需工具发现 | 9 | 53,335 | 5,464 | 58,799 | 首次 `discover_tools` 失败后自我纠错，连续 2 次 `discover_tools` 加载齐工具并完成任务 |

**核心体会**：在当前工具总数较少的情况下，按需发现虽然缩短了首轮工具定义长度，但额外增加的 3 轮发现与纠错交互反而让总 Token 上升了约 **29.6%**（`58,799` vs `45,365`）。这直观印证了工程上的权衡：**按需工具发现更适合工具数量庞大、全量注入上下文开销过高的场景**，而不是在任何规模下都默认更省。

![实验 2-5 按需工具发现运行截图](../images/chapter02/exp2-5_discovery.png)

---

## 四、总结与收获

1. **智能体的可靠性主要靠 Harness，而不是只靠提示词**：参数 Schema 校验、文件版本哈希防覆盖、未知结果先回读再决策、以及搜索/调用预算控制，共同构成了可落地的执行护栏。
2. **协议、知识与发现机制应该解耦**：MCP 管外部工具接入，Skill 管按需加载的方法论，Discovery 管工具定义的上下文可见性，三者共用一条行动循环，组合灵活且易于排查。
3. **工程设计看实测数据**：通过 2-4 与 2-5 的量化对照，亲眼看到了 Skill 的采纳效果以及小规模工具集下按需发现的额外轮次成本，比只看概念理解深刻得多。
