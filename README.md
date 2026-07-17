# OmniWall

OmniWall（万象图墙）是一个基于 Cloudflare Workers + D1 的多图源随机壁纸服务。

## 功能概览

- 多图源随机图片：Unsplash、Pexels、Pixabay、Bing 每日壁纸
- D1 持久化：配置、缓存、限速、封禁、日志、通知、反馈
- 管理后台：图源监控、缓存管理、限速封禁、通知配置、反馈管理
- 安全能力：内容审核、自动封禁、TOTP、CSRF、Cloudflare Turnstile、首页内部背景接口签名保护
- 用户页面：主页、文档、链接生成器、反馈页

## 文件

- `omniwall.txt`：Cloudflare Worker 单文件主程序
- `图床安装部署教程.md`：完整安装、部署与配置说明

## 快速开始

1. 创建 Cloudflare D1 数据库，并绑定为 `DB`。
2. 在 Worker 中配置 `ADMIN_USERNAME`、`ADMIN_PASSWORD` 和至少一个图片源 API Key。
3. 将 `omniwall.txt` 内容复制到 Cloudflare Worker 或 Wrangler 项目中部署。
4. 首次访问后 D1 会自动初始化表结构。

详细步骤请查看 `图床安装部署教程.md`。

## 注意

不要提交或公开任何 Worker Secret、`.env`、`.dev.vars`、真实 `wrangler.toml` 或 Cloudflare/GitHub token。
