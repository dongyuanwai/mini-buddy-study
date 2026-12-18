# 第 2 章知识点总结

## 一句话

上一章的 `print` 把一整个回复对象压成了一句话。这一章把它拆开：一条消息里装什么（`Msg`）、一次回复里发生几件事（`Block`）、这些事怎么一步步流出来（`Event`）。前者决定数据怎么存，后者决定界面怎么写。

## 1. `Msg` 的结构

`Msg` 是 AgentScope 最基础的数据结构：我输入的一条是 `Msg`，一轮回复也是一条 `Msg`。`UserMsg` / `AssistantMsg` / `SystemMsg` 是工厂函数，只替我补好 `role`。

11 个字段，我现在只需要关心 3 个：

| 字段 | 类型 | 作用 | 谁填 | 哪章用上 |
|---|---|---|---|---|
| `name` | `str` | 发送方署名 | 我（必填） | — |
| `role` | `user` / `assistant` / `system` | 发送方身份 | 工厂函数 | — |
| `content` | `list[ContentBlock]` | 消息内容 | 我 | — |
| `metadata` | `dict` | 自定义键值对 | 我（偶尔） | — |
| `id` / `created_at` / `finished_at` | `str` | 标识与时间 | 框架 | — |
| `usage` | `Usage` | token 用量（仅 assistant） | 框架 | 第 13 章 |
| `finished_reason` | `ReplyFinishedReason \| None` | 结束原因 | 框架 | 第 12 章 |
| `structured_output` | `dict \| None` | 结构化结果 | 框架 | 第 8 章 |
| `error` | `ErrorInfo \| None` | 错误信息 | 框架 | 第 12 章 |

**`name` 和 `role` 的区别**

- `role` 决定这句话在对话里是什么身份：`system` 是设定、`user` 是请求、`assistant` 是模型自己的历史回答。
- `name` 只是署名。两条 `role` 都是 `user` 的消息，`name="user"` 和 `name="张三"` 在模型看来是两个不同的人在提问，两者都会进请求体。
- `name` 没有默认值，少填直接 `TypeError`。
- 三件事要记住：`role` 不用我填、也填不了（工厂函数的参数里没有它）；`name` 的字符集由服务商决定，`"张三"` 本地构造不报错，真发请求可能收到 400；手写 `AssistantMsg` 时 `name` 要和 `agent.name` 一致，否则多 agent、断点续写时消息归属会错。

## 2. `content` 为什么是列表

同一条回复在两个地方装的东西不一样：

```python
reply.content                    # 最后一次模型调用的产出，通常只有 [TextBlock(...)]
agent.state.context[-1].content  # 完整一轮：[HintBlock, ToolCallBlock, ToolResultBlock, TextBlock]
```

不是存不下，是存下来就分不清：正文要当正文显示、思考要折叠、工具调用要画成卡片，混成一个字符串就只能靠正则去猜。而且一次回复里往往有好几件事，顺序本身有意义：「看看 config.yaml 里数据库地址是多少」会依次发生 思考 → 工具调用 → 工具结果 → 文本回答。

六种块：

| 块类型 | 承载内容 | 谁产生 |
|---|---|---|
| `TextBlock` | 纯文本 | 模型 / 我 |
| `ThinkingBlock` | 推理过程 | 模型（开启思考时） |
| `ToolCallBlock` | 工具名、参数、执行状态 | 模型 |
| `ToolResultBlock` | 工具执行产出 | 框架 |
| `DataBlock` | 图片、音频、视频（base64 或 URL） | 模型 / 我 |
| `HintBlock` | 框架注入的提示（时间、任务数） | 框架 |

**一条界线**：模型只能写「申请单」（`ToolCallBlock`，协议里叫 `tool_calls`），说明想调用哪个工具、参数填什么；真正去读文件、跑命令是框架做的，框架写回「回执」（`ToolResultBlock`）。回执不会当场出现在模型眼前，要等下一轮请求随历史一起发过去，模型那时才读得到。

**一条消息不等于一次模型调用**：一轮里可能调模型多次。第一轮产出思考和工具调用，框架执行工具补上结果，再调一次模型才产出正文。所以 `MODEL_CALL_START` 一轮里可能出现多次。

我跑 `assemble_msg.py` 的结果：四个块按顺序排列，`get_text_content()` 只返回 `'数据库地址是 127.0.0.1:5432。'`，前三个块全部丢失。

## 3. `role` 不是标签，是对话里的身份

| `role` | 允许的块 |
|---|---|
| `user` | 只能 `TextBlock` + `DataBlock` |
| `system` | 只能 `TextBlock` |
| `assistant` | 全部类型 |

约束的根源不在框架，在模型的训练方式：对话模型用带角色标记的语料训出来，工具调用只出现在 `assistant` 轮，`user` 轮里只有文本和图片。模型没见过「用户发起工具调用」这种序列。下游 API 的 schema 只是把训练时的约定写成了校验规则，它拒绝的不是「不合逻辑」，而是「不在训练分布内」。

我跑 `role_rule.py` 的结果：给 `UserMsg` 塞 `ToolCallBlock`，构造阶段就报 `ValidationError`，文本是 `User message can only contain text blocks or data blocks.`，不用等到请求 API 收到 400。`Msg` 是 pydantic 模型，`ValidationError` 是 `ValueError` 的子类，`except ValueError` 也能接住；`str(exc)` 给完整报错，`exc.errors()` 给逐条错误。

发给 OpenAI 协议时，工具结果会变成第 4 种消息 `role="tool"`，第 4 章看到它。

## 4. `reply()` 与 `reply_stream()`

```python
reply = await agent.reply(msg)               # 只要结果
async for event in agent.reply_stream(msg):  # 边做边看
```

两者跑的是同一套逻辑。`reply_stream()` 把事件一条条交给我，`reply()` 不往外抛事件、等这一轮结束返回最后那条消息。

事件共 28 种，组织方式是「每个内容块都要经历 开始 → 增量 → 结束」：

| 分组 | 事件 |
|---|---|
| 一轮回复 | `REPLY_START` / `REPLY_END` |
| 调用模型 | `MODEL_CALL_START` / `MODEL_CALL_END`（一轮可能多次） |
| 文本 / 思考 / 数据 | `*_BLOCK_START` / `_DELTA` / `_END` |
| 框架提示 | `HINT_BLOCK` |
| 工具调用 | `TOOL_CALL_START` / `_DELTA` / `_END` |
| 工具结果 | `TOOL_RESULT_START` / `TOOL_RESULT_TEXT_DELTA` / `TOOL_RESULT_DATA_DELTA` / `_END` |
| 人机交互 | `REQUIRE_USER_CONFIRM` / `USER_CONFIRM_RESULT` / `USER_INTERRUPT` / `REQUIRE_EXTERNAL_EXECUTION` / `EXTERNAL_EXECUTION_RESULT` |
| 异常 | `EXCEED_MAX_ITERS` |
| 扩展 | `CUSTOM` |

要点：

- `event.type` 是枚举，`.value` 才是 `TEXT_BLOCK_DELTA` 这样的字符串。
- `delta` 是碎片，一个事件里只有几个字甚至一个标点，框架收到多少转发多少，打字机效果就是这么来的。
- `HINT_BLOCK` 是框架在第一次调模型前自己塞的提示（当前时间、时区），排在 `MODEL_CALL_START` 前面，不是模型说的话。
- 事件序列随模型、思考开关、有没有工具而变。别背序列，记原因。

我跑 `main.py` 的结果（deepseek-v4-1-flash-261214，共 18 个事件）：

```
REPLY_START → HINT_BLOCK → MODEL_CALL_START → TEXT_BLOCK_START
→ 11 个 TEXT_BLOCK_DELTA → TEXT_BLOCK_END → MODEL_CALL_END → REPLY_END
```

这次运行没有出现 `THINKING_BLOCK_*`：模型这一轮没有输出思考。是否出现取决于模型和思考开关，不能当成固定序列。`MODEL_CALL_END` 和 `REPLY_END` 都带 `finished_reason='completed'`。

## 5. `reply_id` 与 `block_id`

| id | 数量 | 作用 |
|---|---|---|
| `reply_id` | 一轮一个 | 区分「当前这轮」和「上一轮迟到的数据」 |
| `block_id` | 一块一个 | 把碎片归位到对应的块 |
| `tool_call_id` | 一次工具调用一个 | 调用与结果配对（第 3 章），在块里叫 `id` |

`REPLY_START` 没有 `block_id`，因为它不属于任何块。

**为什么必须按 `block_id` 归位**：流式传输不保证「一块发完再发下一块」，并行子任务、多个工具卡片、子 agent 的输出会让碎片交错到达。我跑 `event_ids.py` 的结果：

```
按到达顺序拼 → 文件A第一行；文件B第一行；文件A第二行；文件B第二行；   ← 两块混在一起
按 block_id 分桶 → block_AAAA -> 文件A第一行；文件A第二行；
                  block_BBBB -> 文件B第一行；文件B第二行；          ← 每块完整干净
```

交错时连 `START` / `END` 都靠不住，A 的 `END` 可能排在 B 的 `START` 之后。碎片自带的 `block_id` 是唯一可靠依据。上一轮迟到的碎片按 `reply_id` 对不上，直接丢弃。

这条规则要到第 11 章写前端才真正用上，我现在只记一句：**按 id 归位，不按到达顺序归位**。

## 6. 本章新增的 Python 语法

- **列表**：`[a, b, c]`，用方括号；`content=[...]` 传的就是列表。
- **元组**：`("delta", "tool_call_name")`，用圆括号，和列表类似但不可修改；`for field in (...)` 依次取出。
- **`getattr(对象, "字段", 默认值)`**：按名字取属性，取不到用默认值；`describe()` 靠它挨个试字段。
- **`enumerate`**：`for i, block in enumerate(msg.content)` 同时拿到序号和元素。
- **f-string 格式**：`{i:02d}` 补成两位，`{kind:<22}` 左对齐占 22 列，`{value!r}` 显示 `repr`（字符串带引号）。
- **`try/finally`**：`finally` 里的代码无论 `try` 成功还是出错都会执行，这里保证 `stream.aclose()` 一定被调用。
- **`async for`**：消费异步生成器的专用写法，`reply_stream()` 就是异步生成器。
- **类型注解 `dict[str, list[str]]`**：只说明键值类型，不影响运行。
- **`setdefault`**：`buckets.setdefault(id, []).append(x)`，键不存在就先放一个空列表再追加。
- **`Msg.model_fields`**：字段清单直接取自模型定义，遍历它不会漏字段。

## 7. 下一步

下一章给它工具。一旦有工具，它就会写申请单 `"我要调用 Read，参数是 file_path='a.txt'"`，框架去执行、把回执拼回历史，再让它接着推理。
