---
title: GitHub Actions 的两个暗坑
summary: ubuntu-latest 不是固定版本，checkout 还会默认把令牌留在工作区。两个都碰过，修法都很短。
date: 2026-12-18
updated: 2026-12-18
tags: [GitHub Actions, CI, 安全]
---

> 适用环境：GitHub 托管 runner 上跑 Python 测试，`actions/checkout@v4`、`actions/setup-python@v5`。记录时间 2026 年 12 月，托管镜像和 Action 主版本都会更新。

## 1. `ubuntu-latest` 悄悄换了系统，老 Python 装不上

**现象：** 同一个矩阵，`3.10` 到 `3.13` 能跑，只有 `3.9` 在准备环境时就失败。日志里是：

```text
Version 3.9 was not found in the local cache
Error: The version '3.9' with architecture 'x64' was not found for Ubuntu 26.04.
```

**根因：** `ubuntu-latest` 是移动标签。当时它已经指向 Ubuntu 26.04，而 `setup-python` 的版本清单里没有这个组合的旧 Python。业务代码其实一行都还没跑。

**最小改法：** 需要旧 Python 时，把 runner 也钉住，而不是只钉 Python：

```yaml
jobs:
  test:
    runs-on: ubuntu-24.04
    strategy:
      fail-fast: false
      matrix:
        python-version: ["3.9", "3.10", "3.11", "3.12", "3.13"]
    steps:
      - uses: actions/checkout@v4
        with:
          persist-credentials: false
      - uses: actions/setup-python@v5
        with:
          python-version: ${{ matrix.python-version }}
      - run: python -m unittest discover -s tests -v
```

想覆盖更新的系统，就另加一个 job 用新 Ubuntu 只测新版 Python，别让“最新系统”顺手把兼容性矩阵的下限也抬了。

## 2. checkout 默认会在工作区留下 GitHub 凭据

**现象：** 本地单测全绿，隔离环境里跑同一套测试却失败：审查工具一启动就拒绝继续，理由是工作区的 Git 配置里存在可被读取的持久化令牌。

**根因：** `actions/checkout` 默认 `persist-credentials: true`，会把 `GITHUB_TOKEN` 写进本次任务使用的本地 Git 配置，方便后面 `git push` 之类的步骤。对普通构建没问题；但如果你要把工作目录交给会读 `.git/config`、能执行 `git` 的第三方工具或 AI，这就等于把令牌摆到它面前。

**最小改法：** 不需要写仓库的 job，两件事一起做：

```yaml
permissions:
  contents: read

steps:
  - uses: actions/checkout@v4
    with:
      persist-credentials: false
```

- `permissions: contents: read`：缩小 `GITHUB_TOKEN` 本身能做的事。
- `persist-credentials: false`：不把令牌写进检出目录的 Git 配置。

**怎么确认：** 在后续 step 里跑：

```bash
git config --local --get-all http.https://github.com/.extraheader
```

期望是空输出（退出码可能是 1，因为键不存在，不是命令写错）。同时把确实要传给工具的敏感环境变量白名单化；只在最后发评论的那一步单独拿 token，别把整个 `os.environ` 原样递过去。

## 自检清单

- 日志里的 Ubuntu 版本到底是哪一个？不要假设 `latest` 等于自己以为的版本。
- 失败发生在 `setup-python` 还是业务测试？前者先查 runner / Python 组合。
- 给只读工具权限的 job：是否同时做了最小权限和 `persist-credentials: false`？
- 评论或写回这类需要权限的操作，是否限制在可信事件（如受控的 pull request 或人工触发）里，而不是把令牌交给 fork 来的未审代码？

## 边界

托管镜像清单会变，`ubuntu-24.04` 也可能有退役的一天；维护矩阵时把 runner 和语言版本一起规划。不同场景需要检出凭据时，应只在真正需要写入的那个最小步骤处理，不要图省事给整个 job 开满权限。
