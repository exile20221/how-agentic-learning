# Task02：第 2 章 工具与执行
## 引言

在第一章学习 Agent Loop 的基础上，第二章进一步学习如何让智能体具备可靠的工具使用能力。

本章主要围绕以下几个方面展开：

1. **Harness 与运行循环**：理解如何组织模型、工具和执行环境。
2. **工具接口与调用**：学习如何通过工具描述、JSON Schema 和工具登记表规范工具调用。
3. **工具执行与恢复**：理解参数校验、版本冲突、幂等性以及执行结果回读。
4. **MCP 与能力接入**：学习如何通过 MCP 协议接入外部工具和数据。
5. **Agent Skills**：理解如何通过任务指导和渐进式加载组织专业能力。
6. **工具选择与组合**：学习如何根据任务需要发现和选择工具。

本章的核心是：让智能体不仅能够提出行动计划，还能够正确调用工具、处理执行异常，并根据真实结果判断任务是否完成。
 ## Harness 与运行循环：Harness围绕模型进行组织输入、连接工具并控制执行的系统
### 工具执行器与登记表：
将工具说明与实际函数集中存放在同一份工具登记表中，通过名称索引各自的用途、参数规则与执行函数，这样只需要维护一处登记。更好完成工具之间的协作关系
### 能力接入与输入组织：
Harness要组织模型每次收到的信息。当前程序将对话记录与工具结果统一存入messages并发送给模型
## 工具接口与调用
对于新增工具时候，模型需要提供名称用途与参数说明，并为执行程序准备对应函数，因此需要明确一份清晰的工具说明，根据参数规则则可以用JSON Schema来完成，JSON Schema写成程序能够自动检查的规则，用作约定字段、类型等等。
比如
```
parameters = {
    "type": "object",
    "properties": {
        "name": {"type": "string", "minLength": 1},
    },
    "required": ["name"],
    "additionalProperties": False,
}
```
properties定义字段及其类型，required指定必填字段，additionalProperties: False 表示不接受未声明的额外字段
### 工具登记与统一执行

工具登记表（ToolRegistry）负责统一管理工具信息，主要包含两个关键函数：

- `add()`：注册工具，将工具名称、功能说明、参数 Schema 和实际执行函数保存到登记表中。
- `execute()`：执行工具调用，根据模型返回的工具名称和参数找到对应函数，完成参数校验并执行。

两者的关系：

`add()` 负责提前登记工具，`execute()` 负责在运行过程中统一分发和执行工具请求。
```python
    def add(self, name, description, parameters, handler):
        if name in self.tools:
            raise ValueError(f"工具重复注册：{name}")
        Draft202012Validator.check_schema(parameters)
        self.tools[name] = (description, parameters, handler)
```
execute 统一处理返回的调用请求，先进行核对调用预算，再校验请求并调用对应函数
```python
def execute(self, call):
    # 超出总预算时停止循环；不会继续执行后面的工具。
    if self.calls >= self.max_tools:
        raise RuntimeError("已达到工具调用上限")
    self.calls += 1
    name = "<invalid>"
    try:
        request = call["function"]
        name = request["name"]
        arguments = json.loads(request["arguments"])
        if self.visible is not None and name not in self.visible:
            raise ValueError("工具尚未加载")
        _, schema, handler = self.tools[name]
       Draft202012Validator(schema).validate(arguments)
        result = handler(**arguments)
    except (KeyError, TypeError, ValueError, ValidationError):
        result = {
            "ok": False,
            "error": "工具名称、参数或目标无效；请按工具说明修正。"
        }
    except Exception:
        # 外部服务异常可能带有凭据，不将原始异常正文交给模型。
        result = {
            "ok": False,
            "error": "执行失败，请检查连接或回读当前结果。"
        }
    self.events.append({"tool": name, "result": result})
    print(f"  {name}: {'失败' if result.get('ok') is False else '完成'}")
    return json.dumps(result, ensure_ascii=False)
```
### 执行状态与有效反馈
模型回复“接下来保存行程”只是一句计划，发出 save_plan 请求才是行动，文件实际写入并返回结果后才真正提供执行依据。
当行程文件的版本已经发生变化时保存工具返回
```
{
  "ok": false,
  "error": "version_conflict",
  "message": "行程已变化，请重新读取后修改。"
}
```
## 工具执行与恢复
模型回复中要完成文件交付助手需要先调用保存工具写入内容通过回读核对实际文件，而这一完整的过程就是工具登记、参数校验、结果反馈形成的一条完整的执行路径
### 保存与回读行程
登记实现：
```python
def register_plan_tools(registry, output):
    output = Path(output).resolve()
    output.mkdir(parents=True, exist_ok=True)
    lock = Lock()
```
```python
    def path_for(name):
        if name != "itinerary.md":
            raise ValueError("本次仅操作 itinerary.md")
        path = output / name
        if path.is_symlink():
            raise ValueError("不能操作符号链接")
        return path
```
snapshot 会根据文件正文计算一个内容标识作为版本：内容相同标识就相同，一旦内容变化，原版本便无法通过比对。（若文件不存在就返回missing供首次写入时使用
```python
    def snapshot(path):
        if not path.exists():
            return {"ok": True, "exists": False, "version": "missing", "text": ""}
        content = path.read_bytes()
        return {"ok": True, "exists": True,
                "version": hashlib.sha256(content).hexdigest(),
                "text": content.decode("utf-8")}
```
```python
    def read_plan(name):
        with lock:
            return snapshot(path_for(name))
```
```python
    def save_plan(name, text, expected_version):
        path = path_for(name)
        with lock:
            current = snapshot(path)
            if current["version"] != expected_version:
                return {"ok": False, "error": "version_conflict",
                        "message": "行程已变化，请重新读取后修改。"}
            # 先完整写入临时文件，再替换目标，避免留下半个文件。
            temporary = None
            try:
                with tempfile.NamedTemporaryFile(dir=output, delete=False) as stream:
                    temporary = Path(stream.name)
                    stream.write(text.encode("utf-8"))
                os.replace(temporary, path)
            finally:
                if temporary is not None:
                    temporary.unlink(missing_ok=True)
            return {"ok": True, "name": name, "version": snapshot(path)["version"]}
    name_schema = {"type": "string", "enum": ["itinerary.md"]}
    registry.add("read_plan", "读取本次行程及内容版本；不存在时版本为 missing。",
                 object_schema(name=name_schema), read_plan)
    registry.add("save_plan", "保存本次行程。先读取版本，再传 expected_version；新建传 missing。",
                 object_schema(name=name_schema, text=TEXT, expected_version=TEXT), save_plan)
```
下面让助手完成杭州两日游规划：读取旅行偏好与行程约束，搜索所需资料，将方案保存为 itinerary.md，再回读核对
![环境配置1](./images/助手完成杭州两日游规划.png)
程序启动后会显示本次输出目录。运行结束后，先打开 itinerary.md，确认方案确实已经写入文件，再逐项检查两日安排、返程时间、预算与来源是否满足要求。answer.md 保存了最终回复。需要注意，回复中写着“已保存”，并不能代替对实际文件的核查
### 校验条件与实际更新
参数检查回答的是“请求是否符合接口约定”，版本检查回答的是“修改依据是否依然有效”，即便两者全部通过，也仍需核查写入的内容是否满足用户要求，我做了一个实验就是验证参数与版本冲突，包含三点：1. 将行程正文故意传入数值，观察参数格式校验直接拒绝请求且原文件未受影响。2. 先读取文件获得旧版本，再模拟另一项操作提前写入返程要求，随后携带旧版本提交修改，观察参数虽合法但版本校验仍拒绝覆盖。3. 重新读取最新内容，将自己的修改与既有返程要求合并后再提交保存。
运行的结果
![环境配置1](./images/2-1-参数检查与版本冲突res.png)
### 根据错误选择下一步、幂等与操作身份
工具执行未能得到预期结果时，会进行寻找原因，参数不符合规则进行修正，版本冲突需要获取最新版本等等根据不同情况的错误来修改方案.先看首次调用返回的失败提示在看原参数是否触发版本冲突，最后看read_plan真是结果结果
我根据2-2实验的执行结果来看，将注入异常的位置提前到文件写入之前，此时首次调用同样返回失败，但回读结果显示文件并不存在。由此可见，仅凭“接口报错”无法直接套用统一的“失败即重试”规则。在回读之前插入一次用户手动修改：此时不能因为文件已经存在就判定目标达成，而应核对实际正文并基于最新版本重新决策。
![环境配置1](./images/2-2-未知结果与回读恢复res.png)
## MCP 与能力接入
**MCP** 是一种连接 AI 应用与外部能力、数据的开放协议，统一约定了应用如何发现服务提供的能力、按什么格式发起请求，以及如何获取返回结果。MCP 服务可以对外提供三类内容
**工具**：可供请求执行的操作
**资源**：可供读取的数据
**提示模板**：可复用的消息模板
### 接入地图服务
接下来让助手查询“龙翔桥到断桥怎么走”，为行程补充真实的路线依据。完成这类查询通常需要两步：先定位两个具体地点，再查询两地之间的步行距离与预计耗时。
register_remote 仅登记本次任务所需的地点搜索、地点详情、地理编码和步行规划工具。每个接入函数负责将模型给出的参数传给 session.call_tool，再把返回结果送回循环，完整实现中还处理了工具清单分页与查询超时，完成远程地图工具与本地文件工具便共用同一套调用入口，下面是运行后的结果，主要工作流程就是先核对查询到的是哪个地点，再看路线结果怎样进入最终安排。把其中一站替换成自己的目的地，观察助手是否重新查询。
![环境配置1](./images/2-3-MCP_check_res.png)
![环境配置1](./images/2-3-MCP查询路线网页.png)
![环境配置1](./images/2-3通过 MCP 查询真实路线res.png)
## Agent Skills 与能力组织
### 工具与操作指导与渐进式加载与实际采用

**Agent Skill** 是一种用于组织任务指导与配套资源的开放格式
核心文件 SKILL.md 说明它适用于什么任务，SKILL.md 开头的 name 与 description 用于帮助判断该指导是否相关方便模型进行选择是否加载该skill。先向模型提供 Skill 的名称与简短用途，确认相关后再读取完整指导，若需深入细节再加载附属资料，这样就能避免每次调用都加载全部说明；
register_skill 返回一句简短的用途说明，模型判断需要这份指导时，可以发起 load_skill 请求，执行器读取文件后，完整正文便作为工具结果进入下一轮输入，它与本地读取、MCP 读取共用同一份工具登记表
### 组合能力与运行

文件工具、MCP 服务与 Skill 均可以按配置灵活接入assemble 负责统一组装，所有组件共用同一个循环，而不会各自启动一套循环
```python
with managed_connections() as connections:
    registry = create_registry()
    if config.skill:
        add_system_hint(register_skill(registry))
    if config.mcp:
        connect_documents(connections, registry)
    else:
        register_documents(registry)
    if config.maps:
        connect_maps(connections, registry)
    agent_loop(messages, model, registry.execute)  # 所有能力共用一个循环
# 任务结束，统一释放打开的连接
        yield registry, system
```
run.py 负责读取配置并启动完整助手，assemble 所建立的外部连接会在任务结束后统一释放
实验 2-4 在两组对照中均启用地图能力，仅改变是否提供 Skill，借此检验方法指导是否切实影响了距离核对与路线调整，下图是利用Skill和不用skill执行的结果，比较助手是否查询了各段距离、检查总距离，并在超限时重新核对调整后的路线
![环境配置1](./images/2-4：用 Skill 检查步行行程.png)
![环境配置1](./images/2-4用skill检查步行结果比较.png)
![环境配置1](./images/2-4用skill检查步行结果比较 (2).png)
## 工具选择与组合
对同一个地图路线任务，分别提供全部工具定义和按需发现入口。由模型自行选择地点查询、步行规划和行程保存工具，比较两次实际产物
![环境配置1](./images/2-5按需发现旅行工具.png)
![环境配置1](./images/2-5按需发现旅行工具结果.png)
## 总结
我学习了Harness 将模型、工具与执行环境有机地连接在一起，工具说明帮助模型构造请求工具登记表将请求分发至对应函数，执行端核验参数与实际条件，执行结果再借由调用标识回到循环。
MCP 提供了标准化的外部能力接入方式，Skill 提供了可复用的任务组织方法，针对2-1、2-2、2-3、2-4、2-5的实验可以分析得出执行出现问题时，需要区分参数错误、状态冲突与结果未知，并依据可核实的事实决定下一步操作。
