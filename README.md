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
