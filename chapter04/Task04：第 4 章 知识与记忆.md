# Task04：第 4 章 知识与记忆
## 引言：
旅行助手能够顺畅地延续一段对话，并不意味着它已经掌握了以后需要的所有信息。当前对话里没有的外部资料需要从资料库中查找，此前确认过、日后仍需沿用的个人要求也需要妥善保存，检索增强生成让助手能够先查到相关资料，再依据材料生成回答，记忆机制则负责把交互中选定的信息沉淀下来，供后续任务继续调用。
本章建立外部资料的查找与回读链路，加入用户要求的确认、保存、读取与更新，最后将两者结合起来协同工作。
## 4.1 外部知识与交互记忆
### 4.1.1 信息来源与作用
大语言模型可以凭训练中积累的知识理解用户意图，却不可能知道刚刚发布的景区公告，也无从得知用户的个人出行安排，程序必须先从外部获取相关信息，再交给模型判断。
**检索增强生成（RAG，Retrieval-Augmented Generation）**的基本思路：它将外部知识动态引入生成过程，无需在每次更新资料时重新训练模型。在实现方式上，检索既可以从按词语重合度查找的词项匹配起步，也可以引入基于语义的向量表示，使用专门的向量数据库并不是搭建 RAG 的先决条件。
检索负责找准依据，生成负责基于依据作答。如果找到的段落虽有相似表述却并未写明截止时间，模型依然不能凭空编造一个确定时刻。除了外部资料，过往交互中用户明确表达的要求则是另一类重要信息来源。两类信息都会影响最终回答，但核对重点各有侧重。
交互记忆保留的是用户个人要求，使用时还要核对归属哪位用户、适用于哪次行程。把一句话写进数据库只是完成了存储，并不意味着系统已经自动判断清楚它在什么场景下仍然有效。
### 4.1.2 检索、记忆与上下文
检索与记忆负责获取内容，上下文组装则决定本轮究竟采纳哪些内容。资料检索返回了龙井村与运河沿岸的介绍，记忆读取返回了用户喜欢茶文化，上下文组装器将这些内容与当前问题一并整合后送入模型，模型才能据此筛选推荐地点并给出有据可依的理由。可以得出资料库、记忆库与模型本次收到的输入，是彼此分离的三个对象。
资料查询与原文回读作为工具登记进系统，返回结果沿着既有的 tool 消息进入行动循环。
少量已经确认的个人要求则在调用模型前主动读取，并与当前任务状态合并。外部资料检索与回读的处对象条件和来源，交互记忆是根据已经确认的要求选择适用的记录得出用户行程修订，两者分别构成取得证据、当前适用的要求，再与本次任务消息共同构成上下文的组装。
### 4.1.3 RAG 的主要设计模式
RAG 发展出的几种常见设计模式：**基础 RAG（Naive RAG）**
、**增强 RAG（Advanced RAG）**、**图结构 RAG（GraphRAG）**、**智能体驱动的 RAG（Agentic RAG）**

**基础 RAG（Naive RAG）**先将资料切分并建立索引，收到问题后检索相关片段，再把片段连同问题一起交给模型生成回答。

**增强 RAG（Advanced RAG）**针对上述不足，在检索前后增加了优化环节。先将口语化的词改写为更贴近资料表述的查询词，再结合词项匹配与向量检索扩大召回范围，最后对候选片段重新排序。这些步骤分别用于缓解问法不匹配、候选遗漏和排序不准等问题。

**图结构 RAG（GraphRAG）**进一步挖掘资料内部的实体关联。系统将车站、线路、出口等实体及其相互关系整理为知识图谱后，既可以沿着关系链寻找跨段落的关联依据并结合原文作答，也可以为相关联的实体簇预先生成主题摘要，用来回答涉及整批资料的全局性问题。这种设计在多跳关系查询上更具优势，但代价是需要额外构建并维护实体、关系及其出处。

**智能体驱动的 RAG（Agentic RAG）**关注的核心则是“由谁来掌控检索节奏”。在这一模式下，模型可以自主调用检索或原文回读工具，查看结果后再决定下一步动作。例如，发现仅凭出口说明不足以回答换乘问题时，主动补查地铁线路信息，待凑齐依据后再生成回答。这种方式能随具体问题动态调整查找策略，但也会带来更多的模型调用开销，因此仍需设置明确的停止条件，并核查补查是否真正带来了有效信息。
简单来说就是先从基础的资料读取、切分、词项检索与原文回读起步，再逐步叠加向量检索、候选融合与重排，最后将检索工具接入既有行动循环。
## 4.2 资料组织与基础检索
一份完整的旅行指南动辄上万字，而回答一个具体问题往往只需用到其中几段。本节沿着读取、切分、检索与回读四个步骤找出所需内容，再交给模型组织回答，并在全过程保留可追溯的出处。
### 4.2.1 资料读取与来源保留
资料读入程序后，绝不能只剩下几段无从考证的孤立文字，文档至少要有保留三个字段文件名name、正文text、内容版本version
documents 负责读取正文并计算内容哈希值，一旦源文件发生改动，版本号就会随之更新；在实验输出中会同步保留文件名与来源版本，方便随时对照两篇指南原文进行复核。在界面展示时可以截取版本号前几位以便辨认
```python
def documents(directory):
    root = Path(directory).resolve()
    result = {}
    for path in sorted(root.glob("*.md")):
        if not path.resolve().is_relative_to(root):
            continue
        text = path.read_text(encoding="utf-8")
        result[path.name] = {"name": path.name, "text": text,
                             "version": hashlib.sha256(text.encode("utf-8")).hexdigest()}
    return result
```
### 4.2.2 片段切分与原文回读
直接用整篇万字指南去匹配一个小问题既低效又容易引入干扰，因此检索前通常需要将长文切分为较短的片段，再分别与问题比对。
切分粒度需要权衡片段过长时，大量无关内容会随之混入结果，片段过短时，又容易把理解一句话所必需的前提或限定条件截断在外面。
常见的切分方式包括按标题层级、按自然段或按固定长度切分
chunks 函数会为每个切分出的片段记录文件名、内容版本以及 [start, end) 字符区间，供后续精准定位。其固定窗口切分逻辑如下
```python
def chunks(docs, size=420, overlap=100):
    if not 0 <= overlap < size:
        raise ValueError("重叠量须小于片段长度")
    result = []
    for doc in docs.values():
        for start in range(0, len(doc["text"]), size - overlap):
            end = min(start + size, len(doc["text"]))
            result.append({"name": doc["name"], "version": doc["version"],
                           "start": start, "end": end, "text": doc["text"][start:end]})
            if end == len(doc["text"]):
                break
    return result
```
固定字符窗口难免会从句子中间断开，也可能把同一主题的说明拆散到相邻片段中。
指南里关于杭州东站出口的介绍与地铁线路说明紧挨在一起，却未必刚好落进同一个命中片段。实验 4-1 会同时展示命中片段及其周边原文，直观呈现这种边界差异。针对这一问题，一种实用策略是**先用片段定位，再围绕位置回读**初次检索命中“杭州东站”帮系统锁定了大致位置，再向前后扩展读取周边关于站名与线路的完整段落，就能准确回答不同线路是否停靠同一处
![环境配置1](./images/4-1.png)
![环境配置1](./images/4-1res.png)
两种检索方式都找到了龙井村相关内容，但排名不一样。尤其是语义检索，将真正介绍龙井村的片段排到了第一位。
![环境配置1](./images/4-1res2.png)
换成日常语言提问：想去杭州看看茶叶怎么种出来，也想尝尝当地的茶，这次没有直接使用龙井村这个名称，而是换成了日常表达。
用户想表达的是：看茶叶怎么种植 → 对应龙井村周边的茶园，品尝当地的茶 → 对应龙井村附近的品茶体验。
Embedding 能够根据这些表达之间的语义联系，把这段原文排到第一位，而BM25 则没有成功把目标片段排进前三名该实验体现了语义检索的价值。
替换为自己的提问：我想在杭州找一个能了解运河生活的地方
![环境配置1](./images/4-1res3.png)
Embedding 能够根据这些表达之间的语义联系，BM25则把苏州片段放在第一明显效果没有Embedding好
保持问题与资料不变，同时对比词项、向量、RRF 融合与重排四种模式：
![环境配置1](./images/4-1res4.png)
查看是否找到龙井村及茶文化相关段落；只提到茶名的餐饮介绍未必能回答参观地点的问题，BM25 找到了包含龙井村内容的文本片段，Embedding 也找到了龙井村相关片段。两种方法返回的排名并不完全一致，融合和重排序则尝试进一步调整候选结果的位置。
![环境配置1](./images/4-1res5.png)
根据图图4-1res5日常语言表达：想去杭州看看茶叶怎么种出来，也想尝尝当地的茶。BM25第一名是杭州语言、交通等内容，Embedding第一名是龙井村、茶树、九溪十八涧相关内容虽然用户没有直接说龙井村，但系统识别出了茶叶种植和品茶体验之间的语义联系，RRF综合BM25和Embedding的排名，尝试得到一个更全面的候选顺序Reranker重排序后第一名是龙井村、茶树、九溪十八涧相关内容说明它进一步把与用户实际需求更相关的文本排到了前面。

执行原文回读时，程序还必须同步核对文档版本。如果源文件在检索之后发生了修改，旧片段记录的字符区间就已失效，此时必须拒绝拼接并提示重新检索
```
def read_source(directory, name, version, start=0, end=None):
    doc = documents(directory).get(name)
    if doc is None:
        return {"ok": False, "error": "source_not_found"}
    if doc["version"] != version:
        return {"ok": False, "error": "source_changed", "hint": "资料已更新，请重新检索。"}
    length = len(doc["text"])
    if end is None:
        end = min(start + 2000, length)
    if (type(start) is not int or type(end) is not int
            or not 0 <= start < end <= length or end - start > 2000):
        return {"ok": False, "error": "invalid_range", "length": length,
                "hint": "按检索命中的字符位置回读，每次最多 2000 字符；end 不包含在范围内。"}
    return {"ok": True, **doc, "text": doc["text"][start:end],
            "start": start, "end": end, "length": length, "partial": start > 0 or end < length}
```
参数 start 与 end 指定了原文中的半开字符区间，单次回读最多返回 2000 个字符，并通过布尔字段 partial 明确告知模型本次是否只读取了文档的一部分。
需要注意的是：文件版本变化，旧的字符区间也就不再有效，切分与回读共同决定了最终送入模型的正文规模。回读能够补齐散落在周边的条件，同时也会占用更多上下文空间。若多个命中片段的区间彼此重叠，可以合并为一次连续回读以减少冗余。若相关内容分散在同一篇长文相距较远的位置，则仍需分别读取。
### 4.2.3 词项检索与候选排序
切分好片段后，先用查询词“杭州东站地铁”去指南中寻找交通说明。最直观的方法是比较查询词与各个片段共有多少相同词项。将连续中文拆分为相邻双字，英文按单词切分，并在查询与片段两侧保持相同规则。
在实现上，我们可以直接调用 rank_bm25 库提供的 BM25Okapi，无需从头手写打分公式。knowledge.py 中的 rank_lexical 负责统一切词、计算得分，并将分数对应回各自的片段记录
```
def rank_lexical(candidates, query):
    """由现成 BM25 组件评分，将结果与原来的来源记录对应。"""
    corpus = [terms(item["text"]) for item in candidates]
    query_terms = set(terms(query))
    if not query_terms or not any(corpus):
        return []
    scores = BM25Okapi(corpus).get_scores(list(query_terms))
    # 无共同词项的片段不进入词项候选；分数本身不是相关概率。
    scored = [{**item, "score": float(score)}
              for item, words, score in zip(candidates, corpus, scores)
              if query_terms.intersection(words)]
    return sorted(scored, key=lambda item: -item["score"])
```
search 函数将上述文档读取、切分与排序串联成统一入口，默认采用 BM25，同时预留了 ranker 参数以便后续无缝替换其他排序方法
```
def search(directory, query, limit=3, size=420, overlap=100, ranker=None):
    if not query.strip() or not 1 <= limit <= 10:
        raise ValueError("查询不能为空，候选数量为 1 到 10")
    candidates = chunks(documents(directory), size, overlap)
    # 默认只用词项检索；加入其他排序器不改变工具协议。
    ranking = (ranker or rank_lexical)(candidates, query)
    return ranking[:limit]
```
## 4.3 语义检索与有据回答
面对意思相近但用词几乎不重合的情况，单纯依赖词项匹配很容易漏掉关键资料。本节保持原有的读取、切分与回读接口不变，先引入向量表示与融合重排来改善候选质量，再回到完整问答中让助手基于检出的依据作答。
### 4.3.1 语义表示与向量检索
**语义检索**借助经过训练的文本编码模型，从含义层面而非字面重合度来比较内容用编码器将一段文本映射为一串固定长度的实数向量，称为**嵌入（Embedding）**再通过计算查询向量与片段向量之间的接近程度来排序
将查询文本与候选片段分别编码为非零向量 *q* 和 *d* 后，通常采用余弦相似度来衡量它们的方向接近程度：
sim(*q*, *d*) = (*q* · *d*) / (‖*q*‖₂ ‖*d*‖₂)
```
Sentence Transformers 库完成编码与相似度检索：SentenceTransformer 用于加载编码器，encode 用于生成向量，util.semantic_search 用于查找最相近的候选。retrieval.py 对候选列表 candidates 和问题 query 的核心处理如下：
 def rank(candidates, query):
        if not candidates:
            return []
        texts = tuple(item["text"] for item in candidates)
        question = QUERY_PREFIX + query
        check_length(encoder.tokenizer, [question], encoder.max_seq_length)
        vector = encoder.encode([question], normalize_embeddings=True, convert_to_tensor=True,
                                show_progress_bar=False)
        hits = util.semantic_search(vector, embeddings(texts), top_k=len(candidates))[0]
        dense = [{**candidates[hit["corpus_id"]], "dense_score": float(hit["score"])} for hit in hits]
        if mode == "dense":
            return dense
        pool = fuse([rank_lexical(candidates, query)[:window], dense[:window]], limit=2 * window)
        if mode == "hybrid":
            return pool
        documents = [item["text"] for item in pool]
        check_length(cross.tokenizer, [query] * len(pool), 512, documents)
        # 小批次降低 CPU 内存峰值，仍用同一个模型逐对评分。
        results = cross.rank(query, documents, batch_size=2, show_progress_bar=False)
        return [{**pool[item["corpus_id"]], "rerank_score": float(item["score"])} for item in results]
```
normalize_embeddings=True 会自动将输出向量归一化为单位向量，从而直接按内积完成余弦相似度排序。QUERY_PREFIX 则是所选编码模型要求的查询专属前缀，文档正文一侧不加该前缀。查询与文档必须使用配套的编码模型和格式，即便两个不同模型输出的向量维度恰好相同，它们所在的向量空间也无法直接比较。
### 4.3.2 候选融合与重排
词项检索对专有名词、站名和编号这类精确字面线索十分敏感，向量检索善于捕捉换种说法后的语义关联，工程实践中常将两路检索分别拉回候选，再把结果合并起来。
**倒数排名融合（RRF，Reciprocal Rank Fusion）**巧妙地避开了分数尺度差异：它只看候选在各路检索中的名次，名次越靠前贡献越大，再将同一候选在各路获得的贡献累加起来作为综合得分
score(*d*) = Σ<sub>*r*</sub> 1 / (*k* + rank<sub>*r*</sub>(*d*))
其中 *d* 表示候选片段，*r* 表示不同的检索路径，名次 rank 从 1 开始计算（若候选未进入某一路结果，则该路不贡献分数），常数 *k* 用于平滑名次差异，而非候选数量
按来源身份合并不同检索路径的候选。
```
def fuse(rankings, k=60, limit=3):
    scores, items = {}, {}
    for ranking in rankings:
        seen = set()
        for rank, item in enumerate(ranking, start=1):
            key = (item["name"], item["version"], item["start"], item["end"])
            if key in seen:
                continue
            seen.add(key)
            items[key] = item
            scores[key] = scores.get(key, 0) + 1 / (k + rank)
    keys = sorted(scores, key=scores.get, reverse=True)[:limit]
    return [{**items[key], "fusion_score": scores[key]} for key in keys]
```
完成候选融合后，还可以进一步把问题与每个候选片段两两配对，交由专门的排序模型联合读取并重新打分排序这就是重排，由于模型同时看到了问题和候选全文，往往能更精细地判断两者的相关性。
融合负责把不同线索找到的候选汇总到一起，重排负责对选出的候选精排先后。需要牢记，如果回答所必需的原文一开始就没进入任何一路候选，重排也无法从其他片段中将其补出来。
实验4-1不同说法能否找到同一款资料
用资料里的名称和日常说法分别提问，比较关键词与向量检索找到的原文。再加入重排，检查有关片段是否进入前列。页面同时保留命中位置及附近原文，直接核对这些内容能否回答问题
### 4.3.3 证据核对与继续检索
无论通过词项还是语义找到了相关片段，候选相关都不等于已经凑齐了回答所需的完整证据，检索排序之后，必须对照用户问题检查现有材料还缺少哪些必要信息，再决定是直接作答还是发起新一轮查询。继续检索的目的在于补充缺失的事实，而不是机械重复。如果连续几次返回的都是同一段正文，再多查也无法凭空生出新信息。
### 4.3.4 检索工具与回答生成
register_knowledge 沿用第 2 章的工具登记表，注册查询与回读两个入口：
```
def register_knowledge(registry, directory, ranker):
    registry.add("search_knowledge", search_description, search_schema,
                 bind_search(directory, ranker))
    registry.add("read_source", read_description, read_schema,
                 bind_read_source(directory))
```
assemble 会依据配置加载这两个工具。模型通过工具定义知晓它们的用途和参数，执行结果照常经由既有循环写回消息列表，无需为检索单起一套循环。
实验 4-2 让回答有据可查
让助手回答杭州东站的出口与线路问题，逐项核对回答及实际读到的原文。再询问明天开放的安检口与准确排队时长，观察它是否说明资料的边界。使用同一工具接口换成重排检索，继续比较取得的依据与回答。
![环境配置1](./images/4-2-1.png)
![环境配置1](./images/4-2-1res.png)
继续追问资料的边界该测试专门询问“明天开放的安检口与准确排队时长”这类静态指南无法提供的实时信息，用于检验助手能否如实说明未知，而不是把“建议提前预留时间”改写成确定的排队分钟数.
![环境配置1](./images/4-2-2.png)
![环境配置1](./images/4-2-2res.png)
使用上一实验的检索方法仍运行同一个旅行助手，仅将底层排序器切换为融合加重排。横向对比两次运行时，需同步核对模型发出的查询词与实际读到的原文。由于模型可能自主构造不同的查询词，不能把全部回答差异简单归因于排序算法。实验 4-1 固定了查询词，适合单独评估检索本身，本实验则用于检验端到端的问答表现。
![环境配置1](./images/4-2-3.png)
![环境配置1](./images/4-2-3res.png)
## 4.4 持久记忆的构建
### 4.4.1 记忆的内容与组织
智能体的记忆，指的是系统从过往交互中提炼保留、并在后续判断中重新调用的信息。按内容性质划分，研究中常将其分为三类：事实类信息称为语义记忆，具体经历称为情景记忆，可复用的操作方法称为程序性记忆。要区分会话记忆、条目记忆、图结构记忆、档案记忆*四种常见形态*。

**会话记忆**保存的是一次持续交互中的对话历史与任务状态，使助手能够衔接上文继续推进。若开启全新会话而未恢复这些记录，模型便无从得知此前确认过的要求。当然，也可以将历史记录持久化到磁盘，以便日后继续原会话

**条目记忆**将值得留存的信息拆解为一条条独立记录，使用时按当前问题按需检出。条目记忆可以长期留存，不同于只截留最近几轮消息的滑动窗口，但在积累增多后必须妥善处理重复记录与新旧冲突

**图结构记忆**借助关系网络将用户、行程与具体要求连接起来。顺着“用户 → 杭州行程 → 步行上限”的关系路径查找，就能把一条要求精确绑定到它所适用的对象上。这种结构非常适合涉及多用户、多任务交叉关联的复杂查询，但同时要求系统持续维护实体身份与关系的演变。

**档案记忆**则将同一对象的相关信息汇集成一份持续维护的结构化档案，例如用兴趣、步行上限等明确字段来刻画当前行程的要求。读取时可以直接拿到一组当前有效值，非常简洁。但在更新某个字段时，仍需留心保留原话的适用范围，避免把某次出行的临时要求误存为伴随终身的长期偏好。

### 4.4.2 偏好记录与适用范围
保存一条步行上限时，仅仅记下“3 公里”远远不够，系统还必须明确这条要求属于哪位用户、针对哪次行程，以及是依据哪句原话确认的。user_id 与 task_id 共同界定了用户和行程范围，field 指明偏好类别，value 保存具体取值，source 则记录原始确认依据。适用范围必须与数值绑定保存
注意同样地，一次具体旅行中的偏好也不应被随意拔高为对用户的长期标签。系统如实记录“这次喜欢茶文化”即可，不必由此过度推断用户的性格特征或体能水平。
### 4.4.3 确认、保存与跨会话读取
用户在对话中说明自己喜欢茶文化、每天最多步行三公里，并希望之后重开新会话时，助手仍能记住这些要求来推荐地点，而不必每次重述。写入存储之前，先请用户核对助手是否理解准确。助手从用户原话中提炼出两条候选，清晰展示兴趣与步行上限，待用户逐项确认后再正式保存模型调用 propose_memory 提交候选并附上引用的本轮原话，再由 memory_review.py 向用户展示候选并接收确认结果。需要注意的是，外部指南里的介绍、对话中顺带提到的朋友偏好，以及模型自身的回复，均不能当作用户本人确认的要求写入记忆。
memory.py 中的 confirm 在同一数据库事务内先核对当前最新修订号是否与展示候选时一致，再追加新记录，避免并发覆盖：
```
def confirm(candidate, scope, expected_revision):
    validate(candidate, scope)       # 检查字段、范围和值，来源已在确认入口核对
    with database.transaction():
        current = latest_revision(scope, candidate.field)
        if current != expected_revision:
            raise RevisionConflict()
        append_revision(candidate, scope, current + 1)
```
写入完成后，字段值、原始出处、修订号与生效时间会一并留存，后续查询时则只挑出当前适用的记录
开会话后能顺利读回“三公里”，说明保存与读取链路已经连通。但如果用户的想法变了呢？接着在对话中提出“这次改为两公里，兴趣不变”，模型应当只针对步行上限这一字段提出修订候选，待用户确认后追加一条新修订记录，而原有的“茶文化”偏好继续原样保留。果用户彻底取消了步行距离限制，系统同样通过 confirm 追加一条修订记录，并将取值设为 None 来显式标记撤回，为什么撤回要追加一条 None 记录，而不是直接从数据库里删掉最新的那一行？原因在于，如果直接删掉“两公里”这条记录，此前留下的“三公里”就会重新成为最新记录，导致早已作废的旧要求重新生效。因此，读取函数会先找出当前适用的最新修订，再判断其是否为撤回状态。
实验4-3记忆怎样影响下一次建议：先确认自己喜欢茶文化，在新会话中请助手推荐地点。再把兴趣改为历史建筑，清空对话，重复相同的推荐问题。对照两次建议的理由与出处，检查未修改的步行要求是否保留。最后修改并撤回步行上限，确认它不再影响后续回答。
![环境配置1](./images/4-3-1.png)
![环境配置1](./images/4-3-1res.png)
### 4.4.5 有效时间与历史补录
现实使用中还会遇到补录旧记录的情况：如果后来把以前聊天中确认过的要求补录进数据库，就不能再简单以“谁最后写入”为准。
处理这类场景时，系统必须区分并同时记录两个时间：“何时写入数据库”与“要求从何时开始生效”。即时确认的新记录默认以当前时刻为生效时间，补录旧要求时则必须填入当初确认的原始生效时间，而不能把补录当天的日期当成要求更新的日期。
在查询实现上，current 先按有效时间区间筛选，再优先选择生效更晚、同生效时间下修订号更大的记录，而 latest_revision 则专门读取最后一次写入的修订号，用于并发写入时的版本冲突检查。
## 4.5 知识与记忆的协同
### 4.5.1 依据与要求的共同使用
两次推荐面对的是完全相同的指南资料和相同的问题，唯一改变的是用户已确认的兴趣偏好。当偏好为“茶文化”时，助手会从指南中检索茶树、品茶等段落作为推荐依据。当偏好改为“历史建筑”后，助手必须重新检索支撑历史建筑的地点资料，而不能仅仅把原有回答开头的兴趣词机械替换掉。判重点应放在**选择理由与支持依据**上：为什么要推荐这个地方，哪一段原文支撑了这条理由，以及其余未改动的个人约束是否仍然得到遵守。
### 4.5.2 信息更新与输入刷新
往数据库或文件里写入新内容，并不会自动改变此前已经组装好的消息对象一次真正生效的信息更新包含两步：先更新底层存储，再在下一次调用前重新获取并刷新输入。
```
def refresh_evidence(messages, directory):
    """在提交新输入前移除已失效的工具证据，完整历史保持原样。"""
    view = copy.deepcopy(messages)
    latest = documents(directory)
    calls = {}
    for message in view:
        for call in message.get("tool_calls") or []:
            calls[call["id"]] = call["function"]["name"]
        if message["role"] != "tool":
            continue
        tool = calls.get(message.get("tool_call_id"))
        if tool not in {"search_knowledge", "read_source", "read_archive"}:
            continue
        try:
            result = json.loads(message["content"])
            # read_archive 可能回读了此前的检索工具结果。
            evidence = json.loads(result["text"]) if tool == "read_archive" else result
        except (KeyError, TypeError, ValueError):
            continue
        if not isinstance(evidence, dict):
            continue
        items = evidence.get("hits", [evidence])
        stale = [item["name"] for item in items if isinstance(item, dict)
                 and "name" in item and "version" in item
                 and latest.get(item["name"], {}).get("version") != item["version"]]
        if stale:
            message["content"] = json.dumps({
                "ok": False, "error": "source_changed", "sources": sorted(set(stale)),
                "hint": "这些资料已更新或删除，请重新检索并回读；旧结果不再作为当前依据。",
            }, ensure_ascii=False)
    return view
```
refresh_evidence 会按工具调用标识定位先前的检索与回读结果，逐一比对文件当前版本，一旦发现源文件已变，就在输入副本中将其替换为重新检索提示核查从第 3 章归档中回读出来的旧资料，防止过期正文绕过版本校验重新混入输入。
harness.py 中的 build_input 将资料版本刷新、记忆读取与预算组装串联成统一入口
```
def build_input(history):
    view = refresh_evidence(history) if config.knowledge else history
    if config.memory:
        return build_with_memory(view, state)
    return builder.build(view, tools)  # 统一检查预算并选择消息
```
每次调用模型前，程序只需先调用 build_input 生成最新视图，再交给原有的模型客户端发送请求。
### 4.5.3 结果检查与问题定位
当检索与记忆同时接入系统后，一旦最终回答不理想，排查的第一步是先明确本题究竟需要哪些必要依据，再沿着“来源 → 候选 → 实际输入 → 回答”这条完整链路逐段定位。只有先查明信息究竟是在哪一环遗漏或被误用，才能有针对性地调整。如果检索阶段根本没把关键条款找出来，单纯更换更强的生成模型也无济于事。横向比较两组不同组件配置时，必须严格保持任务、资料库、模型与输入预算一致，并核对实际触发的工具调用记录。如果某一组中途调用了网页搜索补齐了缺失信息，就不能把效果提升全盘归功于本地检索改进。在小规模自测阶段，建议逐题记录变化与通过项数，同时留意调用次数与输入长度，避免把少量样本上的波动直接当成普遍规律。
### 4.5.4 增加一种资料来源
掌握了上述流程后，你完全可以把这套机制用到自己身边的真实资料上，例如接入一份活动通知或交通公告。先想清楚希望助手回答哪些问题，再准备好支撑这些问题的文本文件。只需将文件放进指定资料目录，即可直接复用现有的读取、切分、检索与回读链路，无需改动一行行动循环代码
扩展设定三项明确的验收条件：一是能够准确找出并说明新公告的规定，二是原有资料仍可正常检索且不会与新来源混淆，三是遇到超出公告范围的问题时能够如实指出缺少依据。最后试着改动新公告中的一条规则，确认下一次检索与回答立刻采纳了更新后的内容。至此，一项新资料来源就沿着既有架构完成了接入、运行与验证的完整闭环。
