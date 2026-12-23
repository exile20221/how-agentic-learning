# Task03：第 3 章 理解上下文（Context Engineering）
## 引言：
根据前两章的学习，小旅行助手已经可以完成发起工具请求、执行操作并获取结果，但是还存在一些问题就是哪些资料内容需要放进输入，哪些正文需要保留等等问题，而这一问题就需要上下文来解决，
上下文是模型在单次调用中能够直接利用的全部输入。任务要求、已获取的资料以及此前的交互记录，只有真正进入本次输入，才能成为模型继续判断的依据。从工程角度看，组织上下文的核心，就是围绕当前任务，把真正需要的信息准确交给模型。
## 3.1 上下文与系统状态
需要区分三个概念：系统保存的全部信息、当前仍然有效的要求，以及本轮实际提交给模型的输入。这样才能理清楚什么需要长久保存什么需要当前调用，正因如此“程序内部保存的信息”与“实际发给模型的输入”区分开来：完整历史继续留在系统中备查，每次调用则根据当前任务重新组装输入。
### 3.1.2 从系统状态到当前输入
第 *t* 次调用的输入组装过程记为：
$$C_t =\operatorname{Encode}\left(\operatorname{Select(S_t, q_t, B_t)\right)
$$
其中，*S*<sub>t</sub> 表示系统保存的完整状态，*q*<sub>t</sub> 表示当前需要处理的问题，*B*<sub>t</sub> 表示本轮允许使用的输入预算，*C*<sub>t</sub> 则是最终提交给模型的输入Select 负责按任务筛选和整理内容，Encode 负责将其转换为接口要求的消息格式或其他输入表示。因此两步分别回答“选什么”和“怎样表示”的问题。
筛选内容时，必须保留消息原有的角色与关联关系

### 3.1.3 从消息列表到输入组装
新增的组装器则从中生成本轮实际发送的输入视图
Harness要组织模型每次收到的信息。当前程序将对话记录与工具结果统一存入messages并发送给模型
```python
tools = registry.definitions()
view, diagnostics = builder.build(messages, tools)
# 只把组装后的视图交给模型，完整历史仍保留在 messages 中。
_, response = client.complete(model_id, view, tools)
```
这里的 builder 会从完整历史 messages 中挑选内容，并结合登记表提供的 tools 核查总长度。真正发给模型的是组装后的 view，而非未经处理的 messages。
工具定义会随请求单独提供，用于向模型说明可以调用哪些能力，而 tool 消息保存的则是工具执行后已经拿到的结果。
## 3.2 上下文内容与任务状态
### 3.2.1 指令与作用范围
指令是用于规定系统如何完成任务，包括行为准则、输出约束和具体工作方法。一条指令的效力不仅取决于文字本身，更取决于它的来源与作用范围。在实际项目与用户需求中长期规则、项目级规则与单次任务的临时要求往往同时存在，系统必须明确它们各自适用于什么对象，以及发生冲突时以哪一条为准。区分不同层级的内部指令，还必须将外部资料与用户要求严格隔离开来。

### 3.2.2 任务状态与工作进度
任务状态记录了接下来仍需遵循的目标、核心约束与当前进度。当用户修改预算后，旧预算仍留在历史消息中备查，当前规划则应立刻采用新值。尚未确定的出行日期则继续标为待确认，不能凭空填入猜测。记录任务状态时，首先要表述明确，让后续步骤清楚操作的对象与范围。
运行程序负责维护当前计划，每当获得新结果就更新对应条目的完成状态，并将尚未处理的事项带入后续输入。
context.py 中的 TaskState 会一并记录字段值与更新来源：程序规定只有明确的用户确认入口才能调用 confirm
```python
 def confirm(self, field, value, source):
        # 只由用户确认入口调用；工具正文不经过这里。
        self.values[field] = {"value": value, "source": source}
```
### 3.2.3 工具、证据与执行观察

筛选历史记录时，配对关系依然必须保持完整：如果一条模型回复中同时发出了多条工具请求，就应按调用标识成组保留整组交互，其中的拒绝响应与执行报错同样属于对应的结果。若掉了某条请求却留下它的工具结果，就会破坏模型接口的消息结构。这是必须要遵循的规则因此上下文管理必须同时核查“消息结构是否完整”与“任务依据是否充分”。
面对篇幅较长的工具输出，可以在结果写入会话记录时按长度预算加以整理，在组装模型输入时再复核请求与结果的对应关系。
学习例子，比如上一轮助手读取了偏好与预算两份文件，本轮用户又提出了行程修改。挑选历史记录时，应当把上一轮的读取请求和对应结果打包保留，context.py 中的 split_turns 按用户消息将历史划分为多个轮次，并借助集合 pending 追踪
```
def split_turns(messages):
    """以用户消息分轮；一轮中的工具请求和结果不得被拆开。"""
    system, turns, pending = [], [], set()
    for message in messages:
        role = message["role"]
        if role == "system":
            if turns:
                raise ValueError("系统消息应位于开头")
            system.append(message)
            continue
        if role == "user":
            if pending:
                raise ValueError("上一轮仍有未配对的工具请求")
            turns.append([])
        if not turns:
            raise ValueError("交互必须从用户消息开始")
        if role == "tool":
            call_id = message.get("tool_call_id")
            if call_id not in pending:
                raise ValueError("工具结果没有对应的请求")
            pending.remove(call_id)
        else:
            if pending:
                raise ValueError("工具请求尚未取得全部结果")
            calls = message.get("tool_calls") or []
            ids = [call["id"] for call in calls]
            if len(ids) != len(set(ids)) or any(not isinstance(i, str) or not i for i in ids):
                raise ValueError("调用标识缺失或重复")
            pending.update(ids)
        turns[-1].append(message)
    if pending:
        raise ValueError("工具请求尚未取得全部结果")
    return system, turns
```
### 3.2.4 已加载内容的保留与重读
指导读入会话之后，还会产生一个新问题：后续轮次的调用是否还要一直带着这段正文？下文组装决定的是每次调用“保留哪些内容”正好回答了这个问题。
## 3.3 输入预算与内容选择
模型单次能处理的输入长度并非无限。当历史记录与外部资料越积越多时，必须先弄清容量如何计量，再制定预算分配与筛选规则。
### 3.3.1 容量与有效利用
**上下文窗口**限定了模型单次处理所能容纳的最大序列长度，以token作为计量，token 是模型处理文本的基本切分单位，可能对应一个英文词、词的一部分或若干汉字，由**分词器**负责将原始文本切分为 token 序列。
注意窗口容量只说明“最多能放进去多少内容”，却不能保证放进去的内容都会被模型可靠利用。评估一份输入是否合格，需要依次检查三个层次：先计量总长度是否超过容量上限，再对照任务核查所需依据是否齐全，最后通过实际运行和结果检查验证模型是否正确利用了这些信息。
消息转换为模型输入的过程展开为三步：先由结构化消息保存角色与正文，再由聊天模板插入角色和结束标记，最后通过分词编码生成 token 序列。
![环境配置1](./images/3-1.png)
![环境配置1](./images/3-1res.png)
### 3.3.2 预算与预留空间
**输入预算**是应用程序在模型窗口上限及成本约束内，为单次调用划定的输入空间。分配预算时，既要容下常驻指导、工具定义、当前任务、必要状态与证据，也要为模型本轮的输出以及后续的工具交互预留余量。如果每一轮都占满可用空间，哪怕只多出一段稍长的工具返回，下一轮调用就会立刻超限而中断。
这一分配关系可以用一个简单的不等式来表示：
ℓ(*C*<sub>t</sub>) ≤ *B*<sub>t</sub>，*B*<sub>t</sub> + *R*<sub>t</sub> ≤ *W*
ℓ 表示在约定编码下计算得到的 token 长度，*W* 是输入与输出共享的上下文窗口上限，*R*<sub>t</sub> 是为模型输出等用途预留的空间
实际核算时，还应结合具体接口的计费与计量规则，将输出文本、推理内容、图像和聊天模板的开销都计入其中。当本地估算所用的参考分词器与远端服务不一致时，还应参照服务返回的实际用量，适时调整预留余量。
### 3.3.3 选择、摘要与按需读取
需要缩减输入规模时，常见手段有三类：选留仍然有用的原文、将较长交互概括为摘要，以及只留下定位线索待需要时再读。三者各有取舍：直接选留可能漏掉背景材料，生成摘要可能损失细节甚至改变原意，按需回读则会增加工具调用次数。
文件系统非常适合承担外部资料层：将完整正文妥善写入文件，当前输入中只保留简短摘要、文件路径或来源标识，待需要核对细节时再按需读取。
### 3.3.4 输入预算的实现
在 travel_assistant/context.py 中，上述预算控制由 ContextBuilder 实现。
```
class ContextBuilder:
    def __init__(self, state, archive, max_tokens=12000, reserve_tokens=3000):
        if not 0 <= reserve_tokens < max_tokens:
            raise ValueError("预留量必须小于总预算")
        self.state, self.archive = state, archive
        self.limit = max_tokens - reserve_tokens
        self.encoding = tiktoken.get_encoding("cl100k_base")
```
组装输入时，它需要同时计入消息列表与工具定义的长度：estimate 方法用同一个参考分词器估算总规模，build 方法再据此按预算筛选内容。筛选历史时，build 优先保护系统规则、已确认的任务状态以及本轮交互，再按照从近到远的顺序补入旧轮次
```
def build(self, messages, tools):
        system, turns = split_turns(messages)
        if not turns:
            raise ValueError("缺少当前用户任务")
        state = [self.state.message()] if self.state.values else []
        required = system + state + turns[-1]
        if self.estimate(required, tools) > self.limit:
            raise ContextBudgetExceeded("当前任务、约束与新结果已超预算，停止提交。")
        selected = []
        for turn in reversed(turns[:-1]):
            candidate = self.compact(turn)
            trial = system + candidate + selected + state + turns[-1]
            if self.estimate(trial, tools) > self.limit:
                break
            selected = candidate + selected
        view = copy.deepcopy(system + selected + state + turns[-1])
        return view, {"estimated_tokens": self.estimate(view, tools),
                      "input_limit": self.limit, "history_messages": len(messages),
                      "input_messages": len(view)}
```
注意：本轮用户问题与刚刚拿到的工具结果作为必选内容整体保留，程序绝不会为了凑足预算而先删掉新获取的依据。
## 3.4 上下文压缩与恢复
选择旧轮次时，先调用 compact 精简其中过长的工具正文，再判断是否超出预算。具体方法先把完整正文保存到外部归档，再在输入中用短预览与归档标识替换原文。当后续步骤需要核对细节时，模型仍可凭借标识取回原文。
### 3.4.1 压缩与继续执行
随着交互轮次增多，将较早的交互精简压缩，可以为后续步骤腾出宝贵的输入空间。高质量的压缩应当留住当前目标、有效约束、已完成进展和未决问题，同时让近期交互继续保留完整细节，这样模型才能顺畅地接着往下工作。
compact 函数正是将这一处理应用于旧轮次，而本轮尚待判断的新结果则继续完整保留：
```
def compact(turn):
    result = copy(turn)
    for message in result:
        if message.role == "tool" and len(message.content) > threshold:
            key = archive.save(message.content)
            message.content = preview(message.content, key)
            # 只替换正文，保留角色与 tool_call_id，提供回读入口。
    return result
```
对于超过长度阈值的旧工具结果，程序先调用 archive.save 保存完整正文并生成归档标识 key，再在输入副本中将其替换为短预览。原有的工具请求、tool_call_id 与消息角色均原样保留，确保接口结构与调用关联不受破坏。不过，例如只截取前 200 个字符作为预览，并不能保证覆盖所有关键条件。一旦后续判断需要完整细节，模型仍应调用 read_archive 工具回读原文。
```
class Archive:
    def __init__(self, directory):
        self.directory = Path(directory)
        self.directory.mkdir(parents=True, exist_ok=True)
    def register(self, registry):
        registry.add("read_archive", "按归档标识回读先前工具返回的完整内容。",
                     object_schema(key=TEXT), self.read)
```
### 3.4.2 归档与原文回读
context.py 中的 Archive 使用内容哈希值作为原文标识，保存与读取均按严格步骤核验。它的读取方法被登记为 read_archive 工具，直接接入既有的工具循环
```
def save(self, content):
        key = hashlib.sha256(content.encode("utf-8")).hexdigest()
        path = self.directory / (key + ".txt")
        if not path.exists():
            path.write_text(content, encoding="utf-8")
        return key

    def read(self, key):
        if len(key) != 64 or any(c not in "0123456789abcdef" for c in key):
            raise ValueError("无效的归档标识")
        path = self.directory / (key + ".txt")
        if not path.is_file():
            return {"ok": False, "error": "archive_not_found", "key": key}
        content = path.read_text(encoding="utf-8")
        if hashlib.sha256(content.encode("utf-8")).hexdigest() != key:
            return {"ok": False, "error": "archive_changed", "key": key}
        return {"ok": True, "key": key, "text": content}
```
归档与回读如何衔接当前输入：被移出输入的完整正文保存在外部归档中，模型依据预览和归档标识发起回读请求，取回的原文随即进入下一轮判断。
对比来看，截取预览只是机械保留原文开头，而语义摘要则需要对内容进行重新归纳。如果系统进一步引入了语义摘要器，摘要中就应当尽量保留否定词、时间节点与例外条件，并附上所对应原文的出处标识。
实验3-2：让助手实际查询并保存一条步行路线，再连续加入“三公里上限”和“16:00 前返回”的要求。以这段真实交互为共同起点，在两种输入预算下完成相同的后续修改。
![环境配置1](./images/3-2.png)
![环境配置1](./images/3-2res1.png)
![环境配置1](./images/3-2res2.png)
![环境配置1](./images/3-2res3.png)
### 实验结果分析

通过实验可以发现，上下文管理不仅是简单地删除历史消息，而是需要在有限的输入预算内，合理保留对当前任务有价值的信息。

首先，在连续修改行程时，用户提出的新要求需要及时更新到任务状态中。例如，将原来的步行距离限制修改为 3 公里，并增加 16:00 前返回的时间要求。即使旧要求仍然保留在历史消息中，后续模型调用也应该以最新的任务状态为准，避免旧约束干扰当前规划。

其次，通过对比不同输入预算下的运行情况，可以观察到输入预算会影响历史信息的保留范围。预算较充足时，系统能够保留更多历史交互；预算收紧时，则需要优先保留系统指令、当前任务、已确认状态和必要的工具结果，并对较早的历史内容进行压缩。

最后，通过检查 `requests.jsonl` 和 `itinerary.md`，可以从两个层面验证实验结果：`requests.jsonl` 用于确认最新约束是否真正进入模型输入，`itinerary.md` 用于检查最终行程是否符合用户要求。

本实验说明，上下文压缩的核心不是尽可能减少输入长度，而是在降低输入开销的同时，确保当前任务所需的信息没有丢失。只有同时保证约束传递正确和最终任务执行有效，才能说明上下文管理策略是合理的。
### 3.4.3 接回循环与连续修改
当用户明确把 8 公里改为 5 公里时，程序既追加一条用户消息，也同步更新当前任务状态。随后组装器优先保留新约束与当前轮次，再从近到远补入旧轮次，并将其中较长的旧工具正文替换为短预览与归档标识。
harness.py 则在下一次调用模型前重新调用组装器，确保最新要求与刚获取的依据一同进入本轮输入
```
def model(current):
            tools = registry.definitions()
            view, diagnostics = builder.build(current, tools)
            with (output / "requests.jsonl").open("a", encoding="utf-8") as stream:
                stream.write(json.dumps({"messages": view, "tools": tools,
                                         "diagnostics": diagnostics}, ensure_ascii=False) + "\n")
            _, response = client.complete(model_id, view, tools)
            with (output / "usage.jsonl").open("a", encoding="utf-8") as stream:
                stream.write(json.dumps(response.get("usage"), ensure_ascii=False) + "\n")
            choice = response["choices"][0]
            reply = choice["message"]
            if choice.get("finish_reason") not in ("stop", "tool_calls"):
                raise RuntimeError("模型回复没有正常结束")
            if reply.get("role") != "assistant":
                raise RuntimeError("模型没有返回 assistant 消息")
            calls = reply.get("tool_calls") or []
            ids = [c.get("id") for c in calls]
            if any(not isinstance(x, str) or not x for x in ids) or len(set(ids)) != len(ids):
                raise RuntimeError("工具请求 ID 缺失或重复")
            if choice["finish_reason"] == "tool_calls" and not calls:
                raise RuntimeError("回复声明了工具请求，但没有给出请求")
            return {k: v for k, v in reply.items()
                    if k in ("role", "content", "tool_calls", "reasoning_content")}
```
次重新组装都以完整历史为起点，此前被临时移出的旧内容在需要时仍可被重新选入.
先生成并保存一份杭州两日游行程，再体验连续修改约束。按[主程序运行指南](https://github.com/datawhalechina/how-agentic/blob/main/code/chapter03/travel_assistant/README.md)配置好模型与地图服务后，在 `travel_assistant` 目录运行：
```
python run.py --maps
```
初始化
![环境配置1](./images/3综合.png)
## 连续修改行程
轮运行时，助手读取 A.md 与 B.md，搜索资料并保itinerary.md
![环境配置1](./images/3行程.png)
这些更新命令会把新值写入 TaskState，并提示模型读取、修改、保存和回读现有行程

修改完成后，先打开记录每次实际发往模型请求的 requests.jsonl，确认其中的步行上限已更新为 5 公里，再核对 itinerary.md 中的路线与累计步行距离。前者验证新要求是否准确送达模型，后者则结合真实路线数据检验方案是否满足约束。先前的旧要求仍完整保存在 messages.json 中，便于追溯修改轨迹。
## 3.5 缓存与计算复用
KV 缓存如何省去单次生成中的重复计算，再立刻回到应用层，看看如何通过调整输入排列，在跨请求场景下借前缀缓存进一步降低开销。
### 3.5.1 自回归生成与 KV 缓存
主流大语言模型采用**自回归生成**方式：依据当前已有的 token 序列预测下一个 token，再把新生成的 token 拼到序列末尾继续预测下一步。

如果每生成一个新 token 都把整段历史输入从头算一遍，前面已经读过的旅行资料就会被反复计算。即便这些内容必须全部保留在上下文中，模型内部仍有办法省去其中的重复计算，**KV 缓存**解决的正是这个问题。
### 3.5.2 计算核对与存储开销
验证 KV 复用既能提速又不改变计算结果，可以让同一个模型沿两条路径处理完全相同的序列：一条路径每步都从头重算完整前缀，另一条路径复用 KV 缓存、每步仅送入新增的单个位置。将后续每一步送入的 token 预先固定，就能确保两条路径面对完全相同的输入，观测到的差异纯粹来自是否复用缓存
KV 路径在首次预填充阶段仍然需要完整处理整段输入并建立缓存，因此总时长依然会随前缀增长而上升。评估一次生成的整体收益，必须同时衡量解码加速与预填充初始开销。此外，具体提速幅度还会因模型结构、硬件条件和序列长度而异，切换运行环境后应重新实测
固定后续 token，对照完整重算与 KV 复用的词表得分、缓存字节数和计算耗时。
![环境配置1](./images/3-3.png)
![环境配置1](./images/3-3res.png)
### 3.5.4 稳定前缀与动态内容
既然前缀复用依赖完全一致的开头，在应用层组装输入时就应遵循一条简单原则：将相对稳定的内容排在前面，把每轮变化的新内容追加在后面所谓“稳定前缀”也不是一成不变的。在长任务中触发历史压缩会改写已有消息，短期内确实可能导致缓存命中暂时下降，却能大幅削减此后每一轮需要处理的总长度。因此，旅行助手不应为了保住缓存命中而持续保留冗长的旧正文。更合理的做法是在一段连续操作内保持前缀稳定，待接近预算上限时再统一生成新的压缩状态，并以它作为后续轮次的新起点。
保持任务状态与两份旅行资料完全不变，仅改变附加在请求中的“本次代号”，并要求模型在回答中复述该代号，借此验证模型确实处理了本次输入用于验证原样重复时的命中基线，随后的 B 和 C 则改变代号，用于观察变化字段位于开头与位于末尾时缓存命中的实际差异。两组测试使用不同的组标识以避免相互干扰，底层缓存是否保留仍由服务端决定。
### 3.5.5 缓存命中与实际收益
如果模型服务响应中的用量字段（usage）提供了缓存命中统计，就可以直接检验上述布局调整是否带来了实际复用。
实验 3-4：共同前缀与实际缓存命中。
保持内容与问题一致，改变稳定前缀和动态内容的排列，分别记录命中用量与耗时。
开发组配置会依次发送 16 次真实请求。运行结束后，打开终端提示的 experience.html，按组内请求顺序检查缓存命中 token、总输入 token 与回答校验结果。如果接口未返回缓存统计字段，页面会明确显示“未提供”，绝不用客户端算出的共同前缀长度冒充实际命中量
![环境配置1](./images/3-4.png)
![环境配置1](./images/3-4res.png)
### 实验结果分析

本实验通过调整请求中稳定内容与动态内容的排列位置，观察不同请求之间的共同前缀是否会影响服务端缓存命中情况。

首先，A 组使用完全相同的请求内容，主要用于建立重复请求的缓存命中基线。如果服务端能够复用之前计算过的前缀，那么后续请求就有机会减少重复计算。不过，实际命中情况还会受到服务端缓存策略、缓存生命周期以及请求分组等因素影响。

其次，B 组将每次变化的代号放在请求开头。由于前缀缓存依赖请求开头部分的内容保持一致，当开头的动态字段发生变化时，后续内容即使完全相同，也可能无法继续利用原有的共同前缀缓存，因此缓存命中量可能下降。

最后，C 组将动态代号放在请求末尾，使系统指令、任务状态和旅行资料等相对稳定的内容保持在前面。这样可以尽可能延长不同请求之间的共同前缀，为服务端复用已有计算结果创造条件。

通过这一实验可以理解，应用层的上下文排列不仅影响模型接收到的信息结构，也可能影响模型服务端的缓存效率。合理安排稳定内容与动态内容的位置，可以在不改变任务实际含义的前提下，提高重复请求之间的计算复用机会。

需要注意的是，共同前缀长度并不等于实际缓存命中量。最终仍然需要以服务端返回的缓存命中 Token 统计为依据，不能仅根据请求文本相似程度判断缓存是否生效。
## 3.6 上下文设计与评价
### 3.6.1 质量与开销的评价
评价上下文设计，必须先看后续任务有没有准确完成，再看为此保留了哪些信息、付出了多少开销。
### 3.6.2 增加需要保留的信息
先确定对应的状态字段与适用范围，再补充明确的用户确认入口，确保组装器每轮都会保留该字段。随后尝试更换目的地、连续读取多份资料并收紧输入预算，检验这条新约束是否始终留在输入中，以及最终行程是否据此避开了台阶路段。
可以进一步改进旧轮次的筛选规则：除了按时间保留近期交互，还可以允许用户显式标记某条重要结论及其出处，使其免于被早期淘汰。将这种策略与单纯按时间保留对比，观察它是否减少了重复回读，同时增加了多少输入长度。无论规则怎样扩展，都必须满足两项基本要求：工具请求与结果成组保留，以及必选内容超出预算时明确停止。
## 本章实验总结

通过本章实验，我进一步理解了上下文工程在智能体开发中的实际作用。

实验 3-2 主要验证了上下文压缩与任务状态管理。在连续修改任务时，系统需要及时更新当前约束，并在有限的输入预算内优先保留当前任务和必要证据。对于较早的历史内容，可以通过压缩和外部归档减少输入长度，在需要时再进行回读。

实验 3-4 则从模型服务层面验证了前缀缓存的应用价值。通过调整稳定内容与动态内容的排列顺序，可以观察不同请求之间共同前缀的变化，以及这种变化对缓存命中情况的影响。

两个实验分别从上下文管理和计算复用两个角度说明了上下文工程的重要性：前者关注如何在有限预算内保留有效信息，后者关注如何减少重复内容带来的计算开销。

因此，上下文工程并不是简单地将更多历史信息发送给模型，而是需要综合考虑任务状态、信息完整性、输入预算、历史压缩和缓存复用，在保证任务执行质量的前提下，提高智能体的运行效率。
