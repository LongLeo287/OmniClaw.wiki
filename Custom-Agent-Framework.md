<div align="center">

# 🤖 Custom Agent Framework

> **Document Classification: Developer Guide**
> 
> The standard framework for creating an entirely new Department (Agent), equipping it with exclusive tools, and integrating it into the Master AI's routing network.

</div>

---

## 1. Agent Design Principles

Every Agent within AI OS CORP must strictly adhere to 3 rules:
1.  **Single Responsibility:** Each department focuses on one sole task (e.g., Image Generation ONLY, Translation ONLY).
2.  **Stateless:** Do not store garbage data in Global Variables. Once the task is completed, variables must be flushed.
3.  **Inherit BaseAgent:** Must be wrapped within the system's standard Class to allow uniform function calls by the Router.

---

## 2. Directory Structure Setup

To establish a new department (e.g., `Dept 99 - Image Generation`), create a directory following this standard:

```text
aios-local/
└── agents/
    └── dept_99_image/
        ├── __init__.py
        ├── agent.py        # Class inheriting BaseAgent
        ├── tools.py        # API/Local Model call functions
        └── prompt.md       # System Prompt defining persona
```

---

## 3. Standard Boilerplate Code

Open the `agent.py` file and deploy this framework:

```python
from core.base_agent import BaseAgent
from .tools import generate_image_tool

class ImageAgent(BaseAgent):
    def __init__(self):
        super().__init__(
            name="Dept 99 - Image Generation",
            role="Studio Image Expert",
            goal="Transform text prompts into hyper-realistic images",
            tools=[generate_image_tool] # Call a Tier-2 tool
        )
    
    def execute(self, task_input: str) -> str:
        # 1. Invoke Tools
        result_path = self.run_tool(task_input)
        
        # 2. Flush debris, free RAM
        self.teardown()
        
        # 3. Return Markdown payload to Master AI
        return f"![Requested Image]({result_path})"
```

---

## 4. Central Router Registration

After writing the Agent, you must declare it so the OS Kernel recognizes its existence. 
Open `core/router.py` and append the Agent's keywords to the routing function:

```json
{
  "intent": "generate_image",
  "trigger_keywords": ["draw", "generate image", "render"],
  "route_to": "Dept_99"
}
```
Reboot via the `aios` command, and you now have a powerful new employee!

<br>

**[⬅️ Back to English Home](Home)**