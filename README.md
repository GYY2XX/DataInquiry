# DataInquiry · 智能问数平台

面向互联网运营场景的自然语言数据分析项目。用户通过对话查询运营指标，系统完成上下文补全、Schema 检索、SQL 生成与只读执行，并返回表格、图表和分析报告。当前示例聚焦短视频用户增长、渠道投放与内容运营。

## 技术栈

Python 3.11、FastAPI、LangGraph、MCP、DuckDB、SQLGlot；前端使用 Vue 3、TypeScript 和 Vite。

## 核心能力

- **上下文聚合与动态路由**：结合会话上下文识别意图，将请求分流至数据库查询或分析问答。
- **字段级 Schema 检索**：关键词与向量混合召回，结合 RRF、Rerank 和表关系图筛选候选字段。
- **人机协同澄清**：通过 LangGraph 工作流处理歧义，补充信息后继续查询。
- **Skill 与工具编排**：按任务加载问数/问答 Skill，通过 MCP 调用数据库、时间及结果展示工具。
- **权限与只读校验**：在数据访问与 SQL 执行环节进行权限控制。
- **长短期记忆**：滑动窗口、增量摘要与用户主动保存的信息共同支持连续分析。
- **结果展示**：支持查询表格、可视化图表与报告导出。

## 本地运行

准备 Python 3.11、Node.js 20.19+，以及兼容的模型、Embedding、Rerank 服务。在项目根目录打开 PowerShell：

```powershell
cd backend
py -3.11 -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
Copy-Item .env.example .env
```

编辑 `backend/.env`，填写自己的 `LLM_API_KEY`，并核实服务地址及模型名称。

```powershell
.\.venv\Scripts\python.exe run.py
```

另开终端，在项目根目录执行：

```powershell
cd frontend
npm install
npm run dev
```

前端地址：<http://127.0.0.1:5173>；API 文档：<http://127.0.0.1:8000/docs>。Linux/macOS 可使用 `python3.11 -m venv .venv`、`cp .env.example .env` 和 `.venv/bin/python` 完成对应操作。

内置演示账户：`admin/admin123`、`growth/growth123`、`channel/channel123`、`content/content123`。

## 评测与验证

430 条问数用例的评测结果：

| 指标 | 结果 |
| --- | --- |
| 字段级 Schema 召回率 | 95.26% |
| 字段级 Schema 准确率 | 19.44% |
| SQL 执行成功率 | 99.30% |
| 查询结果正确率 | 82.56% |

详细结果见[评测报告](backend/evaluation/results/benchmark_live_all_curated.md)，评测方法见[评测说明](backend/evaluation/README.md)。

在 backend 目录运行：

```powershell
.\.venv\Scripts\python.exe -m unittest discover -s tests -p "test_*.py"
.\.venv\Scripts\python.exe scripts/validate_short_video_ops.py
```
