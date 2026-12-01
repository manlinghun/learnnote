# 从0构建Claude Code



* 阶段1，循环基础
  * Agent Loop 智能体循环
  * Tool Use 工具使用
* 阶段2：规划与知识
  * TodoWrite 计划先行
  * subagent 子智能体
  * Skills 技能加载
  * Compact 上下文压缩
* 阶段3：持久化
  * Tasks 任务系统
  * Background 后台任务
* 阶段4：团队协作
  * Teams 智能体团队
  * Protocols 团队协议
  * Autonomous 自治智能体
  * Worktree 隔离执行


## 1. Agent是模型，代码是Harness

1. Agent是学出来的，不是编出来的

### 1.1. 模型（Agent）

* 做决策
* 做推理
* 有智能
* 有目标感

### 1.2. 代码（Harness）

* 提供工具
* 提供知识
* 管理上下文
* 执行决策

Harness = Tools(工具，给agent一双手) + Knowledge（知识，给Agent领域专长） + Observation（观察，让agent看到环境状态） + Action（行动接口，让agent决策生效） + Premiessions（权限，给agent安全边界）

## 2. Agent Loop 智能体循环

agent核心运行模式 ： 一个循环 + 一个工具 + 一个退出条件 = 一个智能体

### 2.1. 问题

LLM能推理代码，但碰不到真实的世界：不能读文件、不能跑测试、不能跑测试

没有循环时，然就是那个循环：问LLM->LLM写代码->人手动复制跑代码->报错->人复制报错给LLM->LLM改代码->人又手动复制跑代码->报错->...

Agent = 让LLM自动调用工具并获取反馈

人工循环 -> 自动循环

### 2.2. Agent Loop 流程图

User prompt -> LLM -> Tool execute -> tool_result将结果返回给LLM

一个退出条件控制整个流程

stop_reason = "tool_use" -> 继续循环，执行工具，收集结果，返回LLM

stop_reason = "end_turn" -> 结束循环，模型认为任务完成，返回最终文本给用户

### 2.3. 数据结构

messahes = [] 累积式消息列表

* user: 创建 HelleWorld.java
* assistant: 调用bash: echo ...
* user: tool_result: "(成功)"
* assistant：调用bash: java ...
* user: tool_result: "Hello World!"
* assistant: "文件已创建并运行成功"

每轮对话，列表不断增长  这就是Agnet的记忆

### 2.4. 代码解析

#### 2.4.1. 工具定义 -- Tools

~~~python
TOOLS = [{
    "name": "bash",
    "description": "Run A shell program",
    "input_schema": {
        "type": "object",
        "properties": {
            "command": {"type": "string"}
        },
        "required": ["command"]
    }
}]
~~~
告诉LLM 有一个叫bash的工具，这个工具需要一个参数command

#### 2.4.2. 工具执行 -- run_bash

~~~python

def run_bash(command: str) -> str:
    # 安全过滤：危险命令拦截
    dangerous_commands = ["rm -rf /", "shoutdown", "sudo",...]
    if any(cmd in command for cmd in dangerous_commands):
        return "Dangerous command detected"
    
    # 执行命令
    process = subprocess.run(command, shell=True, capture_output=True, text=True,Timeout=120)

    # 返回结果
    return (process.stdout+process.stderr).strip()[:50000]

~~~

#### 2.4.3. 核心循环 —— 发请求 * 追加响应 * 判断退出条件 * 执行工具 * 追加结果 * 继续循环

~~~python
def agent_loop(messages):
    while True:
        # 1. 将消息和工具一起发送给 LLM
        response = client.messages.create(
            model=MODEL,
            system=SYSTEM,
            messages=messages,
            tools=TOOLS,
        )

        # 2. 追加助手响应
        messages.append({
            "role": "assistant",
            "content": response.content
        })

        # 3. 判断退出条件：不调用工具就结束
        if response.stop_reason != "tool_use":
            return

        # 4. 执行每个工具调用，获取工具结果
        results=[]
        for block in response.content:
            if block.type == "tool_use":
                output = run_bash(block.input["command"])
                results.append({
                    "type": "tool_result",
                    "tool_call_id": block.id,
                    "content": output
                })
    
        messages.append({
            "role": "assistant",
            "content": results
        })

        # 回到循环
~~~

### 2.5. 核心要点

1. while循环：持续执行到任务结束
2. 工具调用：LLM决定何时调用什么工具，获取结果
3. stop_reason：退出判断--简单而强大

## 3. Tool Use 工具使用

理解如何给Agent扩展工具

加一个工具 = 加一个haandler

### 3.1. 问题 只有bash?

#### 3.1.1. 具体对比

1. cat log.txt
   1. 文件10w 行
   2. 全部输出塞到消息列表
   
导致上下文窗口爆炸

1. read_file(path,limit=1000)
   1. 截断文件 1000行  
   2. 输出截断到50k
   
安全可控

#### 3.1.2. 解决方案
    
    给每个操作定义专用工具

* bash
* read_file 读文件
* write_file 写文件
* edit_file 编辑文件

### 3.2. Tool Dispatch 架构图

User prompt -> LLM -> Tool Dispatch

![](img/buildClaudeCode/2026-05-11-22-38-56.png)


### 3.3. 核心设计

#### 3.3.1. Dispatch Map 字典分发

就是一个python字典，key是工具名，value是工具handler


#### 3.3.2. 工具选择

LLM怎么知道该使用哪个工具

在schema 的 description 字段

描述写得越清晰，LLM的选择就越准确


### 3.4. 代码解析

#### 3.4.1. 路径沙箱

~~~python

def safe_path(p: str) -> Path:
    # 绝对路径
    path = (WORKDIR/p).resolve()
    # 校验边界，防止读取到其他数据
    if not path.is_relative_to(WORKDIR):
        raise ValueError(f"Path is not relative to WORKDIR:{p}")
    return path

~~~

#### 3.4.2. 三个新工具

1. read_file
~~~python
def read_file(path, limit=None):
    # 读取
    text = safe_path(path).read_text()
    lines = text.splitlines()
    # 行数限制
    if limit and limit < len(lines):
        lines = lines[:limit]
    # 截断返回
    return "\n".join(lines)[:50000]

~~~
2. write_file
~~~python
def write_file(path, text):
    fp=safe_path(path)
    fp.parent.mkdir(parents=True, exist_ok=True)
    fp.write_text(text)
    return f"File {fp} written {len(text)} bytes"
~~~
3. edit_file
~~~python
def edit_file(path, old_text,new_text):
    fp=safe_path(path)
    content = fp.read_text()
    if old_text not in content:
        return "Old text not found in file"
    # 查找+替换（仅首次出现）
    fp.write_text(content.replace(old_text,new_text,1))
~~~

#### 3.4.3. 工具注册 -- TOOL_HANDLERS + TOOLS

1. 分发字段 
~~~python
TOOL_HANDLERS = {
    "read_file": read_file,
    "write_file": write_file,
    "edit_file": edit_file,
    "bash": run_bash,
}
~~~

2. JSON Schema (告诉LLM)
~~~python
TOOLS = [
    {name: "read_file", description: "Read a file", ...}
    {name: "write_file", description: "Write a file", ...}
    {name: "edit_file", description: "Edit a file", ...}
    {name: "bash", description: "Run a bash command", ...}
]
~~~

#### 3.4.4. 循环本身

~~~python

 for block in response.content:
    if block.type == "tool_use":
        # 选取工具
        handler = TOOL_HANDLERS.get[block.name]
        output = handler(**block.input)
        results.append({
            "type": "tool_result",
            "tool_call_id": block.id,
            "content": output
        })
~~~

## 4. TodoWrite

一个没有计划的Agent会漫无目的，也是Agent从能做事到能做好事的关键一步

让Agent能自我管理任务

### 4.1. 问题

对话越长，工具结果不断填充上下文，系统提示的影响力逐渐被稀释

解方案 给Agent一个Todo清单工具

### 4.2. 架构图

![](img/buildClaudeCode/2026-05-11-23-07-36.png)

### 4.3. 数据结构

1. id
2. 描述
3. 状态：待办[ ]、进行中[>]、完成[X]

同一时间只能一个任务处于进行中


### 4.4. 代码解析

1. TodoManager.update

~~~python

def update(self, items: list)->str:
    validated,in_progress_count = [],0
    for item in items:
        text = str(item.get("text")).strip()
        status = str(item.get("status","pending"))
        if not text:
            raise ValueError("Text is required")
        if status == "in_progress":
            in_progress_count += 1
    
    if in_progress_count > 1:
        raise ValueError("Only one task can be in progress")
    
    self.items = validated
    return self.render()
~~~


2. TodoManager.render
~~~python
def render(self)->str:
    if not self.items:
        return "No todos"
    lines = []
    for item in self.items:
        marker = {"pending": "[ ]", "in_progress": "[>]", "complete": "[X]"}[item["status"]]
        lines.append(f"{marker} #{item['id']}:{item['text']}")
    done = sum(1 for item in self.items if item["status"] == "complete")
    lines.append(f"{done}/{len(self.items)} done")
    return "\n".join(lines)
~~~

3. 工具注册

~~~python

TOOL_HANDLERS = {
    "todo": TodoManager.update
}

~~~


4. Nag RReminder

~~~python

def agent_loop(messages):
    rounds_since_todo = 0
    while True:

        used_todo = False
        for block in response.content:
            if block.type == "todo":
                used_todo = True
        
        rounds_since_todo = 0 if used_todo else rounds_since_todo+1

        if rounds_since_todo > 3:
            results.insert(0,{
                "type": "text",
                "text":"<reminder>Update your todos.</reminder>"
            })

~~~

## 5. Subagent 子智能体

通过子智能体，隔离上线文

大任务拆小 + 每个小任务干净上下文


### 5.1. 问题

随着agent工作时间越长，messages列表越来越大，

#### 5.1.1. 后果：

1. 上下文膨胀
   * API调用慢
   * 成本高
   * 接近窗口上限时，早起信息被截断或注意力衰减
2. 信息污染
   * 探索任务的中间输出干扰后续任务
   * Agent因为看到无关内容做出错误联想

#### 5.1.2. 解决方案

子智能体

### 5.2. 关键设计

#### 5.2.1. 工具权限分层

子智能体不能再生成子智能体，防止递归生层。无线嵌套

#### 5.2.2. 安全上限

子智能体不是 while True 循环，而是 for i in range(30)

子智能体跑偏或者死循环，不卡住父智能体


#### 5.2.3. 只返回摘要

子智能体只返回摘要，而不是完整内容，中间过程全部丢弃，父智能体上下文只增加一小段 tool_result


### 5.3. 代码解析

1. 运行子智能体

~~~python

def run_subagent(prompt: str)->str:
    sub_messages = [{"role": "user", "content": prompt}]

    for i in range(30):
        response = client.message.create(
            model=MODEL,
            system=SUBAGENT_SYSTEM,
            messages=sub_messages,
            tools=CHILD_TOOLS,
            max_tokens=8000
        )

        sub_messages.append({"role": "assistant", "content": response.content"})

        if response.stop_reasomon == "tool_use":
            break

        result = []

        for block in response.content:
            if block.type == "tool_use":
                handler = TOOL_HANDLERS.get(block.name)
                output = handler(**block.input)
                result.append({...})
        sub_messages.append({"role": "user", "content": result})

    return "".join(
        b.text for b in response.content if hasattr(b,"text")
    ) or "No output"
~~~

2. 父端循环

~~~python


def agent_loop(messages):
    while True:
        response = client.message.create(
            tools=PARENT_TOOLS,...
        )

        for block in response.content:
            if block.type == "task":
                output = run_subagent(block.input["prompt"])
            else:
                output = TOOL_HANDLERS.get(block.name)
                output = handler(**block.input)

~~~


## 6. Skill loading

如何让Agent在运行时动态获取新能力

按需注入领域知识，用到什么知识，临时加载什么知识



### 问题

将领域知识全写到system prompt中?

git规范、API设计、代码开发、数据结构设计

#### 后果

1. 成本浪费

2. 注意力分散

#### 解决方案

两层架构 目录+按需加载

1. System Prompt  -——> 技能目录
   * git： Git workflow heplers
   * code-review: Review checklist
   * test: Testing best practices

2. tool_result -——> 完整内容

~~~xml
   
   <skill mame="git">git workflow heplers full git instructions</skill> 
~~~

### 核心架构

1. Layer 1 - System Prompt 系统提示词

2. Layer 2 - tool_result 按需加载

### SkillLoader 核心设计

1. `__init__` 递归扫描SKILL.md 解析 frontmatter，存入字典
2. `get_descriptions()`，返回搜友技能的名称+描述、注入System Prompt
3. `get_content(name)`，按技能名称返回技能内容，`<skill>`标签包裹

### 代码解析
1. `__init__`

~~~python
class SkillLoader:
    def __init__(self, skills_dir: path):
        self.skills = {}
        for file in skills_dir.glob("SKILL.md"):
            text = file.read_text()
            meta, body = self._parse_frontmatter(text)
            name = meta.get("name",f.parent.name)
            self.skills[name] = {
                "meta": meta,"body": body
            }
~~~

2. `_parse_frontmatter`

~~~python

def _parse_frontmatter(self,text):
    match = re.match(r"^---\n(.*?)\n---",text,re.DOTALL)
    if not match:
        return {},text
    meta = {}
    for line in match.group(1).splitlines():
        key,value = line.split(":",1)
        meta[key.strip()] = value.strip()
    return meta,match.group(2).strip()

~~~

3. `get_descriptions`

~~~python

def get_descriptions(self):
    lines = []
    for name,skill in self.skills.items():
        desc = skill["meta"].get("description")
        lines.append(f"- {name}: {desc}")
    return "\n".join(lines)

~~~

4. `get_content`
~~~python
def get_content(self,name):
    skill = self.skills.get(name)
    if not skill:
        return f"No skill named {name}"
    return (
        f'<skill name="{name}">'
        f"\n{skill['body']}\n"
        f"</skill>""
    )
~~~

5. 集成 

~~~python
SYSTEM = f"""You are a coding agent.
Skills available:
{SKILL_LOADER.get_descriptions()}"""

TOOL_HANDLERS = {
    "bash":...,
    "read_file":...,
    "write_file":...,
    "edit_file":...,
    "todo":...,
    "task":...,
    "load_skill":lambda **kw: SKILL_LOADER.get_content(kw["name"])
}
~~~


## Context Compact 上下文压缩