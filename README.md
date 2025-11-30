[<title="README.md">]
```markdown
# 代码功能定位 Agent（基于 LangGraph）

本项目是一个使用 **LangGraph** 框架构建的 AI Agent，用于接收自然语言描述的需求和源代码压缩包，自动分析代码结构并输出结构化的功能实现定位报告。支持核心任务与加分项（动态测试生成与验证）。

---

## 📌 功能概述

- ✅ **接收 `multipart/form-data` 请求**，包含：
  - `problem_description`：自然语言描述的功能需求
  - `code_zip`：包含完整源码的 `.zip` 文件
- ✅ **自动生成结构化 JSON 报告**，指出各功能在代码中的实现位置（文件、函数、行号）
- ✅ **提供执行计划建议**（如 `npm install && npm run start:dev`）
- ⭐ **可选：动态生成并模拟执行单元测试**（加分项）

---

## 🧠 技术栈

- **LangGraph**：用于构建状态驱动的智能体工作流
- **FastAPI**：提供 RESTful API 接口
- **Python 3.10+**
- **正则表达式 + 启发式规则**：用于静态代码分析（可扩展为 AST 解析）
- **临时文件管理**：安全处理上传的 zip 包

---

## 🚀 快速开始

### 1. 安装依赖

```bash
pip install langgraph fastapi uvicorn python-multipart
```

> 注意：当前实现不依赖 LLM，纯规则驱动。如需增强分析能力，可集成 LLM（如 OpenAI、Claude）进行语义理解。

### 2. 启动服务

```bash
python agent.py
```

服务默认运行在 `http://localhost:8000`

### 3. 调用示例（使用 curl）

```bash
curl -X POST http://localhost:8000/analyze \
  -F "problem_description=创建一个多通道论坛API，支持创建频道、在频道中发消息、按时间倒序列出消息" \
  -F "code_zip=@your_code.zip"
```

### 4. 响应示例

```json
{
  "feature_analysis": [
    {
      "feature_description": "实现`创建频道`功能",
      "implementation_location": [
        {
          "file": "src/modules/channel/channel.resolver.ts",
          "function": "createChannel",
          "lines": "13-16"
        }
      ]
    }
  ],
  "execution_plan_suggestion": "要执行此项目，应首先执行 `npm install` 安装依赖，然后执行 `npm run start:dev` 来启动服务。",
  "functional_verification": {
    "generated_test_code": "const request = require('supertest');\n...",
    "execution_result": {
      "tests_passed": true,
      "log": "模拟测试执行成功 - 1 passing (2s)"
    }
  }
}
```

---

## 🧩 工作流设计（LangGraph）

```mermaid
graph TD
    A[extract_code] --> B[analyze_code]
    B --> C[generate_tests]
    C --> D[execute_tests]
    D --> E[format_output]
```

每个节点对应一个状态转换函数，确保流程清晰、可调试、可扩展。

---

## 🔒 安全说明

- 所有上传的 zip 文件均保存在临时目录，并在处理完成后立即删除。
- **当前版本未实际执行用户代码**，测试执行部分为模拟（避免沙箱逃逸风险）。  
  > 若需真实执行测试，请在隔离容器（如 Docker）中运行，并限制资源使用。

---

## 🛠️ 扩展建议

- 集成 **AST 解析器**（如 `ast` 模块或 `tree-sitter`）提升代码分析精度
- 接入 **LLM**（如 GPT-4）理解模糊需求并生成更准确的测试用例
- 支持更多语言（当前支持 TS/JS/Python 等常见后端语言）
- 添加 **分页支持** 的检测逻辑（针对“extra credit”要求）

---

## 📄 许可证

MIT License

---

> 💡 **提示**：本实现在无外部模型依赖下完成核心任务，适合部署在受限环境。如需更高准确率，建议结合 LLM 进行语义对齐。
```
