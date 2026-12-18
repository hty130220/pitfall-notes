---
title: Windows 调试的三个假象
summary: 终端里的乱码不一定是文件坏了，截图文件不一定是新的，390px 的“手机截图”也可能根本没按 390px 排版。
date: 2026-12-18
updated: 2026-12-18
tags: [Windows, 编码, 截图, 响应式]
---

> 适用环境：Windows 上用 PowerShell / 多语言 CLI，以及 Edge/Chromium headless 对本地页面截图。记录时间是 2026 年 12 月。

## 1. 终端显示乱码，先别急着修文件

**现象：** 中文经 PowerShell 打印出来成了「鍝燂紝」之类；写文件时若用错默认编码，回头一读也乱。很容易误判成模型把中文写坏了。

**根因：** Windows PowerShell 的旧习惯、控制台代码页和文件真实字节不是一回事。文件是 UTF-8，不代表当前终端按 UTF-8 解码并显示；反过来，用默认编码 `Out-File` / `Set-Content` 写中文也可能真的写错。

**最小改法：**

- 先看真实文件，而不是终端截图。用显式 UTF-8 的工具读，例如 Python 的 `open(path, encoding="utf-8")`，或 `[System.IO.File]::ReadAllText(path, [System.Text.Encoding]::UTF8)`。
- 写文件时显式指定编码。推荐无 BOM 的 UTF-8：

```powershell
$utf8 = [System.Text.UTF8Encoding]::new($false)
[System.IO.File]::WriteAllText($path, $text, $utf8)
```

- Windows PowerShell 5.1 的 `-Encoding UTF8` 会写 BOM；下游如 JSON 解析器要求无 BOM，就改用上面的 .NET 方法或 Python。新版 PowerShell 的默认值也不同，脚本最好显式写。
- 让外部工具读源码时，在提示里写死“用 Node/Python 以 UTF-8 读”，别让它用默认编码的 shell 工具读完就下结论。

## 2. headless 截图“没变化”，其实文件根本没更新

**现象：** 改了 HTML/CSS，重新跑无头浏览器截图，打开 PNG 还是旧页面；可页面单独访问明明已经变了。

**根因：** 第二次启动复用了同一个 `--user-data-dir`。已有浏览器进程还在时，新命令可能只是把请求交给旧实例然后快速退出，截图没有按你想象重写。后来检查发现 PNG 的修改时间还是旧的。

**最小改法：**

- 每次截图前先删旧输出，并打印退出码、文件是否存在、修改时间和字节数；只看“命令返回了”不够。
- headless 用独立的临时 profile，比如 `--user-data-dir=<一个本次专用的空目录>`，不要和正在开的日常浏览器共用。
- 改完等页面加载完成再拍；本地静态页要确认相对资源是从待测目录加载的。

```text
msedge.exe --headless=new --disable-gpu --hide-scrollbars `
  --user-data-dir=<本次专用目录> --window-size=1280,1700 `
  --screenshot=<输出.png> file:///<待测页面>
```

## 3. 390px 的截图，可能不是 390px 的排版

**现象：** 用 `--window-size=390,1500` 截移动端，PNG 确实是 390 宽，但大标题、按钮和卡片右侧都被裁掉，看起来像“移动端溢出了”。检查 CSS，明明已经有 `max-width: 820px` 和 `max-width: 480px` 的断点。

**根因：** 至少在我们这台 Windows 的 headless 环境里，浏览器最小布局宽度并不跟着 `--window-size` 的 390 走（当时表现成约 500 CSS px）：页面按更宽的视口排版，截图只截了左边 390 像素。这个裁切是测试方法的假象，不是真实手机上一定会发生的事。

**怎么测才不骗自己：**

1. 优先用浏览器 DevTools 的设备工具栏或 Playwright/CDP 的 `Emulation.setDeviceMetricsOverride`，显式设真正移动视口。
2. 临时办法：在一个宽度至少 500px 的外层页面里放一个 `width: 390px; height: 1500px` 的 `<iframe>`，让它自己有 390px 的布局视口，再截图。当时这样复核后，导航、标题、单列卡片都完整落在 390px 内。
3. 不管用哪种，检查两件事：内容是否真的超出视口、水平滚动条是否出现；别只看一张可疑的 PNG 就改 CSS。

## 自检清单

- 遇到乱码：先分清是“文件字节错”还是“终端显示错”。
- 遇到旧截图：先看文件修改时间，再用干净 profile 重拍。
- 遇到移动端裁切：先确认布局视口真是 390px，再怀疑 CSS。
- 结论以至少两种独立证据为准：例如真实文件内容 + 浏览器渲染，或命令行响应 + 截图。

## 边界

不同 Chromium / Edge 版本修过 headless 的窗口行为，最小布局宽度也可能变化。这里的重点是验证方法：**先确认测量工具没有在骗你。**
