# 配置 Ruff、prek 与 GitHub Actions

配置新 Python 仓库或接入质量检查时，先复用已有的 `[tool.ruff]`、hook 和 Actions 工作流。下面的示例由 prek 在提交前和 CI 运行同一套 Ruff 检查，pytest 则在 uv 项目环境里执行。

## 提交前检查

如果项目还没有测试和 CI 用的开发依赖，用 `uv add --dev --no-sync pytest prek` 更新声明与锁文件，在执行端用 `uv sync --locked` 验证。将下面的 `repos` 条目加入 `.pre-commit-config.yaml`，已有 `repos` 时追加条目。

```yaml
repos:
  - repo: https://github.com/astral-sh/ruff-pre-commit
    rev: v0.17.7
    hooks:
      - id: ruff-check
      - id: ruff-format
        args: [--check]
```

在本机用 `uv tool install prek` 安装独立工具，再在工作副本内执行 `prek install`。该 Ruff hook 使用自己的工具环境，项目依赖仍可留在服务器。用 `prek run --all-files` 检查 Git 已跟踪和已暂存的文件。需要手动格式化时，可用相同版本的 Ruff，例如 `uvx ruff@0.17.7 format src tests`，路径按项目调整。 [prek 快速入门](https://prek.j178.dev/quickstart/)、[Ruff 提交钩子](https://docs.astral.sh/ruff/integrations/#pre-commit)

## 持续集成

将以下示例放入 `.github/workflows/ci.yml`，按项目调整主分支、Python 版本配置与依赖组。该示例适用于依赖和子模块能由 CI 读取的仓库。私有子模块应使用项目现有的授权读取方式，并在受信任的作业中使用凭据。快速测试使用小型样例，CI 中将 W&B 设为 `disabled`。 [uv GitHub Actions 指南](https://docs.astral.sh/uv/guides/integration/github/)、[GitHub Actions 安全指南](https://docs.github.com/en/actions/reference/security/secure-use)

```yaml
name: Python CI

on:
  pull_request:
  push:
    branches: [main]

permissions:
  contents: read

jobs:
  verify:
    runs-on: ubuntu-latest
    env:
      WANDB_MODE: disabled
    steps:
      - uses: actions/checkout@3d3c42e5aac5ba805825da76410c181273ba90b1 # v7.0.1
        with:
          persist-credentials: false
          submodules: recursive
      - uses: astral-sh/setup-uv@1db35dd8eee11c5894872e0b383ae6c406cf738d # v10.4.0
        with:
          version: "0.12.13"
          require-checksums: true
      - name: Sync dependencies
        run: uv sync --locked
      - name: Check lint and formatting
        run: uv run --locked prek run --all-files
      - name: Run tests
        run: uv run --locked pytest
```

有明确的发布或部署目标时，通过 GitHub Actions 接入项目实际的 CD 流程。先通过 CI，再从受保护的主分支或发布标签触发部署，凭据由已有的部署环境注入。
