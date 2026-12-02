# Agent 编程协作规约模板

复制到业务项目中，让 AI Agent 在长上下文、多人接力和长期演进中保持目标、代码、文档和验证一致。

## 使用

1. 将 `AGENTS.md` 和 `agent-spec/` 复制到项目根目录；项目已有规则时先比较合并，不直接覆盖。
2. 按需填写 `agent-spec/project-rules.md`，也可让 Agent 在工作中逐步核实补全，无需先填完整。

## 结构

| 文件 | 内容 | 加载方式 |
| --- | --- | --- |
| [AGENTS.md](AGENTS.md) | 核心规则：原则、任务分流、文档、验证、安全、技术底线 | 每轮必读 |
| [agent-spec/project-rules.md](agent-spec/project-rules.md) | 项目特有约束（填写模板） | 开始任务时查看 |
| [agent-spec/workflow.md](agent-spec/workflow.md) | 上下文发现、实施、审查、验证、文档格式、交接、产物交付 | 按需 |
| [agent-spec/standards/backend-java.md](agent-spec/standards/backend-java.md) | Java/Spring 结构、注释、数据库批量、日志、测试 | Java 项目 |
| [agent-spec/standards/frontend.md](agent-spec/standards/frontend.md) | Vue/React 结构、异步竞态、测试 | 前端项目 |
| [agent-spec/standards/api.md](agent-spec/standards/api.md) | 接口设计、响应、错误码、安全 | 涉及接口时 |

## 设计要点

- 一项大需求一份固定文档，小改动只记 CHANGELOG，避免文档膨胀。
- 最小必要实现，不为“以防万一”增加机制。
- 按影响选测，不默认全量回归。
- 后端多条记录必须批量处理，杜绝逐条数据库往返。

本仓库只维护规约文本，不生成自身的需求、计划或 changelog。规约文本不能保证模型长期稳定遵守，关键结果仍需审查。
