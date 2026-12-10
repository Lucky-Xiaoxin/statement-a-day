# AGENTS — 项目当前状态

> 稳定的设计结论在 `docs/decisions.md`，本文件只记录**当前进度/状态**，随工作随时更新。

- 阶段：**已上线** 🎉（2026-11-07 首跑全绿）。站点：https://lucky-xiaoxin.github.io/statement-a-day/ ；仓库：https://github.com/Lucky-Xiaoxin/statement-a-day 。CI 实测：ECDICT 构建 149,438 词、译文 14/14 段成功、eqp-bot 自动提交、Pages 发布正常。v0.3 交互重构（2026-11-07 晚）：点词=看释义、✓=标记已认识（不隐藏）、☆/ⓘ 删除、Zipf 阈值调至 4.0 试行一周、trans.json 复用使本地重渲染保留译文。本地文件夹与 GitHub 仓库名不一致（文件夹 E:\english-questions-paper，仓库名 statement-a-day），不影响任何功能。v0.4（2026-11-07）：总词表统计页上线（stats.html），深色 Switch 常驻全站三类页面。v0.4.1（2026-11-11）：总词表页移动端适配（≤640px 卡片式布局），README 补充在线站点链接。v0.4.2（2026-11-11）：新增 `deploy.yml`，合并 main 后自动重建目录/统计页并发布 Pages（不抓题不提交）；此前合并 PR 不会触发发布，是移动端修复"未生效"的原因。v0.5（2026-11-12）：译文公式转 Unicode（简单 LaTeX→x₂/10⁵/≤，仅复杂公式退 [式]）、译文整轮失败自动歇 25s 重试一轮、daily.yml 支持 `date` 输入补修任意一天——同日 11-12 译文丢失（gtx 接口全灭且无重试）已用该入口修复。v0.5.1（2026-11-15）：修复题面页手机端横向溢出（11-15 题 60 个内联 LaTeX 公式不可换行把页面撑到 433px，手机浏览器触发整体缩放=「没适配」）——段落级 `overflow-x:auto` 收纳、`mjx-assistive-mml` 钳到 1px、≤640px 媒体查询收窄内边距；旧页面快照不动，此后每天 CI 生成的新页面自动带上修复。v0.6（2026-12-10）：**停用每日定时**——`daily.yml` 去掉 `schedule`（原 UTC 00:00 / 北京时间 08:00），只保留 `workflow_dispatch` 手动触发（带 `date` 补卡）；`deploy.yml` 不变，推 main 仍会重建目录/统计页并发布 Pages。
- 下一步：
  1. 每日定时已停；需要补某天题面/译文时在 Actions 里手动跑 `daily-problem`（可填 `date`）；
  2. 队友开始用，校准 `--zipf` / `--min-words`（当前 4.0 / 5，改动需提交后 CI 生效）；
  3. v2 候选：句式库高亮、Anki CSV 导出（总词表统计已于 2026-11-07 上线：`scripts/build_stats.py`，按出现天数聚合、浏览器端过滤已认识、CI 自动重算、入口在首页）。
- 待验证（CI 持续观察）：非官方 Google 接口的长期成功率（2026-11-12 曾单日全灭一次，已有重试+date 补修兜底）；译文里 Unicode 公式的可读性；cron 漂移幅度。
- 已知限制：本地（国内）跑脚本无译文（CI 才有）；MathJax 需联网；`--handle` 拉全量提交较慢。
- 环境：Windows / Git Bash / Python 3.14，主目录 `E:\english-questions-paper`
- 工作约定（用户要求）：
  - `AGENTS.md` 只放当前项目状态；
  - 稳定不变的结论放 `docs/decisions.md`；
  - 全免费方案（GitHub Pages + 脚本方向），不引入付费服务。
