# 安全策略

## 报告漏洞

请不要公开开 issue。请通过本仓库 **Security → Report a vulnerability** 提交私密报告（GitHub Security Advisory），
或直接联系仓库所有者（GitHub 主页）。收到后会尽快确认并在修复后公开说明。

## 范围

本仓库是电影年鉴 1895–2026：静态电影榜单站点（Node 构建脚本 + JSON 数据）。重点关注：

- 构建脚本与前端脚本的注入 / XSS
- 工作流（`deploy.yml`、`update.yml`、`heartbeat.yml`）权限与外部抓取
- 提交进仓库的凭据、Token 或个人信息泄露
- 依赖供应链与 GitHub Actions 工作流权限问题

不包含：影片资料、评分与榜单口味争议（欢迎开 issue）。

## 已知设计

- 仓库不含任何密钥；站点无后端、无用户输入、无追踪脚本。
- 数据为构建期静态 JSON，页面运行时不再请求第三方写接口。
