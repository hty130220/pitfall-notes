---
title: 长提示别走命令行参数：Codex CLI 的可靠调用方式
summary: 大段 diff 塞进参数很容易炸。把提示走 stdin、最终回答写文件，再把 stdout 日志和正文分开。
date: 2026-12-18
updated: 2026-12-18
tags: [Codex, CLI, 自动化, Windows]
---

> 适用环境：Windows 上用 Python 脚本调 `codex exec` 做只读审查。文中参数在 Codex CLI 0.173.0 上实际跑通过；这是 2026 年 12 月的版本行为，其他版本请先用 `codex exec --help` 核对。

## 现象：一个提示词，三种翻车

1. 把整个 diff 和指令直接拼成一个命令行参数，在 PowerShell 里被按空格拆成多个参数，报 `unexpected argument`。
2. 用 PowerShell 的 `Start-Process -RedirectStandardInput` 把长提示喂进去，进程长时间零输出；实测有一次挂了 58 分钟仍没结果。
3. 调用是跑完了，但保存下来的输出前面全是 exec 过程，最后一段才是答案，拿来当 Markdown 根本没法读。

## 根因

- Windows / PowerShell 的参数拆词、引号转义和重定向行为，会让“超长字符串就是一个参数”这件事变得不可靠。
- 命令行本身也有长度上限，大 diff 根本不适合走 argv。
- `codex exec` 的 stdout/stderr 里包含进度与工具过程；最终回答需要单独取。

## 最小可靠模板：Python + stdin

把提示写到 `prompt` 字符串里，调用时**输入走 stdin**，命令末尾以 `-- -` 明确告诉 CLI 从标准输入读提示。

```python
import subprocess

cmd = [
    r"C:\<路径>\codex.exe",
    "exec",
    "--cd", r"<工作目录>",
    "--skip-git-repo-check",
    "--sandbox", "read-only",
    "--ephemeral",
    "--color", "never",
    "--output-last-message", r"<运行目录>\final.md",
    "--model", "<账号可用的模型 slug>",
    "--", "-",
]

with open("stdout.log", "w", encoding="utf-8") as out, \
     open("stderr.log", "w", encoding="utf-8") as err:
    result = subprocess.run(
        cmd,
        input=prompt,
        text=True,
        encoding="utf-8",
        errors="replace",
        stdout=out,
        stderr=err,
        timeout=600,
    )

print("exit code:", result.returncode)
print("最终回答在 final.md 里，原始过程在 stdout.log / stderr.log 里")
```

几个参数各司其职：

| 参数 | 作用 |
|------|------|
| `--cd <目录>` | 指定它实际查看的工作目录 |
| `--skip-git-repo-check` | 临时目录不是 Git 仓库时也能跑 |
| `--sandbox read-only` | 只要审查、不让它改文件 |
| `--ephemeral` | 这次临时运行，不留续聊会话 |
| `--output-last-message <文件>` | 单独保存最后一条干净回答 |
| `--` 后接 `-` | 提示从 stdin 进，不与参数上限打架 |
| `--model <slug>` | 明确指定模型，不赌配置文件里的默认值 |

## 不想踩的细节

- **`-` 要配 stdin。** 只写 `-- -` 却没往 stdin 送东西，它就会等输入；只送 stdin 却漏掉 `-- -` 也不对。两边要成对。
- **stdout 不是答案。** 把 `--output-last-message` 指到一个独立文件，排版、发评论、当正文都读这个文件；stdout/stderr 留给排错。
- **模型名别背。** 用当前账号可用列表里的准确 slug，并在命令里显式写。当时我们的配置默认值还指向旧模型，必须用 `--model` 指定想测的那个。
- **只读是写进参数的。** `--sandbox read-only` 不要省；要让它改文件时再另开一个任务，用 `workspace-write`，并确认目录。
- **超时要自己兜底。** `subprocess.run(timeout=...)` 只负责到点抛异常；生产脚本还应在异常分支记录耗时、收尾子进程，别把半截输出当成功。

## 要结构化结果怎么办

如果下游要的不是散文，是 JSON，可以再加两个参数：

```text
--output-schema <schema.json>
--output-last-message <result.json>
```

schema 好写，但拿到 `<result.json>` 后仍要做三件事：解析失败就明确报错、检查顶层字段和枚举、把原始日志留在运行目录里。**模型输出永远当外部输入验证**，别直接 `eval`。

## 怎么确认修好了

1. 用一段超过一万字符的提示做一次真实调用。
2. 进程正常退出，退出码是 `0`。
3. `final.md` 非空，只有最终回答；`stdout.log` / `stderr.log` 有原始过程可排错。
4. 工作目录 `git status` 干净，没有多出被修改的文件。
5. 换一段带中文、引号、`$`、反引号的提示，仍能完整送到，不因 shell 转义腰斩。

## 边界

不同 Codex CLI 版本可能改参数名或输出格式；先用自己版本的 `--help` 核对。`--ephemeral`、`--output-schema` 若是新版本才有，老版本要按自己的能力降级。
