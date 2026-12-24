# 第 7 章知识点总结

## 1. 问题：谁来拦

上一章给工具写的 `check_permissions` 一律返回 `ALLOW`；为了让脚本跑通，还留了一行 `PermissionMode.BYPASS`，等于把闸机抬起来焊死。工作区也只给起点、不做隔离。

拦不住的原因在于，三个候选位置各缺一块：

| 想靠谁拦 | 为什么不行 |
|---|---|
| 工作区 | `rm -rf ./src` 就在工作区内，命令完全合法 |
| 工具自己 | 工具只知道要动什么，不知道此刻有没有人在屏幕前 |
| 一条写死的规则 | 规则能表达「这类动作怎么办」，表达不了「此刻该怎么办」 |

判定需要三样东西：改不改东西、改的是哪里、现在有没有人能点「允许」——这三样分散在工作区、工具、规则手里，所以判定得单独拎出来做，还得有一个能停下来等人的位置。

一句话机制：**工具执行前先判定，需要确认就暂停整轮，等答复再接着跑。**

## 2. 判定拆成两处：模式 + 规则

- **模式**（mode）：大前提，一次设好整轮生效，只有五个取值，管「现在整体该多严」。
- **规则**（rule）：具体例外，一条盯一类动作，「以后 `npm install` 都别问我了」。

判定时先看规则，规则里没写才轮到模式兜底。

五种模式（我跑 `probe_modes.py` 对照过）：

| 模式 | 只读 | 工作区内写 | 工作区外写 | 高危命令（`rm -rf /`） | 适用 |
|---|---|---|---|---|---|
| `DEFAULT` | 放行 | 询问 | 询问 | 询问，规则无法覆盖 | 日常交互 |
| `ACCEPT_EDITS` | 放行 | 放行 | 询问 | 询问，规则无法覆盖 | 我正盯着改代码 |
| `EXPLORE` | 放行 | 拒绝 | 拒绝 | 拒绝 | 只想让它读 |
| `BYPASS` | 放行 | 放行 | 放行 | 放行 | 一次性容器 / 沙箱 |
| `DONT_ASK` | 放行 | 放行 | 拒绝 | 拒绝 | 定时任务、后台跑 |

三条容易看错的：

- `DEFAULT` 下写工作区内**也要问**——工作区不是安全边界。
- 无人值守用 `DONT_ASK`，不是 `BYPASS`：前者把该问的变拒绝，后者变放行。
- `EXPLORE` 不查 allow 规则；`ls`、`cat`、`git status` 这类只读命令在任何模式下都直接放行。

## 3. 判定顺序：六级过滤

1. deny 规则命中 → 拒绝
2. ask 规则命中 → 询问
3. 只读工具 → 放行（快通道）
4. 工具自己的 `check_permissions()`
5. allow 规则命中 → 放行
6. 模式默认值

deny 第一、allow 第五，中间夹着工具自检。第 4 步的判定可以带 `bypass_immune` 标记（「不接受豁免」）：`Bash` 在五种情况打上它——命令里有 `$(...)` 动态展开、命中危险命令模式、`sed` 就地改敏感文件、目标在敏感目录、`rm` 指向系统关键路径。

所以给 `rm -rf` 写一条 allow 规则没用：`rm -rf /` 和 `rm -rf ./build` 照样 `ask`（按命令形态判定，不看目标目录）。能一键放行一切的安全机制等于没有安全机制。

deny 规则排在只读快通道前面，所以自己写死的 deny 也拦得住只读工具。

## 4. 人在回路：暂停与续跑

判定结果是「询问」时，框架往事件流里抛 `RequireUserConfirmEvent` 然后停住。停住不等于这一轮结束：上下文、已产生的工具调用、`reply_id` 都还活着。

代码就是一个 `break` 加一个 `while True`：

```python
while True:
    pending = None
    async for event in agent.reply_stream(inputs):
        if event.type == EventType.REQUIRE_USER_CONFIRM:
            pending = event
            break
        render(event)
    if pending is None:
        return
    results = [... ConfirmResult(confirmed=..., tool_call=..., rules=...) ...]
    inputs = UserConfirmResultEvent(reply_id=pending.reply_id, confirm_results=results)
```

四个对象各管一段：

| 对象 | 关键字段 | 谁产生 |
|---|---|---|
| `RequireUserConfirmEvent` | `reply_id`、`tool_calls` | 框架 |
| `ConfirmResult` | `confirmed`、`tool_call`、`rules` | 我 |
| `UserConfirmResultEvent` | `reply_id`、`confirm_results` | 我 |
| `PermissionRule` | `tool_name`、`rule_content`、`behavior`、`source` | 我（可选） |

- 允许：工具真执行，结果写进上下文，同一轮继续。
- 拒绝：工具不执行，框架把「用户拒绝」当成这次调用的结果交回模型，模型换方案，流程不崩。拒绝不是报错，是一次正常返回。
- 多个工具并行时 `confirm_results` 是列表，逐条对应；`ConfirmResult.tool_call` 必填，靠它的 `id` 对上具体哪次调用。

## 5. 规则

```python
PermissionRule(tool_name="Write", rule_content="src/**",
               behavior=PermissionBehavior.ALLOW, source="user")
```

`rule_content` 的语义随工具变：

| 工具 | 含义 |
|---|---|
| `Bash` / `PowerShell` | 命令字符串子串匹配 |
| `Read` / `Write` / `Edit` | 文件路径 glob |
| 留空 `""` | 匹配一切（等于这个工具全放行，就是「始终允许」） |

规则要通过引擎写进 agent 的状态：`PermissionEngine(agent.state.permission_context).add_rule(rule)`，立刻生效。

业务上要频繁删临时目录，别给 `rm` 写 allow 规则——写一个 `clean_temp_dir` 工具，只接受白名单里的子目录名。**用工具收窄能力，别用规则放宽权限。**

## 6. 三个坑

| 坑 | 后果 |
|---|---|
| 规则容器是字典不是列表（`allow_rules.append`） | `AttributeError: 'dict' object has no attribute 'append'`，用 `add_rule()` |
| 续跑时忘带 `reply_id` | 状态混乱或报错；永远从让你 `break` 的事件里取 `pending.reply_id` |
| 续跑时重发原始问题 | 模型以为你在重复提问，重新规划、可能又发起同一个调用，死循环 |

## 7. 我跑出来的结果

`probe_modes.py`（不需要模型和 key）：

```
读一下 readme.md -> allow  immune=False
改一下 notes.md -> ask  immune=False
往 ~/.bashrc 追加一行 -> ask  immune=True
补一条 Bash 全放行规则，再问第三件 -> ask  immune=True   规则没盖住
```

`main.py`（DEFAULT 模式）问「在工作区里创建一个 notes.md，写入三行」：模型先 `ls`（只读，直接放行），再 `mkdir`（Bash 写操作 → 弹确认），再写 `notes.md` 和 `README.md`（两次 Write → 各弹一次确认）。每次答 `y` 后工具才执行，最后它只把占位文字写进去，并说明「不知道你今天做了什么，请告诉我再填」。
