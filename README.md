# 每日 AI 要闻 · Daily AI News

面向中文读者的 AI 新闻简报，覆盖过去 24 小时的重要动态，提供手机端阅读和历史归档。

- [在线阅读](https://junyanwang77.github.io/daily-ai-news/)
- [往期归档](https://junyanwang77.github.io/daily-ai-news/archive.html)

## 生产与发布

维护者在隔离环境生成草稿，逐条复核事实、来源、新闻时间和手机端正文后审定出刊。人工恢复的期次也需完成同样的出刊审核和线上验收。正式发布同时更新首页、归档索引、当期 Markdown 与手机页面、两份最新一期副本及 `latest.json`。GitHub Pages 在正式提交推送后部署，维护者核对七个线上文件与批准版本一致。

旧 GitHub 工作流仅提供迁移提示。旧本机定时发布和 `publish.sh` 已停用。公开仓库保留历史归档和本地阅读工具。

## 本地预览与校验

- `python3 -m http.server 8000` 在仓库根目录提供静态预览。
- `python3 validate_briefing.py YYYY-MM-DD` 校验本地日期命名的 Markdown 草稿。
- `python3 make_html.py YYYY-MM-DD` 为本地日期命名的 Markdown 草稿生成手机版。

## 历史迁移

最早的 Claude 订阅工作流与之后的 Codex API 工作流均已退役。2026 年 11 月起转向本地订阅生产，后续采用隔离草稿和人工审定出刊流程。

## 免责声明

简报由 AI 辅助核查并整理，仍可能存在遗漏或误判。请作为信息参考，重要决策以官方一手信息为准。
