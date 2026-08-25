# 学习路线（2026-08 起）

目标：在明年秋招前，具备独立开发 Agent 数字员工系统的能力，并拥有一个
能展示工程能力的开源仓库。

假设：每天投入 2-4 小时；按三年制硕士、2028 届毕业倒排。

## 阶段 0：Git + 仓库规范（1-2 周）

- [ ] Git 基础：add / commit / branch / merge / push / pull
- [ ] GitHub 仓库创建与推送
- [ ] Python 环境：安装、venv 虚拟环境、pip
- [ ] 本仓库规范化（README / .gitignore / 目录结构）

## 阶段 1：Python 基础（4-6 周）

- [ ] 语法、数据结构、函数、类
- [ ] 异常处理、类型注解
- [ ] 标准库：os / pathlib / json / logging
- [ ] 交付物：命令行小工具（如任务清单）

## 阶段 2：后端 + FastAPI（4-6 周）

- [ ] HTTP 与 REST API 基础
- [ ] FastAPI 路由、请求/响应模型、参数校验
- [ ] 日志、异常处理、pytest 单元测试
- [ ] SQLite + SQLAlchemy（为 Memory 模块打基础）
- [ ] 交付物：任务管理 API 服务

## 阶段 3：LLM + 最小 Agent（4-6 周）

- [ ] LLM API 调用（OpenAI 兼容接口）
- [ ] Prompt 工程基础
- [ ] Function Calling / Tool 调用
- [ ] ReACT 循环：Thought → Action → Observation
- [ ] 交付物：命令行最小 Agent（Task → Planning → Tool → 输出）

## 阶段 4：完整 Agent 系统（6-8 周）

- [ ] Skills 体系：能力抽象、Skill Registry 注册/调度/组合
- [ ] 渐进式上下文管理（按任务阶段动态加载上下文）
- [ ] Planning 任务拆解
- [ ] 异常处理：重试 / 回滚 / 超时
- [ ] Multi-Agent 协作
- [ ] RAG 辅助检索（非核心）
- [ ] 交付物：数字员工 demo

## 阶段 5：仓库打磨 + 简历（3-4 周）

- [ ] README 完善（架构图、快速开始、示例）
- [ ] 代码重构、类型注解、测试补充
- [ ] CI（GitHub Actions）
- [ ] 简历：突出 Agent 系统设计与工程能力

## 阶段 6：实习申请 + 面试

- [ ] 投递 Agent 应用开发类实习
- [ ] 项目复盘：能讲清每个模块的设计与取舍
- [ ] Agent 系统设计面试题准备

---

## 每个阶段的验收标准

1. 交付物真实可运行，已提交进 Git
2. 能用一段话说清「我做了什么、为什么这么做」
3. 遇到问题能描述清楚，并借助 AI 工具解决

## 参考资料与升级目标（2026-08-25 确定）

策略：借鉴开源项目的思路，用最新框架复现核心内容，再升级扩展为自有项目。

参考项目（只读学习，不直接复制，不并入本仓库）：

- LangChain-ReAct-Agent：ReAct 循环、工具调用、模块化架构
  https://github.com/lhh737/LangChain-ReAct-Agent
- KnowledgeBase-RAG-LLM-System：文档加载、切分、向量库、检索问答
  https://github.com/lhh737/KnowledgeBase-RAG-LLM-System

### 需要掌握的核心内容

- RAG 管线：加载 → 切分 → 向量化 → 检索 → 生成
- ReAct 循环：Thought → Action → Observation
- 工具定义与调用、动态提示词、模块化架构、配置驱动

### 升级方向（对标 JD）

- [ ] Skills 体系 / Skill Registry（能力注册与动态调度）
- [ ] 渐进式上下文管理（按任务阶段动态加载上下文）
- [ ] Planning 任务拆解
- [ ] 异常处理（重试 / 回滚）
- [ ] Multi-Agent 协作
- [ ] 测试、日志、CI 等工程化完善
