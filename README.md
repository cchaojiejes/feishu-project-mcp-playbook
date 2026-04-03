# Feishu Project MCP Playbook

一个配合飞书项目 MCP 使用的工单管理 skill。

它的目标很直接：让 AI 在操作飞书项目工单时，不必每次都从零开始查字段、查枚举、查角色，而是先复用你本地维护的业务上下文文件，再对缺失部分做实时查询。

## 这个 skill 解决什么问题

飞书项目接入 MCP 之后，AI 已经可以帮你创建、更新、查询和流转工单。  
但在真实团队里，很多空间都会有：

- 自定义字段
- 自定义角色
- 默认值和确认规则
- 固定的关联项、迭代、组件、负责人

如果没有额外的上下文沉淀，AI 往往还是会在每次对话里重复探索这些信息，导致：

- 反复查字段
- 反复问枚举
- 容易漏掉必填项
- 流转节点时容易忽略下一阶段的前置要求

这个 skill 的做法是，把这些知识沉淀成可维护的本地上下文文件，让 AI 先读上下文，再调用飞书项目 MCP。

## 适合谁用

- 在飞书项目里有较多自定义字段和流程的团队
- 想在 Claude Code、Codex CLI、Cursor、VSCode Copilot 等工具里接飞书项目 MCP 的用户
- 经常要建单、改字段、补排期、推流程的产品、项目、研发管理同学
- 希望把“自己团队怎么正确操作工单”沉淀成长期资产的人

## 依赖前提

这个 skill 不是独立工作的，必须搭配 `feishu-project` MCP Server 使用。

开始使用前，请先完成两件事：

1. 在飞书项目侧启用 MCP 并完成授权
2. 在你的 AI 工具中连接飞书项目 MCP

连接说明可参考：

- 官方文档：<https://project.feishu.cn/b/helpcenter/1ykiuvvj/wzb3ycsc>
- 本仓库摘要：[references/mcp-connection-setup.md](./references/mcp-connection-setup.md)

## 核心思路

这套 playbook 的核心不是“让 AI 记住所有业务”，而是让业务知识可以持续沉淀。

推荐维护一份或多份业务上下文文件，记录：

- 空间标识和业务别名
- 工作项类型
- 字段 key 与字段含义
- 角色 key 与负责人映射
- 默认建议值
- 必问字段与确认规则
- 常用枚举、关联项、用户缓存

这样 AI 在大多数场景下可以先命中本地上下文，只对缺口做 live query。

## 快速开始

1. 先连接飞书项目 MCP。
2. 将本 skill 放到你的技能目录中。
   - Codex 常见路径：`~/.codex/skills/feishu-project-mcp-playbook/`
3. 阅读 [references/business-context-template.md](./references/business-context-template.md)。
4. 在 `references/` 下新增你自己的空间上下文文件，例如：
   - `my-space-context.md`
   - `team-a-context.md`
5. 把该空间的字段、角色、默认值、确认规则、候选值填进去。
6. 开始在 AI 对话里使用这个 skill 管理飞书项目工单。

## 日常使用方式

这类场景都适合直接用：

- 创建工单
- 更新字段或角色
- 查询工单详情
- 维护排期
- 推进节点流
- 回查缺失必填项

推荐工作流：

1. 先确认当前会话里 `feishu-project` MCP 可用
2. 读取对应空间的业务上下文文件
3. 用 MCP 补齐缺失字段和实时数据
4. 执行创建、更新、查询或流转
5. 把本轮新发现的候选值回写到本地上下文文件

## 怎么定制成自己的版本

这份仓库本身不包含任何私有业务配置，只提供方法论和模板。

你需要根据自己的空间补齐：

- `project_key`
- `simple_name`
- 常用工作项类型
- 字段映射
- 角色映射
- 默认值
- 确认规则
- 枚举和关联项缓存

建议把“连接方式”和“业务上下文”分开维护：

- MCP 连接配置解决的是“AI 能不能访问飞书项目”
- 业务上下文文件解决的是“AI 是否理解你的字段体系”

## 仓库结构

```text
feishu-project-mcp-playbook/
├── SKILL.md
├── README.md
├── agents/
│   └── openai.yaml
└── references/
    ├── business-context-template.md
    └── mcp-connection-setup.md
```

## 相关文件

- [SKILL.md](./SKILL.md)：skill 主体说明与工作流
- [references/business-context-template.md](./references/business-context-template.md)：业务上下文模板
- [references/mcp-connection-setup.md](./references/mcp-connection-setup.md)：飞书项目 MCP 连接摘要

## 说明

这个 skill 更像一层“业务接入方法”，而不是开箱即用的自动化脚本。

如果你愿意持续维护自己的上下文文件，AI 会越来越懂你的空间配置，工单操作也会越来越快、越来越稳。
