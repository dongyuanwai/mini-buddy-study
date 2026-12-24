# my-buddy 跟练仓库

跟随 Datawhale《mini-workbuddy》教程的练习代码。教程原文与参考代码在同级目录 `../mini-workbuddy/`（上游仓库，只读参考，不在其中修改）。

远程仓库：https://github.com/dongyuanwai/mini-buddy-study

## 环境

- Python 3.15.3（系统解释器，不使用虚拟环境）
- 依赖：`agentscope>=2.0,<3`、`python-dotenv`（见 `requirements.txt`）

## 使用

1. `cp .env.example .env`，填入 API Key、BASE_URL 与模型名（本机 `.env` 已配置为火山方舟 Coding Plan，模型 `deepseek-v4-1-flash-261214`）
2. 按章节在 `chXX/` 目录下练习：`python chXX/main.py`，输入 `/exit` 退出

## 文档

- `chNN/NOTES.md`：每章的知识点总结

## 进度

| 章节 | 状态 | 说明 |
|---|---|---|
| 第 1 章 我们究竟要造什么 | 已跑通 | `ch01/main.py` 与教程参考代码一致；对话记忆、`/exit` 退出已验证 |
| 第 2 章 读懂一次对话 | 已跑通 | `ch02/` 5 个文件与上游一致；4 个离线脚本与 `main.py` 事件流已验证 |
| 第 3 章 给它一双手 | 已跑通 | `ch03/` 3 个文件与上游一致；`schema_demo`、`list_tools` 离线可跑，`main.py` 三问全通，`Write` + `Bash` 两圈生成并执行 `fizz.py` |
| 第 4 章 解剖 ReAct 循环 | 已跑通 | `ch04/` 2 个文件与上游一致；`bare_loop.py` 两圈收尾，`main.py` 事件时间线完整（模型调用 2 次、工具调用 2 次） |
| 第 5 章 装进一个工作区 | 已跑通 | `ch05/main.py` 与上游一致；工作区提供 6 个工具、环境说明 2935 字符；模型读完 README 写出 `summary.md`，退出后文件仍在 |
| 第 6 章 工具不够用就自己造 | 已跑通 | `ch06/` 3 个文件与上游一致；`schema_demo`、`tool_demo` 离线可跑；`main.py` 中模型调用 `build_report`，回放可见调用与结果 |
| 第 7 章 别让它乱删东西 | 已跑通 | `ch07/` 2 个文件与上游一致；`probe_modes.py` 五种模式矩阵与 `immune` 拦截正确；`main.py` 在 DEFAULT 模式下逐次弹确认并生成 `notes.md` |
| 第 8 章 别乱猜，先问一句 | 已跑通 | `ch08/` 2 个文件与上游一致；`probe_ask.py` 两道关演示通过；`main.py` 用 `structured_schema` 拿回方案清单并走完选方案 + 确认 |
| 第 9 章 会话要活下去 | 已跑通 | `ch09/` 3 个文件与上游一致；`probe_state.py` 读写与字段清理通过；`main.py` 存盘生成 `.sessions/` 并验证带 session_id 可恢复历史与任务 |
