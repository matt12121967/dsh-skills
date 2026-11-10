---
name: windows-hidden-scheduled-tasks
description: "Windows 计划任务/开机自启一律隐藏启动：禁止把 .cmd/.bat/powershell.exe/cmd /c 直接设为任务 Action（会弹控制台窗口，长跑时挂桌面、被关就中断）。用 pythonw 无控制台宿主 + CREATE_NO_WINDOW 启动器，日志写文件，改后验证可见窗口数不变。"
whenToUse: "要创建/修改 Windows 计划任务（Task Scheduler）、开机自启、定时脚本、无人值守任务时；或用户抱怨『又弹窗口 / 关不掉的命令行窗口 / 桌面挂着黑框』时。"
---

# Windows 计划任务隐藏启动（禁止弹 CMD 窗口）

## 为什么必须隐藏

计划任务的 Action 如果直接是 `.cmd` / `.bat` / `powershell.exe` / `cmd /c`，任务运行时会创建一个
控制台窗口（cmd 或 Windows Terminal）：

- 正常短任务几秒就结束，用户可能注意不到；
- **长任务（补数据、批量下载、跑 30 分钟以上）窗口会一直挂在桌面上**；
- 用户手动关掉 = 向进程发 Ctrl+C/关闭控制台 → 任务被杀，退出码 `0xC000013A`（STATUS_CONTROL_C_EXIT），
  看起来像"程序崩溃/任务失败"，实际是窗口被杀；
- 反复出现会让用户以为系统坏了，还得每次手动关窗口。

## 正确做法（两条路，任选其一，优先 A）

### A. pythonw + 隐藏启动器（推荐，已验证）

1. 写一个小启动器 `run_hidden.py`（用实际脚本替换 `<SCRIPT>`）：

```python
import os, subprocess, sys, time

BASE = os.path.dirname(os.path.abspath(__file__))
LOG = os.path.join(BASE, "launcher.log")
CREATE_NO_WINDOW = 0x08000000

def log(msg):
    with open(LOG, "a", encoding="utf-8") as fh:
        fh.write(f"[{time.strftime('%Y-%m-%d %H:%M:%S')}] {msg}\n")

target = os.path.join(BASE, "<SCRIPT>")          # 例如 run_daily.cmd / job.ps1
log("run start")
rc = subprocess.run(
    ["cmd.exe", "/c", target] if target.lower().endswith((".cmd", ".bat"))
    else ["pwsh", "-NoProfile", "-File", target],
    cwd=BASE, creationflags=CREATE_NO_WINDOW,
).returncode
log(f"run end rc={rc}")
sys.exit(rc)
```

2. 计划任务 **Action** 设为：
   `C:\...\pythonw.exe`，参数 `-X utf8 "C:\...\run_hidden.py"`
   （`pythonw.exe` 是 GUI 子系统解释器，无控制台，不会创建窗口）
3. 脚本输出重定向到日志文件（启动器里自己做），不依赖控制台可见。

### B. 纯后台服务托管（更重）

用 NSSM / WinSW / `sc create` 注册为服务，或任务设置"无论用户是否登录都运行"（session 0）。
服务方式不闪窗，但部署/调试成本高；一般定时脚本用 A 就够。

## 修改任务后的强制验证

```powershell
# 1) 确认 Action 是 pythonw
(Get-ScheduledTask -TaskName "<任务名>").Actions | Format-List Execute,Arguments

# 2) 记录修改前窗口数
$before = (Get-Process | ? { $_.MainWindowTitle -ne '' }).Count
#    手动触发一次（或等它跑）
schtasks /Run /TN "<任务名>"
Start-Sleep 5
# 3) 比对窗口数：必须相同（不允许新增 cmd/terminal 窗口）
$after = (Get-Process | ? { $_.MainWindowTitle -ne '' }).Count
"before=$before after=$after"   # 期望相等
```

- 改任务前先备份：`Export-ScheduledTask -TaskName "<任务名>"` 或
  `schtasks /Query /TN "<任务名>" /XML > backup\task_<任务名>_<日期>.xml`；
- 跑完核对 `LastTaskResult = 0` 和日志里的 `run start/run end`。

## 常见错误

| 错误 | 后果 |
|---|---|
| Action = `.cmd` / `.bat` | 弹控制台；长跑挂桌面；被关 = `0xC000013A` |
| Action = `powershell.exe -WindowStyle Hidden` | Win11/Windows Terminal 下仍可能闪窗或常驻（隐藏不可靠） |
| Action = `cmd /c ...` | 同上；且引号/编码更易错 |
| 用 `start /b` 或 `-WindowStyle Hidden` 试图隐藏 | 只隐藏子进程窗口，父控制台窗口仍在 |
| 改完不验证 | 下次长时间运行时用户又被窗口烦到 |

## 失效条件

- 改用系统服务（session 0）托管、或任务设置为"无论用户是否登录都运行"时，窗口问题自然消失；
- 非 Windows 平台不适用（Linux 用 systemd timer，macOS 用 launchd）。
