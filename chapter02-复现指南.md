# 《从零开始设计智能体》第 2 章（工具与执行）复现指南

本目录已从 [datawhalechina/how-agentic](https://github.com/datawhalechina/how-agentic) 的 `code/chapter02` 完整拉取第 2 章代码至 `E:\agent-start\chapter02`。

第 2 章代码**完全独立**，不依赖第 1 章或原仓库的其他目录，包含 **1 个旅行助手主程序** 和 **5 个对照实验**。

---

## 一、目录结构一览

```text
E:\agent-start\chapter02\
├── travel_assistant\          # 主程序：旅行助手 Harness（共用一套虚拟环境）
│   ├── loop.py                # 行动主循环（调用模型 → 执行工具 → 回传结果）
│   ├── registry.py            # 工具登记表与 JSON Schema 参数校验
│   ├── plan_tools.py          # 行程文件读写与 SHA-256 版本防覆盖
│   ├── harness.py             # 组装模型、工具、预算与插件
│   ├── model_client.py        # OpenAI 兼容 Chat Completions 客户端
│   ├── travel_tools.py        # 本地资料读取与 Tavily 网页搜索
│   ├── run.py                 # 命令行启动入口
│   ├── config.toml            # 默认任务、调用预算与插件开关
│   ├── .env.example           # 环境变量配置模板
│   ├── documents\             # A.md（旅行偏好）与 B.md（行程约束）
│   └── plugins\               # 可选插件：MCP、高德地图、Skill、工具发现
├── 2-1_validation_update\     # 实验 2-1：参数格式校验 vs 文件版本冲突（无需 API Key）
├── 2-2_result_recovery\       # 实验 2-2：保存反馈丢失与回读恢复（无需 API Key）
├── 2-3_mcp_connection\        # 实验 2-3：通过高德 MCP 查询真实步行路线
├── 2-4_skill_adoption\        # 实验 2-4：无 Skill vs 提供 Skill 的行程检查对照
└── 2-5_tool_visibility\       # 实验 2-5：全量工具定义 vs 按需工具发现对照
```

---

## 二、环境准备（Windows PowerShell）

主程序与 5 个实验**共用 `chapter02\travel_assistant\` 下的同一套依赖环境**，只需同步一次。

> 本机已安装 `uv`（检测到 `0.13.10`）和 `Python 3.12.10`。项目要求 `Python >=3.12,<3.14`（`.python-version` 为 `3.13`），执行 `uv sync` 时 `uv` 会自动准备对应 Python 并在本地创建 `.venv`。

### 方式 A：使用 `uv`（推荐）

在 PowerShell 中进入 `travel_assistant` 目录并同步包含 MCP 在内的完整锁定依赖：

```powershell
cd E:\agent-start\chapter02\travel_assistant
uv sync --locked --extra mcp
```

- 如果只跑前两个本地实验或不使用 MCP，也可以先只装基础依赖：`uv sync --locked`。
- 如果希望直接使用本机已有的 Python 3.12 而不下载 3.13，可在 `uv sync` 或 `uv run` 时加上 `--python 3.12`。

### 方式 B：使用 `pip`（备选）

```powershell
cd E:\agent-start\chapter02\travel_assistant
python -m venv .venv
.\.venv\Scripts\Activate.ps1
# 完整依赖（含 MCP）
pip install -r requirements-mcp-lock.txt
# 或仅基础版：pip install -r requirements-lock.txt
```

---

## 三、按需配置 `.env`

不同实验对 API Key 的依赖如下：

| 范围 | 是否需要大模型 Key | 是否需要 Tavily Key | 是否需要高德 Key |
| --- | :---: | :---: | :---: |
| 实验 2-1、实验 2-2 | 不需要 | 不需要 | 不需要 |
| 主程序基础版（`run.py`） | **需要** | 可选（不填则跳过联网搜索） | 不需要 |
| 实验 2-3、2-4、2-5 及 `--maps` | **需要** | 不需要 | **需要** |

### 配置步骤

1. 在 PowerShell 中复制模板生成 `.env`：

```powershell
Copy-Item E:\agent-start\chapter02\travel_assistant\.env.example E:\agent-start\chapter02\travel_assistant\.env
```

2. 编辑 `E:\agent-start\chapter02\travel_assistant\.env`，填入你使用的凭据：

```dotenv
# 任何兼容 OpenAI Chat Completions 且支持 Function Calling / Tool Use 的模型接口
BOOK_BASE_URL=https://你的模型服务地址/v1
BOOK_MODEL=你的模型ID
BOOK_API_KEY=你的模型API密钥

# 可选：用于主程序默认任务的网页搜索（https://tavily.com/）
TAVILY_API_KEY=

# 用于实验 2-3 ~ 2-5 和 --maps：高德开放平台申请的【Web 服务】类型 Key
AMAP_API_KEY=
```

> **高德 Key 申请要点**（详见 `chapter02\travel_assistant\地图服务配置.md`）：
> 登录 [高德开放平台控制台](https://console.amap.com/) → 应用管理 → 新建应用 → 添加 Key → 服务平台必须选择 **Web 服务**。

---

## 四、推荐复现路线

### 阶段 1：零成本跑通本地工具机制实验（无需任何 API Key）

#### 1. 实验 2-1：参数检查与版本冲突

```powershell
cd E:\agent-start\chapter02\2-1_validation_update
uv run --locked --project ../travel_assistant python run_experiment.py
```

- **观察重点**：打开终端提示生成的 `experience.html` 和 `itinerary.md`，对比三步流程：
  1. 传入非法参数类型（数值代替字符串）→ 在 Schema 校验阶段直接拦截。
  2. 携带过期版本哈希覆盖写入 → 参数合法但被版本核对拒绝。
  3. 重新读取最新内容、合并修改后再次提交 → 写入成功。

#### 2. 实验 2-2：未知结果与回读恢复

```powershell
cd E:\agent-start\chapter02\2-2_result_recovery
uv run --locked --project ../travel_assistant python run_experiment.py
```

- **观察重点**：打开 `experience.html`，观察“文件已真实落盘，但人为模拟响应丢失”时：
  1. 首次调用返回失败；
  2. 按原参数盲目重试触发版本冲突；
  3. 先调用 `read_plan` 回读磁盘真实状态，再决定下一步。

---

### 阶段 2：运行旅行助手主程序（需配置模型 Key）

进入 `E:\agent-start\chapter02\travel_assistant`：

```powershell
cd E:\agent-start\chapter02\travel_assistant

# 1. 基础版：读取本地 A.md / B.md，保存行程并回读
uv run --locked python run.py

# 2. 组合本地资料 MCP 服务 + 行程指南 Skill
uv run --locked --extra mcp python run.py --mcp --skill

# 3. 加入按需工具发现（初始只给工具目录，模型选定后再加载完整 Schema）
uv run --locked --extra mcp python run.py --mcp --skill --discovery

# 4. 接入高德地图 MCP 查询真实步行路线（需配置 AMAP_API_KEY）
uv run --locked --extra mcp python run.py --maps --skill --task "从杭州龙翔桥去断桥，查询步行距离，保存行程并回读"
```

每次运行会在 `runs\` 下创建独立时间戳子目录，包含三份产物：
- `itinerary.md`：实际落盘的行程文件；
- `answer.md`：模型最终文字回复；
- `messages.json`：完整多轮对话与工具调用轨迹（排查问题首选）。

---

### 阶段 3：MCP、Skill 与工具发现对照实验（需模型 Key + 高德 Key）

#### 1. 先做高德 MCP 连通性自检（不消耗模型 Token）

```powershell
cd E:\agent-start\chapter02\2-3_mcp_connection
uv run --locked --project ../travel_assistant --extra mcp python run_experiment.py --check
```

确认返回“杭州龙翔桥”的真实地点信息后再跑完整实验。

#### 2. 实验 2-3：通过 MCP 查询真实路线

```powershell
cd E:\agent-start\chapter02\2-3_mcp_connection
uv run --locked --project ../travel_assistant --extra mcp python run_experiment.py
```

#### 3. 实验 2-4：用 Skill 检查步行行程（无 Skill vs 有 Skill 对照）

```powershell
cd E:\agent-start\chapter02\2-4_skill_adoption
uv run --locked --project ../travel_assistant --extra mcp python run_experiment.py
```

- **观察重点**：打开 `experience.html` 对比两组结果，区分模型“调用了 `load_skill`（加载）”与“真正按规则核对 3 公里步行上限并调整路线（采用）”。

#### 4. 实验 2-5：工具目录的全量提供 vs 按需发现

```powershell
cd E:\agent-start\chapter02\2-5_tool_visibility
uv run --locked --project ../travel_assistant --extra mcp python run_experiment.py
```

- **观察重点**：在 `experience.html` 中对比两组的行程质量、工具发现轮次与整体调用开销。

---

## 五、推荐代码阅读顺序

复现跑通后，建议按以下顺序精读源码，把“执行机制”串成一条线：

1. `travel_assistant/registry.py` → 看 `ToolRegistry.add`、`definitions`、`execute`（工具注册与参数校验）
2. `travel_assistant/plan_tools.py` → 看 `read_plan`、`save_plan`（SHA-256 版本核对与原子替换）
3. `travel_assistant/loop.py` → 看行动主循环如何串联模型与工具
4. `travel_assistant/harness.py` → 看 `create_registry`、`assemble`、`run_agent` 如何插拔 MCP / Skill / Discovery
5. `travel_assistant/plugins/` → 分别看 `maps.py`、`skill.py`、`discovery.py` 的解耦实现

---

## 六、常见问题排查

- **提示缺少 API Key**：确认文件名是 `.env`（Windows 资源管理器隐藏扩展名时容易误建成 `.env.txt`），且放在 `chapter02\travel_assistant\.env`。
- **高德认证失败**：检查高德控制台申请的是否为 **Web 服务** Key（不是 Web 端 JS API 或 Android/iOS Key）。
- **版本库安全**：`travel_assistant\.gitignore` 已忽略 `.env`、`runs/` 和 `.venv/`，提交代码到 git 前仍建议用 `git status` 确认未包含真实密钥。
