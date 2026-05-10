# AI Product Manager System

**自然语言驱动的智能软件工程工作流管理平台**

## 🎯 系统简介

AI Product Manager System（AI 产品经理系统）是一个本地化的 AI 辅助软件工程工作流管理系统。它将自然语言需求转化为结构化的技术计划，通过多角色 AI 评审确保质量和安全，然后智能分配给不同的代码执行器完成任务。

## 📦 项目结构

本仓库包含两个核心子项目：

| 子项目 | 角色 | 说明 |
|--------|------|------|
| [ai-agent-controller](./ai-agent-controller) | 🎛️ 控制器 | 顶层编排器，负责评审调度、任务分类、安全检查、需求包生成、交付报告 |
| [ai-project-manager](./ai-project-manager) | 🔍 评审引擎 | 三角色评审管线（项目经理 → 技术评审 → 裁判），调用 GPT-5.5 |

## 🏗️ 架构概览

```
用户需求（自然语言）
        │
        ▼
┌──────────────────────────┐
│   ai-agent-controller    │  ← 控制器：编排、分类、安全检查
│   (agent.sh / webhook)   │
└──────────┬───────────────┘
           │ 调用评审
           ▼
┌──────────────────────────┐
│   ai-project-manager     │  ← 评审引擎：三角色 AI 评审
│   (run_review.sh)        │
│                          │
│  📋 项目经理 (PM)        │
│  🔍 技术评审 (TR)        │
│  ⚖️ 裁判 (Judge)         │
└──────────┬───────────────┘
           │ Judge Report
           ▼
┌──────────────────────────┐
│   任务分类与路由          │
│                          │
│  ✅ ready_for_aider      │ → Aider 自动执行（低风险）
│  📋 ready_for_codex      │ → Codex 交接文件（人工审查）
│  👁️ review_only          │ → 仅评审
│  🚫 blocked              │ → 安全拦截
└──────────────────────────┘
```

## 🚀 快速开始

```bash
# 克隆（含子模块）
git clone --recurse-submodules https://github.com/fangmingli330-rgb/AI-Product-Manager-System.git
cd AI-Product-Manager-System

# 评审模式
cd ai-agent-controller
./agent.sh "你的需求描述"

# 咨询模式（原始想法 → 结构化需求包）
./agent.sh --consult "你的原始想法"

# 启动本地 Web 服务
export AGENT_WEBHOOK_TOKEN="your-token"
./scripts/start_webhook.sh
# 然后打开 local_entry.html
```

## 🛡️ 安全边界

- ✅ 完全本地运行（127.0.0.1）
- 🚫 禁止真实交易、部署、.env修改、破坏性命令
- 🔒 高风险任务自动拦截，需人工确认
- 📋 Codex 任务仅生成交接文件，不自动执行

## 📄 系统演示

查看 [系统介绍演示文稿](./ai-agent-controller/docs/presentation.html)（HTML 格式，浏览器打开即可）。

## 📝 License

Private project.
