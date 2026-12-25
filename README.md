# PulseBoard v5.4 — by StillDesk (静案)

**A calm, 100% local-first cotton-paper daily planner, ROI-ranked progress board, and wax-seal letter reminder side pane for your AI coding agents.**

> Works inside **Antigravity** (native MCP App), **VS Code / Cursor / Windsurf** (`.vsix` sidebar), **Claude Code & Codex** (MCP server), plus a **Windows corner sticky note** & **`Alt+P` mini-window**. Zero cloud, zero accounts, zero telemetry.

<p align="center">
  <a href="https://pulseboard.8892026.xyz/#trailer">
    <img src="./assets/teaser-en.gif" alt="PulseBoard v5.4 20s English Trailer" width="760" />
  </a>
</p>

<p align="center">
  <a href="https://pulseboard.8892026.xyz"><strong>Official Website &amp; 20s HD Trailers (EN / 中文)</strong></a> ·
  <a href="https://www.creem.io/product/prod_3G2E10TCkOwp1DL4sPvIxd"><strong>Buy Global · $1.00 (Creem)</strong></a> ·
  <a href="https://stilldesk.itch.io/pulseboard"><strong>Itch.io · $1.00</strong></a> ·
  <a href="https://mbd.pub/o/bread/YZaZmJtqaQ=="><strong>国内购买 · ¥2.99 (面包多)</strong></a>
</p>

> **Early-Bird Launch Pricing:** First **100 copies** at **$1.00 USD / ¥2.99 CNY** one-time purchase (includes free `v5.x` updates, up to 3 personal devices). Regular price afterwards: **$4.99 / ¥19.9**.

---

## Why PulseBoard?

Stop asking *"Where did I leave off yesterday?"* when juggling multiple repos, half-finished projects, and 5 parallel AI agent windows.

| Feature | What You Get |
| :--- | :--- |
| **Today-First Home** | One daily focus line, Morning / Afternoon / Evening checklist, *Waiting for review* shelf with clickable URL pills, top-3 ROI picks, and a ruled reflection pad. |
| **4 Auto-Collected Local Sources** | Local Git commits & dirty state, Markdown ledgers (`TODO.md` / `PROGRESS.md` / `CHANGELOG.md`), non-git folders, and optional local agent session timestamps. |
| **ROI Ranking (`S / A / B / C`)** | Ranks ongoing work by impact and effort — not just raw deadlines. |
| **Wax-Seal Letter Reminders & Audio** | Non-focus-stealing Windows WPF airmail postcards with pause-on-hover and a **Confirm** button (silences for the day). 5 built-in chimes + **custom local `.wav` upload**, volume slider, and instant mute. (`osascript` on macOS / `notify-send` on Linux.) |
| **Corner Sticky Note & UIA Jump (v5.4)** | Always-on-top `钉/松` toggle, live checkboxes, extension-free WebView2 single-window swap, one-click Windows UIA conversation switching, and multi-agent badges. |
| **3 Living Stationery Themes (+ Plain)** | *Olive*, *Maple*, and *Harbor* dual light/dark artworks with gentle ambient motion (`0%` idle CPU in Plain mode). |
| **100% Local & Private** | Python stdlib + single-file HTML interface. Built-in API-key pattern redaction. Nothing ever leaves `~/.pulseboard/`. |

## Screenshots

| Today Planner · Light | Harbor Theme · Dark |
| :---: | :---: |
| ![Today Light](./assets/today-light-en.png) | ![Harbor Dark](./assets/today-dark-en.png) |

| Letter Reminders & Custom `.wav` | ROI-Ranked All View · Maple |
| :---: | :---: |
| ![Letter Reminders](./assets/letter-sound-en.png) | ![ROI Autumn](./assets/roi-autumn-en.png) |

---

## 中文简介（StillDesk 静案）

同时开着好几个仓库、待办和多个 AI Agent 会话，第二天总忘了「昨天做到哪一步、哪件还在等回复」？

**PulseBoard v5.4** 是一款 **100% 纯本地、零云端、无订阅** 的书信风每日规划与进度看板小窗：
- 首页就是「今日」自我规划：今日聚焦 + `晨 / 午 / 晚` 清单 + **等待中/审核中** 独立追踪栏（可点网址直达）+ 投入比 Top-3 一键加入 + 横线随记复盘
- 自动汇总本地 Git、Markdown 台账、非代码文件夹与可选 Agent 会话记录
- Windows 原生火漆印书信提醒（**不抢输入焦点**、悬停暂停、点「确认收到」当天不再催），内置 5 套提示音 + **支持自定义 `.wav`**、音量滑块与一键静音
- 桌面棉纸悬浮便签（支持置顶切换与无插件独立窗切换）+ 一键 UIA 精确切换 Antigravity 会话 + 多 Agent 来源标
- 支持 **简体中文 / 繁體中文 / English / 日本語** 四语切换，**一次买断（首发前 100 份 `¥2.99 / $1.00`，之后恢复 `¥19.9 / $4.99`），含 `v5.x` 更新，最多 3 台个人设备**

<p align="center">
  <a href="https://pulseboard.8892026.xyz/#trailer">
    <img src="./assets/teaser-zh.gif" alt="PulseBoard v5.4 20s 中文宣传片" width="760" />
  </a>
</p>

## Purchase / Official Links

- **Official Website (20s HD EN/ZH Trailers & Guides):** https://pulseboard.8892026.xyz
  - [AI Coding Agent Daily Planner Guide](https://pulseboard.8892026.xyz/ai-agent-daily-planner.html)
  - [Windows Non-Focus-Stealing Letter Reminder Guide](https://pulseboard.8892026.xyz/windows-letter-reminder.html)
- **Global Storefronts (`$1.00` Early-Bird · Instant `.zip` + `.vsix`):**
  - [Creem.io — StillDesk Storefront](https://www.creem.io/product/prod_3G2E10TCkOwp1DL4sPvIxd)
  - [Itch.io — PulseBoard](https://stilldesk.itch.io/pulseboard)
- **中国大陆商店 (`¥2.99` 首发早鸟):**
  - [面包多（自动交付 `.zip` + `.vsix`）](https://mbd.pub/o/bread/YZaZmJtqaQ==)
  - [爱发电（StillDesk 静案主页）](https://ifdian.net/a/stilldesk)

## Repository Notice

This public repository hosts showcase assets, documentation, and MCP registry metadata (`server.json`) only. Commercial release packages (`pulseboard-v5.4.0.zip` and `pulseboard-5.4.0.vsix`) are delivered exclusively through the official storefronts above under the StillDesk single-user EULA.

Support: `3444170875qq.com@gmail.com` · © 2026 StillDesk
