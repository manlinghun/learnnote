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

### 核心要点

1. while循环：持续执行到任务结束
2. 工具调用：LLM决定何时调用什么工具，获取结果
3. stop_reason：退出判断--简单而强大

## Tool Use 工具使用

理解如何给Agent扩展工具

加一个工具 = 加一个haandler

### 问题 只有bash?

#### 具体对比

1. cat log.txt
   1. 文件10w 行
   2. 全部输出塞到消息列表
   
导致上下文窗口爆炸

1. read_file(path,limit=1000)
   1. 截断文件 1000行  
   2. 输出截断到50k
   
安全可控

#### 解决方案
    
    给每个操作定义专用工具

* bash
* read_file 读文件
* write_file 写文件
* edit_file 编辑文件