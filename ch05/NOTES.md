# 第 5 章知识点总结

## 1. 工作区是什么

`Workspace` 在 AgentScope 里不是「一个文件夹」，而是 Agent 的**运行环境**。它提供四样东西：

| 提供什么 | 落点 | 作用 |
|---|---|---|
| 工具 | `Toolkit` | 按平台给一套读写搜跑的工具，都绑在同一个后端上 |
| 技能 | `skills/` | 放 Markdown 指令集，按需查阅 |
| 卸载 | `sessions/` / `data/` | 上下文装不下的原文和多媒体落到这里，需要时再翻 |
| 环境说明 | `get_instructions()` | 自动生成，约 3000 字符，要手动拼进 `system_prompt` |

工具不再由我手写：`Read()`、`Write()`、`Bash()` 都由工作区按当前平台自动提供，`Bash` 的工作目录锚在 `workdir`。后端是「我家这块盘」还是「容器里的盘」，取决于选哪种工作区——七种后端一套接口，换后端不改 Agent 代码。

## 2. 用起来

```python
async with LocalWorkspace(workdir="./sandbox") as workspace:
    tools = await workspace.list_tools()
    instructions = await workspace.get_instructions()

    agent = Agent(
        ...,
        system_prompt="你是谁……\n\n" + instructions,
        toolkit=Toolkit(tools=tools),
        offloader=workspace,
    )
```

四处关键点：

- `async with` 让工作区成为异步上下文管理器：进入时建 `skills/`，退出时只关连接，`workdir` 里的文件留在原地（文件是持久的；真正会删文件的是 `reset()`）。
- `list_tools()` 和 `get_instructions()` 都是**异步方法**，必须 `await`。
- `instructions` 必须手动拼进 `system_prompt`，`Agent` 不会自己去读。漏了这一步，模型不知道有 `data/`、`skills/` 这些目录，会在根目录乱建文件。
- `offloader=workspace` 是给上下文准备的泄洪口，对话长到装不下时才显效。

我实测的清单：macOS 上是 `Bash, Edit, Glob, Grep, Read, Write`（Windows 上 `Bash` 换成 `PowerShell`），环境说明 2935 字符，开头就写明了工作区的绝对路径。

## 3. 它能管住什么，管不住什么

`LocalWorkspace` 在系统层面**不做隔离**。它对边界只做一件事：给工具一个锚点——`Bash` 在 `workdir` 里启动，相对路径从这里算。所以模型敲 `ls`、`python fizz.py`，看见的确实是工作区里的东西，看着像笼子，但不结实。

| 想拦的 | 本地这层 | 真正靠什么 |
|---|---|---|
| 相对路径（`ls`、`python fizz.py`） | 天然落在工作区 | 锚点 |
| `Bash` 里的 `cd /`、`cat /etc/passwd` | 拦不住 | 容器 |
| `Read`/`Write` 传绝对路径 | 拦不住，工具照开 | 权限规则 |

还有一处容易混：权限系统认的「工作目录」是**进程当前目录加 `working_directories` 里登记过的路径**，不等于 `workdir`。`DEFAULT` 模式下写操作不分内外都要问；`ACCEPT_EDITS` 才会区别对待目录内外。

一句话：**锚点定起点，权限定要不要问一声；两样都拦不住硬闯的路径，真笼子只在容器里。**

上一章 `safe_path` 留下的两个 bug，这里解决了一半：工具不再手写，加约束只加在一处（第二个 bug 的根被拔掉）；`Bash` 那句 `cd /` 还是拦不住（第一个 bug 留给容器和审批）。

## 4. 先读后写

工作区里有一份 `config.yaml`，模型要「把数据库地址改成新地址」。没有这条规则，它可能直接 `Write` 一份全新的文件，里面只有数据库地址，其余配置全没了——它没看过原文，以为文件里只有地址。

有这条规则，`Write` 会失败，模型收到「文件已存在但未读取」，于是先 `Read`，看到全部配置，再用 `Edit` 做精确替换。

这把「模型必须有完整信息才能改动」写进了工具行为里。约束落在机制上，比落在提示词里可靠。

## 5. 三个常见错误

| 错误 | 表现 |
|---|---|
| 忘了 `await` | `'coroutine' object is not iterable`；`list_tools()`、`get_instructions()`、`get_tool_schemas()` 都是异步的 |
| 把工作区当成安全边界 | `Bash` 执行 `cat /Users/.../a.txt` 照样成功；`Read` 填绝对路径照开。隔离要换容器，拦截要等权限规则 |
| `workdir` 写死绝对路径 | 换台机器就废；用相对路径或从环境变量读 |

## 6. 我跑出来的结果

`sandbox/` 里原本有 `README.md` 和 `todo.txt`，问它「看一下有哪些文件，把 README 总结成三行，写进 summary.md」。它读文件、总结、写盘，退出后目录是：

```
sandbox/
  README.md
  summary.md     ← 模型创建的
  todo.txt
  skills/
    .seed/       ← 进入工作区时建的
```

`summary.md` 和 `skills/` 在 `async with` 退出后都还在：本地工作区是持久的，`close()` 只关连接。

## 7. 我问到、学到的语法

- **`with open(...) as f:`**：打开文件并把文件对象起名叫 `f`；离开缩进块时自动关闭文件，中途出错也会关。等价于「打开 → try 里用 → finally 里 close」。
- **`open(路径, "w", encoding="utf-8")`**：`"w"` 是写入模式，文件不存在就建、已存在就清空重写；`encoding="utf-8"` 指定编码，不写就跟系统默认走（Windows 上常是 GBK，中文会乱码）。
- **`os.path.join(WORKDIR, "README.md")`**：把目录和文件名拼成路径，分隔符按平台自动选（macOS 是 `/`，Windows 是 `\`）。
- **`f.write("文字")`**：把字符串写进文件；相邻的两个字符串会自动拼成一段；`"\n"` 表示换行。
- **`async with`**：和 `with` 同一个思路，只是对象要等（比如工作区要连后端），退出时同样自动收尾。
