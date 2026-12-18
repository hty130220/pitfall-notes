---
title: Codex 接入的六个坑
summary: 代理配了却不生效、设备码登录 403、旧会话切模型直接中断……六个坑按踩到的顺序记。
date: 2026-12-02
updated: 2026-12-18
tags: [Codex, 代理, 登录]
---

> 适用环境：在 DeepSeek Harness（DSH）里接入 `dsh-codex` 插件，并使用 ChatGPT Plus 订阅登录；主要在 Windows 上踩到。记录时间是 2026 年 12 月，插件更新后细节可能变化。

## 1. 代理“模式 + 地址”缺一不可

**现象：** 配置里写了代理模式，请求却哪儿也没去，只回一句很笼统的 `fetch failed`。

**根因：** `proxyMode: scoped` 只决定“什么时候用代理”，并不会告诉程序代理在哪。当时漏了 `proxyUrl`。

在 DSH 的 `cordis.patch.yml` 里，把这一项配成一对：

```yaml
- id: llm-openai-codex
  name: dsh-codex
  config:
    proxyMode: scoped
    proxyUrl: http://127.0.0.1:<PORT>
```

改完配置要**重启 Harness**，patch 层不是热载的。

## 2. Node 的 fetch 不读 `HTTPS_PROXY`

**现象：** 系统代理明明是开着的，设备码登录换 token 时仍从本机直连，然后收到：

```text
403 {"code":"unsupported_country_region_territory"}
```

**根因：** 换 token 的是 Node 自己的 `fetch`，它不按惯例读取 `HTTPS_PROXY`。环境变量对它无效。

给 CLI 预加载一个 undici 的全局代理 dispatcher：

```js
// my-codex-preload.mjs —— 放在能找到 undici 的目录里
import { setGlobalDispatcher, ProxyAgent } from "undici";
setGlobalDispatcher(new ProxyAgent("http://127.0.0.1:<PORT>"));
```

再带着 preload 启动登录命令：

```powershell
node --import "file:///C:/<路径>/my-codex-preload.mjs" `
  "<dsh-codex>/lib/bin.js" login --device-code
```

路径和端口换成本机的。要点是：**设备码登录这条 Node 链路也要显式走代理。**

## 3. 授权文件别手快删掉

**现象：** 登录已经成功，过会儿又要重新登录。

**根因：** 授权文件被当成缓存删了。当时它在 `%USERPROFILE%\.dsh\.openai-codex-auth.json`，权限已是仅本人可读。`bin.js doctor` 会显示类似 `OAuth file metadata: owner-only`。

授权文件不是可以随手清理的临时文件；删了就得重走设备码，而设备码通常十几分钟就过期。

## 4. 登录后，开一个新会话再切

**现象：** 老会话里切到新模型，第一轮直接 `turn_aborted`，界面只显示“本轮出错了”。

**根因：** 旧会话切模型时会把整段历史重新打包给新模型。当时一段很长的会话压了约 12.8 MB 历史，首轮就中断了。

**最小改法：** 登录、换模型后，开一个干净的新会话先用一轮。确认新链路正常，再处理旧会话。

## 5. 两个 codex 插件不能同时开着

**现象：** 新插件装上后，模型选择或调用仍然走旧的，或两边都不对。

**根因：** 旧的 `dsh-openai-oauth`（entry：`llm-codex-app-server`）和新的 `dsh-codex`（entry：`llm-openai-codex`）注册了同一个 `openai-codex` provider。

装新的之前先停旧的，例如：

```powershell
set_plugin include:llm-codex-app-server enabled=false
```

然后重启。检查旧 entry 的 `fiberPhase` 是 `null`，才算真的停掉，而不是以为停了。

## 6. CLI 缺一个可选依赖

**现象：** `bin.js doctor` 报：

```text
Cannot find package '@earendil-works/pi-ai'
```

**根因：** 搜索能力用到的可选依赖没随插件装上，但实际调用时仍会找它。

```powershell
npm install --prefix node_modules/dsh-codex --no-save "@earendil-works/pi-ai"
```

这里用的是 `--no-save`，所以插件升级后依赖可能又被清掉；再出现同样报错时补装即可。

## 自检清单

- 配置里同时有 `proxyMode` 和 `proxyUrl`，并且已经重启。
- 设备码登录那条链路也能穿过代理，不再直连报 403。
- 授权文件留着，权限仍是仅本人。
- 新链路的第一次调用发生在新会话里。
- 只保留一个注册 `openai-codex` provider 的插件。
- 最后用一次**真实的小请求**确认，而不是只看界面上的“已登录”。

## 边界

这是一份 `dsh-codex` 特定环境的排障记录，不是 OpenAI 官方通用文档。插件升级后，配置文件位置、entry 名称或依赖名都可能变；先跑 `doctor`、看清版本再动手。
