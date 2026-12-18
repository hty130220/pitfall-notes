---
title: 把静态站接到 Cloudflare 域名：我踩过的三个坑
summary: 旧 A 记录挡住自定义域、部署后浏览器还看旧页面、首页 200 不等于样式也活着。
date: 2026-12-17
updated: 2026-12-18
tags: [Cloudflare, DNS, 部署]
---

> 适用环境：域名托管在 Cloudflare DNS，用 Workers 的静态资源上传做一个纯 HTML/CSS/JS 小站，并把根域 `@` 与 `www` 接到该项目。记录于 2026 年 12 月，控制台文案可能随界面语言变化。

## 1. 绑定根域被拦：旧解析占着位置

**现象：** 拖完文件部署成功，`*.workers.dev` 已能访问。回到 Workers 的“域”里添加根域时却报：

```text
Hostname '130220.top' already has externally managed DNS records (A, CNAME, etc).
Delete them first or try a different hostname.
```

**排查：** 先去同一个域名的 **DNS → 记录** 看，不只盯新建的 Worker。当时根域和 `www` 各有三条旧的 A 记录，都是已代理状态，直接打开根域和 `www` 都返回 520。

**最小改法：**

1. 先把原 DNS 记录导出或记下，确认更改范围。
2. 只删与新托管冲突的 **根域和 `www` 的 A/AAAA/CNAME**。
3. **别碰邮件用的 MX、SPF、DKIM、DMARC 等 TXT**。本站域名当时已有 Email Routing，改站只处理了旧 A 记录，删完 DNS 总数从 18 变 12，邮件相关记录原样保留。
4. 回到 Worker 的域页面，再添加 `@`（不填子域名）和 `www`，二者都指向生产环境。

之后由 Cloudflare 为自定义域接上路由。再访问时，根域、`www` 和静态资源都应是 HTTPS 200。

## 2. 部署成功了，浏览器还显示旧文案

**现象：** 上传新版本后，在命令行取页面已经能看到新文字，Chrome 窗口里却还是旧文字。停了几秒普通刷新变化不大，直到用强制刷新才更新。

**根因：** 浏览器或边缘缓存会短暂继续提供旧 HTML。上传成功 ≠ 全世界立刻看到同一份内容。

**怎么验证：**

- 命令行取回正文，直接搜变化的那一行，而不是只看部署平台的“就绪”绿标。
- 浏览器用 `Ctrl+F5` 强制刷新，或加一个临时查询串，例如 `?v=20261218`，绕开旧响应。
- 等几秒复测一次；如果命令行也仍然是旧的，先查部署版本与账号是否正确，而不是继续刷浏览器。

## 3. 首页 200，不等于站真的正常

这次上线后我们逐个测了：

```powershell
curl.exe -sS -o NUL -w "%{http_code} %{content_type} %{size_download}`n" https://<DOMAIN>/
curl.exe -sS -o NUL -w "%{http_code} %{content_type} %{size_download}`n" https://<DOMAIN>/style.css
curl.exe -sS -o NUL -w "%{http_code} %{content_type} %{size_download}`n" https://<DOMAIN>/script.js
```

关键不只是 `200`，还要看：

- 首页是 `text/html`，标题和正文是新版本；
- 样式表是 `text/css`，体积非零、与本地一致；
- 脚本文件存在；以后有图片还要单独测图片；
- `https://<DOMAIN>/` 与 `https://www.<DOMAIN>/` 两条都测。

如果只检查首页，样式路径拼错或漏传资源时，状态码照样可能给你一个开心的 `200`。最终以浏览器里真实渲染、超链接和 DevTools 为准。

## 自检清单

- 绑定前导出了原 DNS；只删冲突的 Web 记录。
- 邮件 DNS 记录和 Email Routing 没动。
- 根域、`www` 都实际打开过，HTTPS 正常。
- 新内容在命令行与浏览器都看得到。
- HTML、CSS、JS（以及图片/字体）逐个取一次，类型与内容正确。

## 边界

不同托管方式（Workers 静态资源、Pages、传统源站）的控制台路径不同。域名同时有多个服务时，先画清楚“哪条记录归哪个服务”，再改 DNS。
