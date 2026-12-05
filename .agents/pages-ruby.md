---
model: OpenAI Codex (GPT-6)
type: Architecture
status: Verified
date: 2026-12-06
---

# GitHub Pages 构建使用 Ruby 3.3 系列

> **核心 Insight/改动说明**:
> Ubuntu 26.04 的 GitHub 托管运行器仅提供 Ruby 3.3 系列较新的补丁版本。锁定 3.3.5 会让 Jekyll 在安装依赖前就停止。部署工作流使用 `ruby-version: "3.3"`，由 `ruby/setup-ruby` 选择可用的 3.3.x 补丁版本。

[原构建的 Ruby 安装错误](https://github.com/qzweng/qzweng.github.io/actions/runs/47157928636)和[修复后成功发布的构建](https://github.com/qzweng/qzweng.github.io/actions/runs/47542122920)记录了这次运行环境变更。
