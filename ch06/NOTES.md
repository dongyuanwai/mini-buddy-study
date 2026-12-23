# 第 6 章知识点总结

## 1. 什么时候需要自己造工具

内置工具只懂通用操作（读、写、改、搜、跑命令），不懂业务：查内部订单、按公司规则算报价、调内部接口，这些框架不会给。

判断标准不是「能不能做到」，而是「要不要重复做」：

- 只做一次、只读、几分钟跑完的 → 让模型现写脚本，跑完就扔。
- 要反复用、要给别人用、要审计的 → 做成工具。

做成工具换来两样东西：

- **一份标准实现**：参数定义在 schema 里，模型填错类型、漏传必填项，框架在执行前就拦下来并说清错在哪；写成脚本就得每份自己校验。
- **一套配套能力**：进度流、结果截断、并发标记、调用日志、权限判定，都是框架围着「工具」这个抽象做的，写脚本等于每次重做一遍。

## 2. 两种写法怎么选

| | `FunctionTool` | 继承 `ToolBase` |
|---|---|---|
| 代码量 | 一个函数 | 一个类，实现 `check_permissions` 和 `call` |
| 参数定义 | 从类型注解和 docstring 自动推导 | 自己写，通常用 Pydantic 生成 |
| 返回值 | 字符串 | `ToolChunk`，可以分多块 |
| 只读标记 | 构造时传 `is_read_only` | 在 `__init__` 里赋值 |
| 权限逻辑 | 默认要用户确认，可传 `permission` 覆盖 | 自己实现 `check_permissions` |
| 适合 | 纯计算、查表、调接口 | 耗时长、要报进度、要精细控制权限 |

三个问题定取舍：会不会跑超过两秒？会不会产生副作用？要不要向用户报进度？有一个「是」就用 `ToolBase`，三个都「否」用 `FunctionTool`。

## 3. 写法一：一个函数就是一个工具

函数名 → `name`，docstring → `description`，类型注解 → 参数类型，`Args:` → 参数描述，有默认值的参数不进 `required`。

挂上去一行：

```python
Toolkit(tools=[FunctionTool(word_frequency, is_read_only=True)])
```

`is_read_only=True` 必须写：函数工具的权限默认要用户确认，纯统计的函数每调一次弹一次确认框没法用。注意它是**声明**，框架不校验——标错了不报错，只会静默放行。

## 4. 写法二：继承 `ToolBase`

**4.1 参数用 Pydantic 定义**

```python
class ReportInput(BaseModel):
    """生成报告的参数。"""
    topic: str = Field(description="报告主题，例如「本周工作」")
    sections: list[str] = Field(default_factory=list, description="……")
    style: str = Field(default="markdown", description="可选 markdown 或 plain")
```

`ReportInput.model_json_schema()` 直接变成工具的 `input_schema`。schema 里没有一行手写：`type` 来自注解，`description` 来自 `Field`，最外层的描述来自类的 docstring。

- `default_factory=list` 的默认值不进 schema（JSON 里表达不了「每次现算一个空列表」）；固定值 `default="markdown"` 会进。
- 漏传必填项，在工具执行前就被校验拦下，报错带字段名和传入值——模型能据此改参数重试。这是脚本给不了的。
- 参数描述要写到点上：写「报告主题」模型只能猜，写「报告主题，例如『本周工作』」它就知道往哪个方向填；日期写格式、枚举写取值范围。

**4.2 `__init__` 五行，一行都不能省**

| 属性 | 作用 | 漏了会怎样 |
|---|---|---|
| `name` | 模型调用时用的名字 | 装配时报错 |
| `description` | 模型判断「什么时候用它」的全部依据 | 装配时报错 |
| `input_schema` | 参数定义 | 装配时报错 |
| `is_read_only` | 决定要不要走权限判定 | 装配过，权限判定时报错 |
| `is_concurrency_safe` | 允许被同时调用 | 装配过，第一次调用才报错 |

`description` 要写三句不同的信息：做什么；什么时候用；边界。最后一句最容易漏也最容易出事——不写「只生成骨架，不写文件」，模型会以为文件已经写好了，回头告诉用户「已保存」。

工具内部抛错也一样：`raise ValueError("文件不存在")` 模型无从下手；写成「文件不存在：docs/README.md，可用 Glob 查找目录」，它就知道下一步。错误信息是写给模型看的。

`check_permissions` 必须实现（抽象方法，不实现连实例化都过不去），返回 `ALLOW` / `ASK` / `DENY` 之一。

**4.3 `call` 可以边跑边报进度**

`call` 是 `async` 生成器，`yield` 多个 `ToolChunk`：

| 字段 | 作用 |
|---|---|
| `content` | 内容块列表（文本或图片） |
| `state` | `running` / `success` / `error`（另有 `interrupted` / `denied`） |
| `is_last` | 是不是最后一块 |

中间那块 `state="running"`、`is_last=False` 表示「已经开始了，结果还没到」，界面可以先显示这句话。耗时的工具值得拆成两块，用户看到「正在生成 2 个章节…」，而不是干等转圈。

## 5. 挂到 Agent、看重放

`Toolkit(tools=[FunctionTool(...), ReportBuilder()])`，函数和类一样对待，装配就这一步。

`agent.state.context` 里按顺序记着这一轮的每个块，读它就能回放：`-> build_report {...}` 是模型递的单，`<- [success] ...` 是工具回的结果。没有这段回放，只看到模型吐出一段提纲，分不清是它自己编的还是我的代码生成的。

我实测的回放：

```
-> build_report {"topic": "本周工作", "sections": ["进展", "问题", "下周计划"]}
<- [success] 正在生成 3 个章节…# 本周工作  ## 1. 进展  ## 2. 问题  ## 3. 下周计划
```

想验证默认值的作用：把 `style` 的默认值改成 `"plain"` 再跑，输出就从 `## 1. 进展` 变成 `1. 进展`——提示词一个字没改，行为变了。

## 6. 先单独跑通，再交给模型

`tool_demo.py` 不经过模型直接调工具：打印基本信息、问一句权限、逐块看返回。反过来的代价是：工具自己有 bug 却去调模型，会在「模型为什么调不明白」和「工具为什么返回错」之间兜圈子。工具能脱离模型单独跑，是它最大的好处之一。

## 7. 四个容易踩的地方

1. **`check_permissions` 参数不能写成 `**kwargs`**：框架按位置传 `(tool_input, context)`，写成关键词参数接不住，报 `takes 1 positional argument but 3 were given`。最省事是 `*_args, **_kwargs`；要按参数判断就写 `tool_input, context`。
2. **`is_read_only` 是运行时行为**：`True` 时权限引擎走快速通道直接 `ALLOW`，`check_permissions` 根本不会被调用。它决定的不是「判定结果」，是「要不要判定」。要弹确认的工具必须把它设成 `False`，否则 `ASK` 永远发不出去。deny 规则排在快速通道前面，所以写死的 deny 仍拦得住只读工具。
3. **`call` 必须写 `async`**：写成普通函数返回生成器，框架 `await` 它时报 `object generator can't be used in 'await' expression`。
4. **忘写 `super().__init__()`**：不会当场报错，但 `ToolBase.__init__` 负责初始化中间件链，跳过它以后挂日志、超时、审计全部静默失效。

## 8. 我问到、学到的语法

- **`class Xxx(BaseModel):`**：定义一个类，括号里是父类。类里写的变量叫字段，写的方法叫方法。
- **`def __init__(self):`**：构造函数，创建对象时自动执行，用来给属性赋值；`super().__init__()` 先让父类把自己初始化好。
- **`self`**：指「这个对象自己」。`self.name = ...` 给这个对象挂属性；方法里的 `self.xxx` 取回它。
- **继承**：`class ReportBuilder(ToolBase):` 表示它拥有 `ToolBase` 的全部能力，只需要把没实现的方法补上（这里补 `check_permissions` 和 `call`）。
- **`yield`**：函数里出现 `yield`，它就不是返回一个值，而是「吐出一块、暂停、等下一次再继续」的生成器；配 `async def` 就是异步生成器。
- **`*_args, **_kwargs`**：把传进来的位置参数和关键字参数全收下，不管调用方给几个。
- **`isinstance(block, str)`**：判断一个东西是不是某类。
- **`getattr(对象, "属性", 默认值)`**：取属性，没有就给默认值。
