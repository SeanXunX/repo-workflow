---
name: repo-workflow
description: 用 uv 管理 Python 项目的开发环境与实验流程。适用于在服务器搭建或恢复 Python 环境、初始化 Python 仓库及质量检查、同步实验分支，或用 W&B 跟踪实验并将验证过的改动合并回主分支。
---

# Python 项目开发与实验流程

## 环境优先放服务器

- 先检查仓库说明、`git status --short --branch`、`pyproject.toml`、`uv.lock` 与已配置的服务器入口。沿用仓库的 Python 版本、依赖组和执行入口。
- 有已授权且可用的项目服务器时，在服务器检出代码，由 uv 管理项目环境，并在服务器安装依赖、运行测试和实验。本机用于编辑、Git 操作和独立开发工具。没有可用服务器时，用 uv 在本机项目根目录建立 `.venv`。
- 新项目用 `uv init` 初始化，需要可安装包时用 `uv init --package`。按目标环境选择 Python 版本，用 `uv python pin` 记录。用 `uv add` 声明运行依赖，用 `uv add --dev` 声明开发依赖。需要在本机修改依赖声明且项目环境在服务器上时，给 `uv add` 加 `--no-sync`。
- 提交 `pyproject.toml`、`uv.lock` 和项目使用的 `.python-version`。在执行端用 `uv sync --locked` 恢复环境，用 `uv run --locked` 运行命令。依赖变更时更新并单独核对锁文件差异。`.venv` 留在创建它的机器上。

## 组织仓库与外部依赖

- 按职责划分模块，把可复用代码、实验入口、配置和测试放在各自目录。新项目可按需采用 `src/<package>/`、`scripts/`、`configs/` 和 `tests/`。脚本负责参数解析和调用模块。新增或修改的代码注释和 docstring 用英文。
- 需要随仓库检出的外部 Git 源码使用 submodule，放到 `third_party/` 或仓库已有的外部源码目录。提交 `.gitmodules` 和固定到具体提交的 gitlink。若有子模块改动，先把对应提交推到执行端可拉取的远端，再推送主仓库的指针。新检出或切换到目标提交后运行 `git submodule update --init --recursive`。常规发布的 Python 包通过 uv 管理。 [Git Submodules](https://git-scm.com/book/en/v2/Git-Tools-Submodules)
- 以 GitHub 的 Python 模板为 `.gitignore` 基线，按项目补充 `.venv`、`.env` 及其本地变体、私钥和凭据文件、`wandb/` 与生成产物的实际路径。`.env.example` 只放占位值。密钥通过执行端的环境变量或密钥管理服务注入。提交前用 `git check-ignore -v` 核对敏感路径，用 `git ls-files` 检查它们是否已被跟踪。发现真实凭据已进入提交时，暂停同步，先安排撤销或轮换并移出跟踪，再按仓库流程处理历史。 [Python.gitignore](https://github.com/github/gitignore/blob/main/Python.gitignore)

## 从实验分支同步到执行端

1. 从更新后的 `main` 或仓库约定的主分支创建实验分支。只暂存和提交本任务相关文件，并核对暂存差异。每完成一块可独立理解的变更，就提交并及时 push 到已授权的远端工作分支。远端不可用时保留本地提交并记录待同步状态。
2. 启动服务器实验前先同步代码。在干净的执行目录检出已推送的确切提交 SHA，更新子模块并从锁文件恢复环境。保留实验分支名供 run 记录。并行实验使用各自的检出目录和项目环境。
3. 用 pytest 覆盖关键行为和改动涉及的回归场景。在执行端运行 `uv run --locked pytest` 或仓库配置的测试入口，并按项目实际用法做一次功能冒烟测试。普通测试用小型样例或替身，正式实验使用目标环境和配置。
4. 需要接入格式化、提交钩子或 CI 时，使用 Ruff、prek 和 GitHub Actions，并复用仓库已有配置。参见 [Ruff、prek 与 GitHub Actions 配置示例](references/quality-checks.md)。

## 用 W&B 记录实验

- 通过执行端的环境或密钥管理服务注入 `WANDB_API_KEY`。在已授权的 W&B entity 和 project 中用 `wandb.init` 创建 run，在配置中保存参数、随机种子、数据版本、实验分支和 Git SHA，用 `run.log` 记录关键指标。实验结束时关闭 run，保留 run ID 和链接。仅上传获准共享的内容，按需用 `WANDB_DISABLE_CODE=true` 和 `WANDB_CONSOLE=off` 关闭 Git diff、notebook 和终端日志的自动采集。 [W&B 环境变量](https://docs.coreweave.com/products/wandb/track/environment-variables)
- 暂时无法联机时用 `WANDB_MODE=offline` 保存 run 目录。在有权限且可联网的环境针对该目录执行 `uv run --locked wandb sync <run-directory>`，确认 run 出现在目标项目后再标记为已同步。 [wandb sync](https://docs.coreweave.com/products/wandb/ref/cli/wandb-sync)

## 验证后合并回主分支

实验完成后，确认候选提交通过关键功能验证、pytest 和仓库要求的检查，及时将验证过的改动合并回 `main` 或约定的主分支。仓库已有 PR 流程时按该流程合并，遵循分支保护和已有授权。等待审批或遇到失败时，保留实验分支并指出待满足的条件。交付时记录测试结果、实验 SHA、W&B 链接或待同步状态，以及 PR 或合并状态。
