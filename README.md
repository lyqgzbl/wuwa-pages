# 鸣潮辅助工具合集

这是 `wuwa.lyqgzbl.com` 的静态站点发布仓库，负责汇总导航页与各离线工具页面，并通过 GitHub Actions 使用 Wrangler Direct Upload 部署到 Cloudflare Pages。

在线入口：<https://wuwa.lyqgzbl.com/>

## 当前工具

- 成就统计工具：<https://wuwa.lyqgzbl.com/achievement/>
- 任务统计工具：<https://wuwa.lyqgzbl.com/quest/>

## 部署说明

本仓库是 `wuwa.lyqgzbl.com` 唯一的 Cloudflare Pages 部署入口。发布工作流会汇总本仓库首页静态资源，以及上游工具仓库 `main` 分支中生成的静态页面，拼装后通过 Wrangler Direct Upload 上传到 Cloudflare Pages（项目名 `wuwa-pages`）。

## 关联仓库

- `wuwa-achievement`：鸣潮离线成就统计页面生成器
- `wuwa-quest-tracker`：鸣潮离线任务统计页面生成器
