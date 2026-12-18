# 第 1 章知识点总结

## 一句话

Agent = 模型 + 循环 + 工具。第 1 章只接上「模型」，做出一个能多轮对话、但不会读文件也不会执行命令的 Buddy。

## 1. Agent 三要素

| 要素 | 作用 | 缺了会退化成 | 哪一章补上 |
|---|---|---|---|
| 模型 | 根据已有文本预测接下来的内容。是大脑，但不知道今天几号、不知道我电脑里有什么，也不记得上一轮说过什么 | if-else 写成的自动化脚本 | 第 1 章 |
| 循环 | 「观察 → 思考 → 行动 → 再观察」，这是 Agent 和聊天机器人的区别 | 一次性的 API 调用脚本 | 第 4 章 |
| 工具 | 读文件、执行命令、查数据库、发请求。模型自己做不到，要由框架去执行 | 只会聊天的机器人 | 第 3、6 章 |

和 ChatGPT 网页版的区别：网页版的能力是 OpenAI 在服务端固定实现的，内部转了几轮、怎么处理失败都看不到；自己做的 Agent 每一行都由我掌握，可以改掉任何一个环节。

**模型的三个事实**

- 模型只做一件事：根据已有的文本，预测接下来最可能出现的内容。
- 它像一位知识渊博、但被隔离在房间里的同事：理论物理、唐诗宋词、Python 语法随口能讲，但不知道今天星期几，不知道我电脑里的代码写了什么，也不记得上一轮自己说过什么。
- 模型不等于 Agent。模型是大脑，大脑本身不会行动；「知道现在的情况」和「动手做事」要靠循环与工具补上。

## 2. 接入模型

- 配置只有三个环境变量 `OPENAI_API_KEY`、`OPENAI_BASE_URL`、`OPENAI_MODEL`，全部从环境变量传，不写死在代码里。换模型属于改配置，不属于改代码。
- **AgentScope 必须用 2.x**。2.0 和 1.x 是两套完全不同的 API，网上大部分教程还停在 1.x（`ServiceToolkit`、`ReActAgent`），照抄会持续报错。
- 我用的是火山方舟 Coding Plan 端点 `https://ark.cn-beijing.volces.com/api/coding/v3`，模型 `deepseek-v4-1-flash-261214`。换模型只改 `.env`。
- 模型名不能猜，用 `curl $OPENAI_BASE_URL/models -H "Authorization: Bearer $OPENAI_API_KEY"` 查列表。

**我的环境**

- 系统 Python 3.15.3，用户 site-packages 里已有 `agentscope 2.0.13`、`python-dotenv 1.1.4`。
- 本机 Python 标准库 `ssl` 没有 CA 证书，`urllib` 直接请求 HTTPS 会报 `CERTIFICATE_VERIFY_FAILED`；agentscope 走 httpx，不受影响。
- 终端有 `127.0.0.1:7890` 代理，访问方舟正常。
- 两个模型都会先输出一段「思考」（接口字段 `reasoning_content`），思考也占 `max_tokens` 的额度。`max_tokens=20` 时，两个模型的思考都把额度用完，正文为空、`finish_reason=length`；给到 500 才出正文。我选 `deepseek-v4-1-flash-261214`，是因为同一个问题它思考更短（实测 12 个 token，GLM 是 78 个）。
- `max_tokens` 是这次请求最多生成多少 token（token 是文本的最小切分单位，中文大约一个字到一个词）。推理模型先「想」再「答」，想的部分也算在里面；额度太小，思考没写完就被截断，正文就是空的。

## 3. `main.py` 的五个部件

| 部件 | 作用 | 要点 |
|---|---|---|
| `load_dotenv(override=True)` + `os.getenv` | 把 `.env` 读进环境变量再取出来 | `override=True` 表示 `.env` 优先于系统里已有的同名变量 |
| `build_model()` | 造一个模型实例，后面每一章都复用 | 分两层：`OpenAICredential` 回答「是哪家服务」，`model` 回答「是这家的哪一个」。换模型名时凭证不动。这是配置的唯一出口 |
| `Agent(name, system_prompt, model)` | 智能体主体，维护对话历史、调用模型 | `name` 会出现在消息的 `name` 字段；`system_prompt` 是人设与行为约束，每轮请求都带上 |
| `UserMsg(name="user", content=text)` | 把一行文本包装成「用户说的话」 | 工厂函数，替我补好 `role` 等字段 |
| `await agent.reply(msg)` | 跑完整个「推理—行动」循环，返回最终消息 | 中间转了几轮、调了几个工具都被 `reply()` 消费掉，看不到。现在没有工具，只转一轮 |

**我一开始理解错的两个地方**

- `chat_loop` 里的 `while True` 不是框架要求的，也不是三要素里的那个「循环」。它只为了让我能连着问。框架的循环在 `reply()` 内部。
- `print(reply.get_text_content())` 打出 `None` 不是程序坏了。`get_text_content()` 把消息里所有 `TextBlock` 的文本拼起来，一个都没有时返回 `None`。这时看 `reply.finished_reason`：`completed`、`interrupted`、`exceed_max_iters`、`error`，第 12 章正式用。

**错误处理分两层**：每轮的 `try/except` 接住网络抖动、key 过期、额度用光，只影响这一轮；最外层 `except KeyboardInterrupt` 接住「模型正在输出时按 Ctrl+C」，`except Exception` 抓不到它。

## 4. 记忆在哪

对话有记忆，是因为历史存在 `Agent` 对象里，每次 `reply()` 都把之前几轮一起带进模型，所以第二句说「它」时它知道我在说谁。进程一退，记忆就没了。

## 5. 三个常见错误

| 报错 | 原因 | 怎么处理 |
|---|---|---|
| `RuntimeError: asyncio.run() cannot be called from a running event loop` | 在 Jupyter 里运行，Notebook 自己已有事件循环 | 改成 `await main()` |
| `openai.AuthenticationError: 401` | key 没生效：写错、为空，或 `.env` 没被读到 | 用 curl 发一次最小请求验证 key；404 或连接失败才是 `base_url` 的问题 |
| `NotFoundError: model not found` | `OPENAI_MODEL` 与 `OPENAI_BASE_URL` 不匹配 | 模型名必须与端点对应，框架不会替我推断 |

## 6. 本章代码用到的 Python 语法

教程默认读者会写 Python 函数与类、见过 `async/await`。我没有学过 Python，所以按 `main.py` 里出现的顺序，补上我要用到的语法。

**注释**：`#` 到行尾是注释，给人看，程序不执行。

**变量与赋值**：`名字 = 值`，不用声明类型。全大写的名字（`API_KEY`、`PROMPT`）是约定，表示运行中不修改的值。

**import**：借用别的代码。`import asyncio` 把整个模块拿进来，使用时写 `asyncio.run`；`from dotenv import load_dotenv` 只拿一个东西，之后直接写 `load_dotenv`。`asyncio`、`os` 是 Python 自带的标准库；`dotenv`、`agentscope` 是需要安装的第三方库。

**字符串**：引号包住的文本，单引号、双引号都可以。两个字符串相邻书写会自动拼成一段（`system_prompt` 就是这样分两行写的）。`f"… {表达式} …"` 是 f-string，大括号里的内容会被替换成实际值。`"\n"` 表示换行。`text.lower()` 转小写，`text.strip()` 去掉首尾空白；这种 `对象.动作()` 的写法叫「方法」。

**函数**：`def 名字(参数):` 定义函数，缩进的行是函数体。Python 用缩进划分代码块，没有大括号。`return` 把结果交出去。函数开头三个引号包住的说明叫 docstring。`-> OpenAIChatModel` 和 `agent: Agent` 是类型注解，只说明类型，删掉也能运行。

**三个引号**：`"""…"""` 包住的是一段可以换行的字符串，它是真实的值，程序能读到，不是注释。放在函数开头时叫 docstring，存在函数的 `__doc__` 属性里，可以用 `函数名.__doc__` 取出来；`main.py` 里没有任何代码去读它，所以这里只是给人和 AI 协作者看的。

**对象与关键字参数**：`名字(参数)` 创建对象或调用函数。`UserMsg(name="user", content=text)` 里的 `名字=值` 是关键字参数，顺序可以随意。

**`or` 运算**：`BASE_URL or None` 表示左边为真就用左边，否则用右边。空字符串、`0`、`None`、空集合都算假。

**条件与循环**：`if 条件:` 后缩进的代码在条件为真时执行；`not` 取反。`while True:` 无限重复缩进块，靠 `return` 退出；`continue` 跳过本轮剩下的代码，回到循环开头。`in` 判断是否在集合里，集合用花括号写成 `{"exit", "quit"}`。

**异常处理**：`try:` 里的代码出错时，程序不崩溃，跳到匹配的 `except`。`except (KeyboardInterrupt, EOFError):` 接住 Ctrl+C 和输入结束；`except Exception as exc:` 接住所有普通错误，并把错误对象命名为 `exc`，`type(exc).__name__` 是错误的类名，`exc` 是错误说明。

**async / await**：`async def` 定义异步函数；调用它得到的是一个需要等待的任务，要用 `await` 取结果，等待期间程序可以去处理别的事。这里等待的是网络请求。`await` 只能写在 `async def` 里面，所以 `main` 调用 `chat_loop` 时也写了 `await`。异步函数必须在事件循环里运行，`asyncio.run(main())` 就是启动事件循环并运行 `main()`。

**`if __name__ == "__main__":`**：直接运行这个文件时条件为真；被别的文件 import 时为假，避免 import 时自动开始对话。

**输入输出**：`input(PROMPT)` 显示提示符并等待用户输入一行，返回字符串；`print(...)` 输出一行。
