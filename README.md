# ResearchFlow Agent：面向科研实验的多智能体自动化助手

这是一个可运行的原型项目，用于展示“科研实验自动化 Agent”的核心闭环：

> 需求理解 → 任务拆解 → 代码生成 → 命令规划 → 日志分析 → 报告整理 → 质量审核 / 人工复核

它适合用于：

- PyTorch / Python 实验代码生成；
- 训练命令与实验记录整理；
- 报错日志分析；
- 实验结果报告草稿生成；
- MiMo Orbit / Token 申请中的 Agent 工作流证明材料。

## 1. 项目结构

```text
researchflow-agent/
├── app/
│   ├── main.py              # FastAPI 入口
│   ├── orchestrator.py      # 多 Agent 编排器
│   ├── agents.py            # Planner/Code/Command/Log/Report/Review Agent
│   ├── llm.py               # 通用 LLM API 客户端
│   ├── prompts.py           # Agent 系统提示词
│   ├── tools.py             # 文件保存、代码提取、安全扫描、可选命令执行
│   ├── models.py            # Pydantic 数据结构
│   ├── storage.py           # 任务记录存储
│   └── config.py            # 环境变量配置
├── static/
│   └── index.html           # 简易 Web 页面
├── examples/
│   └── request.json         # 示例请求
├── requirements.txt
├── .env.example
└── README.md
```

## 2. 安装与运行

```bash
cd researchflow-agent
python -m venv .venv

# Windows
.venv\Scripts\activate

# Linux / macOS
source .venv/bin/activate

pip install -r requirements.txt
cp .env.example .env
uvicorn app.main:app --reload --host 0.0.0.0 --port 8000
```

然后打开：

```text
http://127.0.0.1:8000
```

API 文档：

```text
http://127.0.0.1:8000/docs
```

## 3. 默认 Mock 模式

`.env.example` 默认设置：

```bash
MOCK_LLM=true
```

这表示系统不会请求真实模型，也不会消耗 Token，只返回演示结果。这样你可以先跑通完整工作流。

## 4. 接入真实模型

如果你的模型平台兼容 Chat Completions 格式，可以在 `.env` 中配置：

```bash
LLM_API_BASE=https://api.deepseek.com/v1
LLM_API_KEY=你的真实 API Key
LLM_MODEL=deepseek-chat
MOCK_LLM=false
```

其他模型平台也可以填对应的兼容接口地址和模型名。

## 5. 命令执行安全说明

默认：

```bash
ALLOW_COMMAND_EXECUTION=false
```

系统只生成命令，不自动执行命令。即便开启，也只允许白名单前缀命令，并会拦截 `rm -rf`、`sudo`、`curl | bash` 等危险模式。

## 6. 示例请求

```bash
curl -X POST http://127.0.0.1:8000/api/run-sync \
  -H "Content-Type: application/json" \
  -d @examples/request.json
```

## 7. 用于申请材料时可以截图的内容

建议截图：

1. 首页工作流表单；
2. `/docs` 中的 API 接口；
3. 一次任务运行结果；
4. `workspace/runs/<task_id>/generated_experiment.py`；
5. `workspace/runs/<task_id>/report.md`；
6. 终端运行日志；
7. 如果接入真实模型，再补充 API Usage / Billing 截图。

