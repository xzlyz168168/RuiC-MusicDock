# 音乐坞 MusicDock（本机运行副本）

第三方项目 HRuiCcc/RuiC-MusicDock 的本地运行副本（zip 解压，非 git 仓库）。
运行体是 Python/FastAPI + uvicorn，前端是 `web\` 下的原生 HTML/CSS/JS，无构建步骤。

## 开工必读

1. `D:\codex\CodexData\AGENTS.md`（全局规则）
2. 本文件
3. `项目记录.md`（本目录，指向权威记录）
4. 权威记录：`D:\codex\任务记录\2026-12-11-音乐坞本地运行\项目记录.md`

## 关键路径

| 用途 | 路径 |
|---|---|
| 前端 | `web\index.html` / `web\app.js` / `web\styles.css` |
| 后端 | `musicdock\api.py` / `musicdock\cli.py` |
| 虚拟环境 | `.venv\Scripts\python.exe`（Python 3.12.16，Astral/uv 装的） |
| 服务日志 | `logs-local\server.log` |
| 桌面启动器 | `%USERPROFILE%\Desktop\启动音乐坞.bat` |
| 保活 | `D:\codex\CodexData\service-hosts\8890-watchdog.ps1` 第 1f 段 |

## 启动 / 端口

- 服务地址 `http://127.0.0.1:8785`（项目默认 8765 被系统 svchost 占用，所以固定 8785）。
- 手动启动：`.venv\Scripts\python.exe -m musicdock serve --host 127.0.0.1 --port 8785`。
- 保活：计划任务 `CodexDailyKanban8890Watchdog` 每分钟跑 watchdog，端口不通就用 WMI 拉
  `.venv\Scripts\pythonw.exe` 并加 `--log-file logs-local\server.log`（不要套 cmd.exe，坑见项目记录）。
- 改前端静态文件不需要重启服务，刷新页面即可；改了 `web\` 里的文件记得 bump `index.html` 里的
  `?v=YYYYMMDDxx` 版本号，否则浏览器拿旧缓存。

## 避坑要点

- Python 只有 `.venv` 里那一份，`py -3.13` 和 `D:\python313` 都不可用。
- 含中文的 `.ps1` 必须是 UTF-8 with BOM，否则 Windows PowerShell 5.1 解析失败。
- `pythonw.exe` 没有控制台，`sys.stdout` 是 None，程序靠 `--log-file` 自己写日志。
- 改项目文件前先跑 quick-rollback 快照；收工在 `项目记录.md` 追加工作记录 + 踩坑。
