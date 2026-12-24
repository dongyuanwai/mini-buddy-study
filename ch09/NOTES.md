# 第 9 章知识点总结

## 1. 问题：记忆存在哪儿

模型本身无状态，不记得上一轮说过什么；「它记得」是框架每次请求前把整段历史重新拼进 prompt。

所以有状态的不是 `Agent`，是 `AgentState`：`Agent` 是个壳，配置加一个指向 state 的引用。传进去哪份 state，它就接着哪段对话聊；换一份就是另一个会话，同一个进程里几份 state 并排跑互不打扰。

这一章只做一件事：**把 state 写成文件，下次启动再读回来。**

## 2. 存：一个文件

`AgentState` 是 pydantic 模型，自带序列化：

```python
state.model_dump_json(indent=2)                 # → JSON 字符串
AgentState.model_validate_json(f.read())        # → 对象
```

一个教学版存储层 `JsonStateStore`，两个方法 `save` / `load`，路径三层：

```
.sessions/<user_id>/<agent_id>/<session_id>.json
```

三层对应三个问题：谁在聊、跟哪个智能体聊、聊的哪一段。`session_id` 由 `AgentState` 自己造（32 个十六进制字符），也可创建时指定。

对话、任务（`TaskCreate` 那套清单）、权限规则全装在这一个文件里；`probe_state.py` 存一条消息加两条任务，落地约 1.8 KB。另写一个 `.meta.json`（标题、更新时间、消息数、任务数、摘要长度）给会话列表用，不必为列表把整份 JSON 翻一遍；删会话时两个文件一起删。

换 Redis 或数据库也行：上层只用 `save` / `load` 两个方法。

## 3. 取：启动时接回去

```python
state = store.load(USER_ID, AGENT_ID, session_id)   # 没有就返回 None
agent = await build_agent(workspace, state)         # 把 state 递给 Agent
```

`state=None` 就是新会话；读到了就接着聊。`Agent(..., state=state)` 那一行决定一切。

**每轮存一次，别等退出。**「退出时存」不可靠：进程可能被 kill、异常直接终止，都轮不到收尾代码。哪里状态变了就在哪里落盘，最坏只丢最后一轮。代价是每次重写整份文件，会话长了再换增量写或数据库。

## 4. 读回来要清三个字段

```python
state.reply_context.structured_schema = None
state.reply_context.structured_output = None
state.reply_context.cur_iter = 0
```

序列化本身无损，但「上一轮是对的」不等于「这一轮也是对的」：

- `structured_schema` 留着：恢复后问一句「今天几号」，模型也会被逼着按旧格式交 JSON。
- `structured_output` 留着：模型会以为这次的结果已经交过了。
- `cur_iter` 留着：被强杀时它会停在非零值，Agent 以为这一轮还没结束，轮次开始时该做的检查（注入时间、刷新工具状态）整个跳过，而且不报错。

工具状态 `tool_context` 反过来要原样留着：哪些工具激活、哪些分组开着是会话的一部分，清掉之后模型拿到的是陌生的工具集。

## 5. 我跑出来的结果

`probe_state.py`（只碰 `AgentState`，不需要 key）：

```
state a：1 条消息　state b：0 条消息　往 a 塞了一句话，b 里照样是 0 条
mu/buddy/<session>.json 1794 B / .meta.json 229 B
del 掉再从文件读回：消息 1 条，任务 ['写进度', '写问题']，session_id 相同
存盘时 structured_schema 有值 cur_iter=3；读回后两者被清、activated_groups 保留
```

`main.py` 两轮对话（记住周报分三段 → 建三条任务），每轮结束 `store.save(...)`；并打印会话列表（消息 4、任务 3）。再带同一个 session_id 启动，打印：

```
恢复会话 95d415ed…：历史消息 4 条　任务 3 条
```

恢复后模型说「这条偏好已经在记忆文件中，无需重复写入」，没有把三条任务再建一遍——任务清单也跟着会话活下来了。
