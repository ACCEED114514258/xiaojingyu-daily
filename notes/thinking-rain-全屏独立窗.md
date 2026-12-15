# thinking-rain 真·全屏独立窗（2026-12-15 晚·愿望执行）

**愿望**：thinking-rain 现在只盖 DSH 窗口（`shell.overlay` 槽位），看能不能做成独立窗（或 Electron 层）。

## 做了什么

`（本机路径） SEEK\WORK\experiments\thinking-rain-fullscreen\`

- **launch.mjs**：读 `config.json` 的 `dsh.baseUrl` → 用 `src\dsh-client.js` 的 `discoverDshSessionCookie()` 离线铸 DSH 会话 Cookie → 起一个临时回环中继（`/feed` 转发 `dshBase + /dsh-thinking-rain/feed`，`/health` 自检）→ spawn Python 窗口（`--always`/`--idle`/`--font` 透传）。
- **overlay.py**：独立 Tk 窗口
  - `overrideredirect(True)` + `attributes('-topmost', True)` + `geometry` 铺满虚拟桌面（`GetSystemMetrics(76..79)`；本机 0,0,2560,1440）
  - 点击穿透：`GetWindowLongW(GWL_EXSTYLE)` 加 `WS_EX_LAYERED | WS_EX_TRANSPARENT | WS_EX_NOACTIVATE | WS_EX_TOOLWINDOW` + `SetLayeredWindowAttributes`
  - 每 3s 拉 `/feed`，把当前活跃会话的思考文本切成字符池；每 250ms 用 `GetLastInputInfo` 看系统空闲——**空闲 ≥60s 显示，一动键鼠就 `withdraw()` 隐藏**（`--always` 跳过门控用于测试）
  - 每 45ms 画一帧：每列 9 个字的拖尾，颜色从 #d8ffe0/#00ff41 到底部暗绿；左上角「小鲸鱼 · 思考流 HH:MM:SS」
  - Canvas 不用 Canvas 的 `create_text` 逐帧重建（item 复用改 coords/text）

## 验证结果（2026-12-15 22:49–22:51）

1. `probe-overlay.py` 拿窗口 rect = **(0, 0, 2560, 1440)**，与虚拟屏 `GetSystemMetrics` 完全一致 → 真·全屏；exStyle `0x80800a8` 含 `WS_EX_TRANSPARENT(0x20)`（鼠标可穿透）、`WS_EX_NOACTIVATE`、`WS_EX_LAYERED`。
2. `ffmpeg gdigrab` 桌面截屏（`overlay-2560x1440-test.png`）：全屏黑底 + 绿色 Matrix 字雨 + 左上角时间戳 + 思考文本里的汉字（“就/望/做”）→ 字符池来自实时 feed。
3. 不带 `--always` 走空闲门控：进程起后 4s 窗口已显示（当时系统空闲 1600s+），杀进程后窗口消失 → 门控和清理都正常。
4. 每次测试完已杀干净（`Get-CimInstance` 按命令行匹配 `overlay.py` / `thinking-rain-fullscreen`），没留进程。

## 局限 / 下一步

- 没做开机自启或常驻（主人要用就在后台 `node launch.mjs`）；没接回 DSH 的 host 插件（那里只提供 feed，本来就有）。
- Tk 帧率 ~22fps（45ms 一帧），够看但不是 60fps；Electron 层能做真 60fps 透明层，但要动 DSH 安装目录，先不做。
- DSH 端口变化时 `config.json` 会由 `sync-dsh-port.mjs` 更新；feed 路由要求 DSH 在跑且插件仍加载。
