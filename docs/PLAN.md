# Execution Plan (open-source-onboarding-analytics-lab)

## 30-Minute Launch Checklist / 30分钟发布清单

- [ ] 完成 README / SECURITY / CONTRIBUTING / CODE_OF_CONDUCT / LICENSE / CI
- [ ] 运行 demo：`python src/main.py --hello`
- [ ] 补齐 `docs/LAUNCH.md`
- [ ] 产出 2-3 个入门任务：`feature`、`bug`、`release`
- [ ] 更新 `docs/PLAN.md` 周度进展

## 每周节奏 / Weekly Routine

- 周一（工作补齐）：修复/补齐 1~2 项真实任务，保持 demo 可运行
- 周四（发布）：创建 issue 任务，打 Tag 并发布 release note
- 目标：每周 2 次节奏节点可追踪、可复盘

## 本周任务 / This Week Tasks

1. `feature`：补齐一个面向新手的可复现示例
2. `bug`：修复一个真实可验证的小问题
3. `release`：发布一版可量化的变更说明

## 风险与质量控制 / Quality & Risk Control

- 仅使用环境变量注入 API token（不写入脚本/仓库）
- 仅保留真实用户价值内容，不提交刷量与空壳 PR
- 运行质量门禁与身份一致性扫描：
  - `python scripts/quality_gate.py .`
  - `python scripts/identity_audit.py --config ../project-config.example.json --root .`

## Owner

- 李佳斜 / ljb90071-ship-it
- Bio EN: Open-source growth lab led by 李佳斜 focused on reusable templates, measurable release loops, and community-first practices.
- Bio ZH: 李佳斜主导的开源增长实验室，面向真实开发者价值，提供可复用模板、可测量交付节奏和社区友好实践。
