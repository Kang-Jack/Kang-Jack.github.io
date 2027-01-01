---
layout: post
title: AuditAgent
order: 2
description: A lightweight local code review and security audit agent with Web UI, Docker deployment, and MCP service.
tags: [CSharp, ASP.NET Core, Microsoft.Extensions.AI, Next.js, React, TypeScript, Docker, MCP, SQLite, LLM Agent, Code Review, Security Audit, .NET, Personal Agent, Guardrail, Daily Tool]
img: AuditAgent-title-picture.png
tech: "C# · ASP.NET Core · Next.js · Docker · MCP"
links: '<a href="https://github.com/Kang-Jack/AuditAgent">GitHub</a>'
permalink: /projects/audit-agent/
repo: https://github.com/Kang-Jack/AuditAgent
---

C# · ASP.NET Core · Next.js · Docker · MCP
{: .meta}

<img src="{{ '/assets/img/auditagent-icon.png' | relative_url }}" alt="AuditAgent icon" width="160">

A **lightweight, local-first code review and security audit agent**. AuditAgent reviews the code on your own machine — including code generated locally by AI — against **audit requirements you define yourself**, using the model service of **whichever LLM provider you choose**. Use it through its **Web UI**, deploy it with **Docker**, or let another agent call it automatically over **MCP**.

<div style="background:#fff8e1;border-radius:6px;padding:12px 16px;margin:12px 0">
一个<b>轻量级、本地优先的代码审查与安全审查 Agent</b>。AuditAgent 在你自己的机器上审查本地代码——包括本地由 AI 生成的代码——审查依据是<b>你自己定义的审核要求</b>，模型服务则来自<b>你选择的任意大模型厂商</b>。你可以通过 <b>Web UI</b> 使用它，用 <b>Docker</b> 部署它，或者让其他 Agent 通过 <b>MCP</b> 自动调用它。
</div>

## Background

AuditAgent began as a hands-on practice project to investigate Microsoft's C# AI framework — the new agent platform from Microsoft (`Microsoft.Extensions.AI`, the agent abstractions, and MCP support in .NET). Building on it was the fastest way to learn how the platform really behaves.

At the same time, AI-assisted coding was becoming everyday practice, and agent output was growing faster and more complex than human review could comfortably follow. Out of daily work came a simple idea: **if an agent writes the code, an agent should audit every commit of it.** So we designed this tool for our own daily work — review each commit against rules we define, before it lands.

Since then, several companies have open-sourced similar tools aimed at teams and pipelines. Rather than compete there, we reshaped AuditAgent into something deliberately smaller: a **lightweight local tool that a personal agent — and its owner — can easily use**, focused on **code security** and, next, **agent skill security**. That is the project's roadmap: becoming the local, lightweight audit agent that sits beside your coding agent as its guardrail.

<div style="background:#fff8e1;border-radius:6px;padding:12px 16px;margin:12px 0">
<b>项目背景</b><br>AuditAgent 最初是一个动手实践项目，用来研究微软的 C# AI 框架——微软新的 Agent 平台（<code>Microsoft.Extensions.AI</code>、Agent 抽象，以及 .NET 对 MCP 的支持）。与此同时，AI 辅助编程正在成为日常，Agent 的产出越来越快、越来越复杂，逐渐超出了人工审查能从容跟上的速度。日常工作中由此产生了一个简单的想法：<b>如果代码是 Agent 写的，就应该由 Agent 来审查每一次提交。</b>于是我们为自己的日常工作设计了这个工具。此后，已有一些公司开源了面向团队和流水线的类似工具；与其竞争，我们把 AuditAgent 重新塑造成一个刻意更小的东西：一个<b>个人 Agent 及其主人都能轻松使用的轻量级本地工具</b>，聚焦于<b>代码安全</b>，以及下一步的<b>Agent Skill 安全</b>。这就是本项目的后续规划：成为坐在你的编码 Agent 旁边、为它充当安全护栏的本地轻量审核 Agent。
</div>

## What it audits

<img src="{{ '/assets/img/AuditAgent-security-audit.png' | relative_url }}" alt="Code security audit" width="640">

- **Code review** — correctness, maintainability, and consistency of local repositories, file by file or for a specific git commit snapshot, with per-file reports
- **Code security review** — security-focused audit rules (injection, credential handling, unsafe APIs, data exposure, and your own checklist) applied the same way
- **AI-generated code** — a lightweight maintenance pipeline for locally generated code: generate locally, audit locally, fix, repeat — before the code ever leaves your machine

<div style="background:#fff8e1;border-radius:6px;padding:12px 16px;margin:12px 0">
<b>它审查什么</b><br>• <b>代码审查</b>——本地仓库的正确性、可维护性与一致性，可逐文件审查，也可针对某个 git 提交快照审查，并生成逐文件报告<br>• <b>代码安全审查</b>——以同样方式执行安全导向的审核规则（注入、凭据处理、不安全 API、数据暴露，以及你自己的检查清单）<br>• <b>AI 生成代码</b>——为本地生成代码提供轻量级维护流水线：本地生成、本地审核、修正、重复——在代码离开你的机器之前完成
</div>

## Customizable Review Policy — Your Rules, as an Agent Prompt

**The code review policy is yours to define.** AuditAgent does not hard-code what "good code" means: the review policy is an **agent prompt** that you write, edit, and version yourself in the Web UI (Settings / Prompts), and select per audit — or pass by name over MCP (`promptName`) so automated callers choose the rule set explicitly. A security checklist, your team's coding standards, a compliance rule set, or a strict review for AI-generated code are all just different prompts on the same engine, stored locally in SQLite under your control.

<div style="background:#fff8e1;border-radius:6px;padding:12px 16px;margin:12px 0">
<b>可自定义的审查策略——你的规则，就是 Agent 提示词</b><br><b>代码审查策略由你来定义。</b>AuditAgent 不硬编码什么是「好代码」：审查策略就是一份由你自己在 Web UI（Settings / Prompts）中编写、编辑和版本管理的 <b>Agent 提示词</b>，每次审查时选择使用，或通过 MCP 按名称传入（<code>promptName</code>），让自动化调用方显式选定规则集。安全检查清单、团队编码规范、合规规则集，或针对 AI 生成代码的严格审查，都只是同一套引擎上的不同提示词，本地存储在 SQLite 中，由你掌控。
</div>

## How it works

<img src="{{ '/assets/img/AuditAgent-architecture-diagram.png' | relative_url }}" alt="AuditAgent system architecture">

<img src="{{ '/assets/img/AuditAgent-guardrail-pipeline.png' | relative_url }}" alt="Agent guardrail pipeline">

- **CodeRepo workspace** — all audit operations run inside `CodeRepo/`: repositories in `CodeRepo/repos/`, commit snapshots in `CodeRepo/checkouts/{sha}/`, audit output (JSON per file + `status.json`) in `CodeRepo/review-report/`. The backend is constrained to this folder, and its file/git tools are read-only
- **Web UI** — pick a folder from the file tree, choose or edit the audit prompt, run the review, read the results; a Git History tab audits a specific commit snapshot
- **MCP service** — the same audit tools over MCP (Streamable HTTP), so a local agent can call AuditAgent as one step in an automated security-audit workflow
- **Custom prompts** — audit requirements are stored locally (SQLite) and editable in the UI, so different projects or rule sets can have different audits
- **Any provider** — OpenAI, Azure OpenAI, generic OpenAI-compatible endpoints, LM Studio, and Ollama behind one provider abstraction, chosen by environment variables
- **Docker deployment** — two images (Web UI + API, and the MCP service), state in a single bind-mounted SQLite file, no database server required

<div style="background:#fff8e1;border-radius:6px;padding:12px 16px;margin:12px 0">
<b>工作方式</b><br>• <b>CodeRepo 工作区</b>——所有审核操作都在 <code>CodeRepo/</code> 内运行：仓库放在 <code>CodeRepo/repos/</code>，提交快照在 <code>CodeRepo/checkouts/{sha}/</code>，审核输出（逐文件 JSON + <code>status.json</code>）在 <code>CodeRepo/review-report/</code>。后端被限定在此文件夹内，其文件/git 工具均为只读<br>• <b>Web UI</b>——从文件树选择文件夹、选择或编辑审核提示词、运行审查、查看结果；Git History 页签可审查某个提交快照<br>• <b>MCP 服务</b>——同一套审核工具通过 MCP（Streamable HTTP）暴露，本地 Agent 可把 AuditAgent 作为自动化安全审核流程中的一步调用<br>• <b>自定义提示词</b>——审核要求本地存储（SQLite）并可在 UI 中编辑，不同项目或规则集可以有不同的审核<br>• <b>任意厂商</b>——OpenAI、Azure OpenAI、通用 OpenAI 兼容端点、LM Studio、Ollama 统一在提供方抽象之后，由环境变量选择<br>• <b>Docker 部署</b>——两个镜像（Web UI + API、MCP 服务），状态存放在单个绑定挂载的 SQLite 文件中，无需数据库服务器
</div>

## Roadmap

- **Agent skill audit** — a dedicated mode for reviewing an agent's skills: code and security review of skill files and scripts, plus compliance checks against a declared scope and safety policy. Together with a local coding agent this forms a guardrail for agent-generated work: the agent generates, AuditAgent audits.

<div style="background:#fff8e1;border-radius:6px;padding:12px 16px;margin:12px 0">
<b>后续规划</b><br>• <b>Agent Skill 审查</b>——为审查 Agent 的 skill 提供专用模式：对 skill 文件与脚本做代码审查和安全审查，并按声明的范围与安全策略做合规检查。与本地编码 Agent 搭配，这将成为 Agent 生成工作的安全护栏：Agent 负责生成，AuditAgent 负责审核。
</div>

[GitHub repo](https://github.com/Kang-Jack/AuditAgent)
