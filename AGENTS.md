# AGENTS.md

## Project — OFYAgent

Only For You AI Agent.

## 技术栈
- **Agent框架**: AgentScope (multi-agent orchestration)
- **可观测性**: OpenTelemetry (traces, metrics, logs)

## 项目结构

```
OFYAgent/
├── ofy/                  # Python agent 核心包
│   ├── __init__.py
│   ├── agent.py               # 核心 agent 类，基于 AgentScope
│   ├── config.py              # 配置管理（环境变量 + yaml）
│   ├── server.py              # API 服务层，前后端的唯一接触面
│   ├── tools/                 # 工具注册 + 实现
│   │   ├── __init__.py
│   │   └── registry.py        # 工具注册表
│   ├── memory/                # 记忆/持久化
│   │   ├── __init__.py
│   │   └── store.py           # 会话与长期记忆
│   ├── skills/                # 可复用技能（提示词/工作流模板）
│   └── telemetry/             # OpenTelemetry 封装
│       ├── __init__.py
│       └── tracing.py         # span 辅助、属性常量
├── ui/                        # 前端目录（预留）
│   ├── web/                   # Web UI
│   ├── tui/                   # 命令行 TUI
│   └── desktop/               # Electron/Tauri 桌面应用
├── main.py                    # CLI 入口
├── tests/                     # 测试（镜像源码结构）
├── docs/                      # 文档目录
├── .claude/                   # Claude Code 配置
│   ├── agents/                # 自定义 agent 定义
│   ├── skills/                # 项目技能
│   └── settings.json
├── AGENTS.md                  # 本文件
├── CLAUDE.md                  # 引用 AGENTS.md
├── Dockerfile                 # docker镜像文件
└── pyproject.toml
```

### 依赖方向

`ui/*` → API (`server.py`) → `ofyagent/`

前端不直接依赖 agent 核心模块，只通过 `server.py` 暴露的 API 通信。核心包单向对外，不反向引用前端。

## 架构设计
@docs/architecture.md

## 设计哲学
@docs/philosophy.md