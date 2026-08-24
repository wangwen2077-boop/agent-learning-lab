# 实习项目：Agent 应用开发学习仓库

> 目标：对标「Agent 应用开发实习生」岗位要求，从零开始构建具备任务执行能力的
> Agent 数字员工系统，同时系统学习 Python、后端工程与 AI Coding 工作方式。

## 学习路线

| 阶段 | 内容 | 交付物 |
|---|---|---|
| 0. Git + 仓库规范 | Git 基础、GitHub、Python 环境 | 规范化仓库（本阶段） |
| 1. Python 基础 | 语法、数据结构、函数、类、异常、logging | 命令行小工具 |
| 2. 后端 + FastAPI | HTTP/REST、FastAPI、pytest、SQLite | 任务管理 API 服务 |
| 3. LLM + 最小 Agent | LLM API、Function Calling、ReACT 循环 | 命令行最小 Agent |
| 4. 完整 Agent 系统 | Skills 体系、渐进式上下文、Planning、Multi-Agent | 数字员工 demo |
| 5. 仓库打磨 + 简历 | README、测试、CI、简历 | 可投递的仓库 + 简历 |

详细计划见 [docs/learning-roadmap.md](docs/learning-roadmap.md)。

## 目录结构

```
.
├── README.md              # 项目说明
├── docs/                  # 文档（学习路线、设计文档）
└── .gitignore             # 忽略不需要纳入版本控制的文件
```

后续阶段会逐步加入 `app/`（Python 源码）、`tests/`（测试）等目录。

## 技术栈计划

- Python 3.x + FastAPI（后端）
- OpenAI 兼容的 LLM API（模型接入）
- Git + GitHub（版本管理与开源仓库）
- Codex / Claude Code（AI 协作开发）

## Git 规范

- 提交信息使用 [Conventional Commits](https://www.conventionalcommits.org/) 风格：
  `type: 描述`，例如 `feat: 新增工具调用模块`
- 每个功能在独立分支开发，完成后合并回 `main`
- 提交粒度：一次提交只做一件事
