# Open Source Onboarding Analytics Lab

![License](https://img.shields.io/github/license/ljb90071-ship-it/open-source-onboarding-analytics-lab?style=flat-square)
![GitHub Stars](https://img.shields.io/github/stars/ljb90071-ship-it/open-source-onboarding-analytics-lab?style=flat-square)
![GitHub Forks](https://img.shields.io/github/forks/ljb90071-ship-it/open-source-onboarding-analytics-lab?style=flat-square)
![GitHub Watchers](https://img.shields.io/github/watchers/ljb90071-ship-it/open-source-onboarding-analytics-lab?style=flat-square)
![GitLab Stars](https://img.shields.io/gitlab/stars/2026104869910057/open-source-onboarding-analytics-lab?style=flat-square)
![Gitee Watchers](https://img.shields.io/gitee/stars/ijiabin1234/open-source-onboarding-analytics-lab?style=flat-square)
![Last Commit](https://img.shields.io/github/last-commit/ljb90071-ship-it/open-source-onboarding-analytics-lab?style=flat-square)

## 统一身份 / Unified Profile

- **Owner / 负责人**: 李佳斜 (`ljb90071-ship-it`)
- **GitHub**: https://github.com/ljb90071-ship-it
- **GitLab**: https://gitlab.com/2026104869910057
- **Gitee (GitLink)**: https://gitee.com/ijiabin1234
- **Bio / 简介**: Open-source growth lab led by 李佳斜 focused on reusable templates, measurable release loops, and community-first practices. / 李佳斜主导的开源增长实验室，面向真实开发者价值，提供可复用模板、可测量交付节奏和社区友好实践。
- **Scope / 适用场景**: 基于真实开发者价值的可复用开源项目模板 / A practical template to measure contributor onboarding health, onboarding time-to-first-PR, and retention in OSS projects.

## 项目目标 / Project Goal

1. 给真实开发者问题提供可复用、可运行的基础模板。
2. 在 GitHub / GitLab / Gitee 三平台保持一致人设、文档结构和版本发布节奏。
3. 通过可量化的示例和问题闭环，推动真实社区反馈与长期增长。

### English
- Provide reproducible, high-utility repository templates for real developer workflows.
- Keep profile, docs and release rhythm consistent across GitHub, GitLab and Gitee.
- Maximize credible community value, not synthetic activity.

## 安装 / Install

```bash
git clone https://github.com/ljb90071-ship-it/open-source-onboarding-analytics-lab.git
cd open-source-onboarding-analytics-lab
python -m venv .venv
# macOS / Linux
source .venv/bin/activate
# Windows
# .\.venv\Scripts\Activate.ps1
python -m pip install -r requirements.txt
```

## 10-Second Start / 10 秒上手

1. `git clone https://github.com/ljb90071-ship-it/open-source-onboarding-analytics-lab.git`
2. `cd open-source-onboarding-analytics-lab`
3. `python -m pip install -r requirements.txt`
4. `python src/main.py --hello`
5. `python scripts/quality_gate.py .`
6. `python scripts/identity_audit.py --config ../project-config.example.json --root .`

## 适用方向 / Use Cases

- 快速搭建可复用开源仓库骨架 / Fast bootstrapping for reusable open-source repos
- 制作可发布的自动化流程模板 / Production-grade automation templates
- 作为多平台实验和传播节点 / Cross-platform distribution node

## 路线图 / Roadmap

- **v0.1**: 可运行 demo + 核心文档 + 统一 CI
- **v0.2**: 例子任务、Issue 流程、增长执行手册
- **v0.3**: 增加跨平台同步动作与周报看板
- **v1.0**: 形成 3~8 套复用仓库模板组

## 文档结构 / Documentation Structure

- `README.md` 统一人设和双语说明
- `SECURITY.md` 安全边界
- `CONTRIBUTING.md` 贡献规范
- `CODE_OF_CONDUCT.md` 行为准则
- `LICENSE` 开源协议
- `.github/workflows/ci.yml` 基础质量检查
- `.github/FUNDING.yml` 赞助入口
- `.github/ISSUE_TEMPLATE/*` 可执行 issue 模板
- `.gitlab-ci.yml` GitLab 校验
- `docs/LAUNCH.md` 当前周发布清单
- `docs/PLAN.md` 周期节奏与任务
- `src/main.py` 可运行 demo

## Issue 规则 / Issue Protocol

### 1. 先提 Issue / Open Issue First

- 将可复现场景写清楚：输入、期望输出、真实用户上下文。
- 不要提交与项目价值无关的空壳需求。

### 2. PR 要求 / PR Standard

- 每个 PR 对应一个可验证目标。
- 文档与代码同步更新，避免仅改说明不变更行为。

### 3. 防刷量声明 / Anti-abuse

- 不接受脚本化刷星、刷关注、虚假互动。
- 仅允许真实用户反馈驱动的迭代。

## 赞助与协作 / Sponsorship & Collaboration

- Sponsor: https://github.com/sponsors/ljb90071-ship-it
- Contact: 李佳斜 / ljb90071-ship-it / https://github.com/ljb90071-ship-it
- 贡献请按 `docs/PLAN.md` 与 `CONTRIBUTING.md` 操作。

## 质量与增长度量 / Quality & Growth Metrics

- 新增指标目标：Stars / Watch / Fork / Issues / PR 真实互动率
- 一周节奏：周一补齐 demo 与文档；周四同步发版与 issue 任务
- 指标看板：`weekly_board.md`
