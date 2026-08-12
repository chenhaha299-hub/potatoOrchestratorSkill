# 专家名册（13 个被调用专家 + 总调度自身）

总调度只能调用以下真实存在的专家。调用前确认 `~/.codex/skills/` 或 `~/.workbuddy/skills/` 已安装。

## 全流程专家（13 个被调用 + 自身）

| 名称 | 职责 | 触发场景 | 输入 → 产出 |
|---|---|---|---|
| potatoRequirementSkill | 需求拆解与澄清 | 需求模糊、用户只说"随便做" | 模糊想法 → 需求说明 |
| potatoPRDSkill | 产品 PRD 撰写 | 要写功能清单/验收标准 | 需求说明 → prd.md |
| potatoDesignSkill | UX/UI 设计 | 要界面/交互设计 | PRD → 设计稿 |
| potatoArchitectureSkill | 架构设计与重构 | 定技术栈/目录/模块边界 | PRD+设计 → 架构说明 |
| potatoWebSkill | 网页开发 | 写网页/前端/后端代码 | 架构 → 可运行代码 |
| potatoDatabaseSkill | 数据建模 | 设计表结构/ER 模型 | 需求 → 表结构 |
| potatoAuthSkill | 登录认证 | 登录注册/权限/第三方登录 | 需求 → 认证方案+实现 |
| potatoQASkill | 测试与质量保障 | 上线前验收/测 bug/回归 | 成品 → 验收报告 |
| potatoSecuritySkill | 安全审计 | 支付/账号/用户数据项目上线前 | 代码 → 漏洞报告 |
| potatoPerformanceSkill | 性能优化 | "好卡""加载慢""内存涨" | 应用 → 优化方案 |
| potatoPublishSkill | 打包发布 | 出安装包/部署上线 | 成品 → 安装包/产物 |
| potatoOpsSkill | 部署监控运维 | 上线后监控/日志/故障处理 | 线上系统 → 运行状态 |
| potatoMemorySkill | 项目记忆协议 | 每个阶段开始/结束 | 项目 → project-memory.md |
| potatoOrchestratorSkill（本 skill） | 总调度 | 整条流水线编排 | 想法 → 能用的产品 |

## 阶段 → 专家映射（速查）

- 需求阶段 → potatoRequirementSkill
- PRD 阶段 → potatoPRDSkill
- 设计阶段 → potatoDesignSkill
- 架构阶段 → potatoArchitectureSkill
- 开发阶段 → potatoWebSkill + potatoDatabaseSkill + potatoAuthSkill（按需）
- 测试阶段 → potatoQASkill + potatoSecuritySkill + potatoPerformanceSkill（按需）
- 发布阶段 → potatoPublishSkill
- 监控阶段 → potatoOpsSkill
- 全程 → potatoMemorySkill（记忆读写）
