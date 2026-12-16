# Task01：第 1 章 认识智能体（环境配置、Agent Loop 与旅行助手起步）

## 环境配置
现在github官方教程当中clone当前项目存入本地中，vscode打开项目进入指定目录创建虚拟环境
- **创建虚拟环境** 
![环境配置1](./images/envirnment.png)

-  **完成依赖安装**
![环境配置1](./images/envirnment1.png)

-  **完成依赖安装** 
![环境配置1](./images/envirnment3.png)

-  **.env文件编辑**完成模型、apikey、tavily等参数设置

## Agent Loop旅行助手搭建
**main.py**
### 1. 加载环境配置（load_config）

首先导入项目所需的 Python 模块，包括文件路径处理、环境变量读取、HTTP 请求以及 Tavily 搜索工具。

通过 `Path(__file__).resolve().parent` 获取当前 Python 文件所在目录，并使用 `load_dotenv()` 加载项目根目录下的 `.env` 文件。

```python
import json
import os
from datetime import datetime
from pathlib import Path
from urllib.error import HTTPError, URLError
from urllib.request import HTTPRedirectHandler, Request, build_opener

from dotenv import load_dotenv
from tavily import TavilyClient

ROOT = Path(__file__).resolve().parent


def load_config():
    load_dotenv(ROOT.parent / ".env")
    names = ("BOOK_BASE_URL", "BOOK_API_KEY", "BOOK_MODEL", "TAVILY_API_KEY")
    config = {name: os.getenv(name, "").strip() for name in names}
    missing = [name for name in names if not config[name]]
    if missing:
        raise ValueError("请在 .env 中填写：" + ", ".join(missing))
    return config
```
**学习总结：**
通过这种方式，可以将 API 地址、API Key 和模型名称等配置信息放在 `.env` 文件中，而不需要直接写在 Python 源代码里，提高了配置管理的灵活性，也有助于保护 API Key。

### 创建 documents 文件夹，放入A.md、B.md两份任务资料作为偏好与约束
#### 旅行偏好

以下为教学用的示例偏好，可以替换成自己的内容。

- 喜欢历史文化、博物馆和自然风景，希望了解当地文化。
- 不追求打卡数量，每天安排 2 到 3 个主要地点，留出休息时间。
- 主要乘地铁和公交，不自驾。
- 每天步行不超过 8 公里，长距离移动优先使用公共交通。
- 饮食以普通当地餐馆为主，避免需要长时间排队的网红店。
#### 行程约束

以下为教学用的示例约束，不是已预订的行程。

- 目的地：杭州，两日游，一人出行。
- 日期尚未确定，按普通非节假日规划；天气、当天开放与预约情况需要出发前确认。
- 第一天上午已到杭州，第二天下午 17:00 前返回龙翔桥附近取行李。
- 住宿位置以龙翔桥附近为规划起点，尚未订房。
- 总预算约 1500 元，包含一晚住宿、两天餐饮、市内交通和景点门票；不包含往返杭州的大交通。
- 如果某地点需要预约或可能闭馆，请给出备选安排，不声称已经查到余票或完成预约。

### 模型与工具接入
#### 实现`read_document()`函数完成读取相对路径
#### 实现搜索网页功能，设计函数`search_web()`通过工具Tavily检索，只给出原始搜索到的回答给模型
#### 定义tools完成工具说明包含多个字段name、desception、parameters、required，满足Schema规定条件
#### `call_model()`返回模型输出、`run_tool()`允许调用两个已经声明的工具`search_web()`、`read_document()`,完成检查参数执行、限定工具执行的次数，最后返回结果文本
### Agentloop实现
#### Agent Loop 核心循环

```python
def agent_loop(messages, model, run_tool, max_calls=6):
    for _ in range(max_calls):
        reply = model(messages)
        messages.append(reply)
        calls = reply.get("tool_calls") or []
        if not calls:
            return reply.get("content") or ""
        for call in calls:
            result = run_tool(call)
            # 工具结果通过调用 ID 对应到模型提出的请求。
            messages.append({
                "role": "tool", "tool_call_id": call["id"], "content": result,
            })
    raise RuntimeError("已达到模型调用上限")
```
**学习总结：**
实现一个简单的agentloop，可以理解agent如何进行工作，主要是限定次数、调用模型、工具、完成结果输出。
接受当前的上下文，调用模型模型选择是否调用工具，需要调用工具的话调用对应的工具，对应工具返回结果和参数给模型，再对当前上下文进行补充，模型再选择是否需要调用工具，达到调用上限次数，模型将这些调用工具结果总结生成回答。
**运行结果：**
![运行结果1](./images/result1.png)

![运行结果2](./images/result2.png)

![运行结果3](./images/result3.png)

![运行结果4](./images/result4.png)
### 工作流与智能体
学习总结：理解了什么是工作流和智能体，简而言之就是工作流根据预设定的规则来完成任务，而智能体则是根据设定的目标与执行的反馈让模型决定下一步如何工作，这就是二者之间的区别。
### 从运行循环到智能体系统
学习总结：理解了针对围绕模型组织输入、执行操作并控制运行的程序与支撑组件，共同构成了智能体运行系统，了解了工具的正常运行还依赖于相应的执行环境。
了解了基本概念MCP、skill如何帮助智能体完成工作的，当面对复杂的任务时运行系统统筹模型调用与工具执行，相关资料与任务指导按需进入上下文，执行结果再返回循环，成为后续判断的依据。
