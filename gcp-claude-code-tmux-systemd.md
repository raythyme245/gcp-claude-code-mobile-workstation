# 手機一支走天下：用 GCP VM + Claude Code + systemd 打造個人 AI 工作站
## A Mobile-First Personal AI Workstation with GCP VM, Claude Code, tmux and systemd

> 這篇文章記錄筆者如何在一台 GCP e2-medium VM 上打造「手機隨時連進來跑 Claude Code、定期跟 Google Drive 雙向同步、再串 NotebookLM」的個人知識管理工作站。重點記錄 `systemd user service + tmux + Claude Code` 這條鏈路上踩過的四個版本，每個版本的失敗訊息都原樣留下，方便後人 Google 搜得到。
>
> *A long-form post documenting how to auto-start Claude Code inside a detached tmux session via a systemd user service on a GCP VM, so a phone can remote-control it anytime. Includes raw error messages from three failed attempts — preserved for future googling.*

---

## 目次 / Table of Contents

1. [為什麼要這樣搞 / Motivation](#1-為什麼要這樣搞--motivation)
2. [整體架構 / Architecture](#2-整體架構--architecture)
3. [踩坑時序 / The Debugging Journey](#3-踩坑時序--the-debugging-journey)
4. [完整可複製的最終方案 / Copy-Paste Recipe](#4-完整可複製的最終方案--copy-paste-recipe)
5. [成本與取捨 / Cost & Trade-offs](#5-成本與取捨--cost--trade-offs)
6. [後續可擴充 / Future Work](#6-後續可擴充--future-work)
7. [常見問題 / FAQ](#7-常見問題--faq)
8. [附錄 / Appendix](#8-附錄--appendix)

---

## 1. 為什麼要這樣搞 / Motivation

*Why would you build this?*

筆者的處境可能不少工程師都有：

- **沒有「個人常用電腦」**。公司筆電不適合放私人資料（BYOD 政策或公司監控），家裡的機器也常不在身邊。
- **想在手機上寫日記、雜記、待辦**，然後讓 AI 幫忙整理、歸納、做長期記憶。
- **想把整理後的資料丟進 NotebookLM**，跟家人共用的 notebook 互通。
- **出差、通勤、排隊時想隨手一句「小克，把剛剛這段補進昨天的日誌」** 就能繼續工作。

市面上的 AI App（包含 Claude App、ChatGPT App）都能在手機上聊天，但它們都是「會話即丟」的介面。筆者要的是：
一個**跨裝置、跨會話、有 shell、有檔案系統、能跑定期 cron** 的個人 AI 工作站，而且**只用一支手機**就能連上。

答案就是：**雲端一台 Linux VM，常駐跑 Claude Code，手機遠端操作**。

本文示範的架構適合：

- 出差族 / 經常換裝置的工程師
- BYOD 嚴格受限、不想把私人資料放公司機器的人
- 極簡派（不想背筆電通勤）
- Workaholic 工程師（半夜突然想繼續寫點東西卻只有手機）

---

## 2. 整體架構 / Architecture

*High-level architecture.*

```
  ┌──────────────┐            ┌──────────────┐
  │   Phone      │            │     PC       │
  │  Android     │            │   (SSH 端)    │
  │  Claude App  │            └──────┬───────┘
  └──────┬───────┘                   │
         │ Remote Control (HTTPS)    │ SSH (22)
         │ claude.ai/code/<session>  │
         ▼                           ▼
  ┌───────────────────────────────────────────┐
  │         GCP VM  (e2-medium, asia-east1)   │
  │                                           │
  │  ┌─────────────────────────────────────┐  │
  │  │  systemd --user                     │  │
  │  │  claude-android.service             │  │
  │  │    (Type=oneshot + setsid)          │  │
  │  │      │                              │  │
  │  │      ▼                              │  │
  │  │  ┌──────────────────────────────┐  │  │
  │  │  │ tmux -L android  (socket)     │  │  │
  │  │  │   └── claude (TUI)            │  │  │
  │  │  │         → /remote-control on  │  │  │
  │  │  └──────────────────────────────┘  │  │
  │  └─────────────────────────────────────┘  │
  │                                           │
  │  ┌─────────────────────────────────────┐  │
  │  │  cron + rclone  (每 30 分雙向)       │  │
  │  │  ~/claude-vm/drive-upload/  ───┐    │  │
  │  │  ~/claude-vm/drive-download/ ◄─┤    │  │
  │  └────────────────────────────────┼────┘  │
  └───────────────────────────────────┼───────┘
                                      │ OAuth
                                      ▼
                         ┌────────────────────────┐
                         │    Google Drive         │
                         │  YourName/gcp-upload/   │
                         │  YourName/gcp-download/ │
                         └────────────┬───────────┘
                                      │
                                      ▼
                         ┌────────────────────────┐
                         │     NotebookLM          │
                         │   (個人 / 家人共享)      │
                         └────────────────────────┘
```

三個平面的分工：

| 平面 | 用途 | 協定 |
|---|---|---|
| **手機** | 隨手寫、隨手讀、偶爾發指令 | Claude App 的 Code 分頁 → Remote Control (HTTPS) |
| **PC** | 寫 config、大改檔案、debug | SSH → `tmux -L android attach` |
| **VM** | 常駐 claude、跑 cron、同步 Drive | systemd user service |

---

## 3. 踩坑時序 / The Debugging Journey

*This is the meat of the post — three failures with raw `systemctl`/`journalctl` output.*

要讓 `systemd user service` 在開機後自動啟動一個「不關機就一直活著的 tmux session，裡面跑 Claude Code」，聽起來單純，實際上連踩四次才成。本節是核心，每個版本都貼出實際的 service 檔與錯誤訊息。

> 在進入細節前，先講一個前提：**`systemd user service` 要在使用者沒登入時也能跑，必須先開 `linger`**：
>
> ```bash
> sudo loginctl enable-linger $USER
> ```
>
> 沒開的話 VM 重開後 service 會等到使用者 SSH 登入才啟動，完全不是我們要的效果。

### 3.1 第一次嘗試：Type=forking，直接 ExecStart 跑 tmux / Attempt 1

最直覺的作法：`ExecStart` 直接寫 `tmux new-session -d -s android ...`，因為 `tmux -d` 會 detach 成 daemon，感覺應該就完成了。

```ini
# ~/.config/systemd/user/claude-android.service
[Unit]
Description=Claude Code for Android remote access
After=network-online.target

[Service]
Type=forking
WorkingDirectory=%h/claude-vm
ExecStart=/usr/bin/tmux new-session -d -s android -c %h/claude-vm claude
ExecStop=/usr/bin/tmux kill-session -t android

[Install]
WantedBy=default.target
```

**結果：service 一直 restart，tmux session 從沒活過一秒。**

`systemctl --user status claude-android.service`：

```
● claude-android.service - Claude Code for Android remote access
   Loaded: loaded (/home/$USER/.config/systemd/user/claude-android.service; enabled)
   Active: activating (auto-restart) (Result: exit-code)
   Process: 2134 ExecStart=/usr/bin/tmux new-session -d -s android -c /home/$USER/claude-vm claude (code=exited, status=0/SUCCESS)
   Process: 2141 ExecStop=/usr/bin/tmux kill-session -t android (code=exited, status=1/FAILURE)
   Main PID: 2136 (code=exited, status=0/SUCCESS)
```

```bash
$ tmux ls
no server running on /tmp/tmux-1001/default
```

**為什麼會失敗 / Root cause**

`Type=forking` 的語意是：systemd 期待你 fork 出一個長命的 daemon，它會追蹤那個 fork 出來的 child PID。問題在於 —— tmux `-d` 出來的 server 被放在**同一個 cgroup** 裡，而 `Main PID` 結束後，systemd 會把整個 cgroup 裡的 process 都清掉（包含剛 detach 的 tmux server）。於是 ExecStart 成功、ExecStop 找不到 session、service 進入 `activating (auto-restart)` 死循環。

這是 systemd 新手經典的一課：**`Type=forking` 不保證 cgroup 裡的 daemon 能活下來**。

### 3.2 第二次嘗試：Type=simple，前景 tmux / Attempt 2

既然 fork 不行，那讓 tmux 跑前景（拿掉 `-d`），用 `Type=simple`，讓 systemd 追蹤 tmux 本身的 PID 總行了吧？

```ini
[Service]
Type=simple
ExecStart=/usr/bin/tmux new-session -s android -c %h/claude-vm claude
Restart=on-failure
```

**結果：tmux 連啟動都啟動不了。**

`journalctl --user -u claude-android.service -f`：

```
tmux[1465]: open terminal failed: not a terminal
systemd[697]: claude-android.service: Main process exited, code=exited, status=1/FAILURE
systemd[697]: claude-android.service: Failed with result 'exit-code'.
systemd[697]: claude-android.service: Scheduled restart job, restart counter is at 21.
```

**為什麼會失敗 / Root cause**

tmux 前景啟動需要一個 controlling TTY，但 systemd service 預設沒有分配 TTY（它只有 stdin/stdout pipe）。`open terminal failed: not a terminal` 是一個非常有 SEO 價值的錯誤訊息，原樣保留在此給後人搜尋。

嘗試加 `StandardInput=tty` / `TTYPath=/dev/console` 之類的 workaround 意義不大，因為 service 本來就不是要跑互動式 shell。這條路是死路，回頭。

### 3.3 第三次嘗試：Type=forking + 腳本 + KillMode=none 的美麗誤會 / Attempt 3: The KillMode=none Mirage

既然 cgroup 會被清，那就告訴 systemd「**別清 cgroup**」—— `KillMode=none` 看起來就是為這種情境設計的。

包一個啟動腳本 `~/bin/claude-tmux-start.sh`：

```bash
#!/bin/bash
/usr/bin/tmux -L android new-session -d -s android -c $HOME/claude-vm 'claude'
```

service 改成：

```ini
[Service]
Type=forking
ExecStart=%h/bin/claude-tmux-start.sh
ExecStop=/usr/bin/tmux -L android kill-server
Restart=on-failure
KillMode=none
RemainAfterExit=yes
```

**結果：service 顯示成功，但 tmux 其實根本沒活著。**

`systemctl --user status` 看起來完全沒問題：

```
● claude-android.service - Claude Code for Android remote access
   Active: active (exited) since ...
   Process: 1865 ExecStart=/home/$USER/bin/claude-tmux-start.sh (code=exited, status=0/SUCCESS)
```

但：

```bash
$ tmux -L android ls
no server running on /tmp/tmux-1001/android
```

**為什麼會失敗 / Root cause**

這個版本有兩個陷阱疊加：

1. **`KillMode=none` 管不了 cgroup 回收時機**：它只改變「service 被 stop 時的殺法」，不改變「ExecStart 結束、cgroup 內 child process 是否被清」的行為。
2. **隱藏的 PATH 問題**：腳本裡用 `'claude'`（不帶路徑），但 systemd user service 預設的 `$PATH` **不包含 `~/.local/bin`**，而 Claude Code 的 native install 剛好在那裡。
   - tmux 啟動一個 shell → shell 試圖 exec `claude` → 找不到 → shell 立刻 exit → tmux session 沒了 → tmux server 無 session 也關閉。
   - 但 `tmux new-session -d` 這個指令本身已經回傳 0 → systemd 認為 ExecStart 成功。
   - 結果就是 service 顯示 `active (exited)` 但 tmux 早就死透。

筆者在這一版卡最久，因為 `systemctl status` 完全沒有異常。debug 到最後才從「手動跑腳本 OK、service 跑就不在」倒推出是 PATH 問題。

**這一版最大的教訓：`active (exited)` 不等於「你要的東西還活著」。永遠多驗一條 `tmux ls` / `ps aux | grep <your-process>`。**

### 3.4 第四次嘗試：Type=oneshot + setsid（成功版）/ Attempt 4 (Success)

第四版同時修掉前三版的病根：

- **改 `Type=oneshot + RemainAfterExit=yes`**：告訴 systemd「這就是個一次性任務，跑完就好，別追蹤任何 child」。
- **用 `setsid` 讓 tmux 脫離 systemd 的 process session**：即使 cgroup 有保留策略，tmux 也已經在自己的 session 裡獨立活著。
- **所有執行檔走絕對路徑**：`/usr/bin/tmux`、`/home/$USER/.local/bin/claude`，不靠 `$PATH`。
- **啟動後用 `tmux send-keys` 自動送 `/remote-control on`**：讓 Claude Code 一啟動就進入 remote-control 模式，手機 Claude App 的 Code 分頁可以直接看到並連入。

最終 service：

```ini
# ~/.config/systemd/user/claude-android.service
[Unit]
Description=Claude Code for Android remote access
After=network-online.target

[Service]
Type=oneshot
RemainAfterExit=yes
WorkingDirectory=%h/claude-vm
Environment="TERM=xterm-256color"
ExecStart=%h/bin/claude-tmux-start.sh
ExecStop=/usr/bin/tmux -L android kill-server

[Install]
WantedBy=default.target
```

最終啟動腳本：

```bash
#!/bin/bash
# ~/bin/claude-tmux-start.sh

setsid /usr/bin/tmux -L android new-session -d -s android \
  -c "$HOME/claude-vm" \
  '/home/$USER/.local/bin/claude' \
  < /dev/null > /dev/null 2>&1 &

sleep 5
/usr/bin/tmux -L android send-keys -t android "/remote-control on" Enter

exit 0
```

> ⚠️ 腳本中的 `/home/$USER/.local/bin/claude` 是 Claude Code native install 的預設路徑。部署時請先跑 `which claude`，用你實際的絕對路徑替換。

驗證：

```bash
$ systemctl --user daemon-reload
$ systemctl --user enable --now claude-android.service
$ sleep 7 && tmux -L android ls
android: 1 windows (created ...)

$ tmux -L android capture-pane -t android -p | tail -5
  /remote-control is active · Code in CLI or at
  https://claude.ai/code/session_01S3eHrFqSGazBLVcDK2TsNz
```

看到 `/remote-control is active` + 一條 `claude.ai/code/session_xxx` 的 URL = 完全成功。這條 URL 會在手機端 Claude App 的 Code 分頁自動出現（因為登入同一個 Anthropic 帳號），點進去就能用。

**reboot 測試**：

```bash
$ sudo reboot
# 重連後...
$ systemctl --user status claude-android.service
  Active: active (exited) since ... ; 2min ago
$ tmux -L android ls
android: 1 windows (created ...)
$ ps aux | grep claude
$USER      1009  ... /usr/bin/tmux -L android new-session ...
$USER      1010  ... /home/$USER/.local/bin/claude
```

整條鏈路：**開機 → systemd → tmux → claude → remote-control on**，全自動、斷線不死、reboot 自癒。

---

### 四個版本的比較 / Comparison

| 版本 | Type | 關鍵手法 | 結果 | 真正的原因 |
|---|---|---|---|---|
| v1 | `forking` | 直接 ExecStart tmux -d | ❌ `no server running` | cgroup 回收 |
| v2 | `simple` | tmux 前景跑 | ❌ `open terminal failed: not a terminal` | service 沒 TTY |
| v3 | `forking` + `KillMode=none` | 腳本包裝 | ❌ `active (exited)` 但 tmux 不見 | `claude` 不在 `$PATH` 內 |
| v4 | `oneshot` + `setsid` | 絕對路徑 + send-keys | ✅ | 同時修掉 cgroup、TTY、PATH 三個根因 |

---

## 4. 完整可複製的最終方案 / Copy-Paste Recipe

*Everything you need to reproduce the setup in under an afternoon.*

### 4.1 前置條件 / Prerequisites

1. **GCP 帳號 + 一台 Ubuntu VM**
   筆者用 Ubuntu 24.04 LTS + e2-medium + asia-east1-b。詳細規格見第 5 節。
2. **Anthropic 帳號** 且已訂閱 Claude Max 或 API tier。
3. **Google 帳號 + Google Drive**（for NotebookLM 整合）。
4. **一支能跑 SSH app 的手機**（本文以 Android Claude App 為主要連線端）。

### 4.2 在 VM 上安裝必要工具 / Install dependencies

```bash
# 更新套件庫
sudo apt update && sudo apt upgrade -y

# 基本工具
sudo apt install -y tmux git curl

# rclone（同步 Google Drive）
curl https://rclone.org/install.sh | sudo bash

# Claude Code 官方 native installer
curl -fsSL https://claude.ai/install.sh | bash
# 安裝後路徑通常是 ~/.local/bin/claude
which claude  # 確認絕對路徑，後面會用

# 登入 Claude Code
claude  # 互動式 OAuth，會給你一組 code 到 claude.ai 授權
```

### 4.3 開啟 user service linger / Enable linger

沒有這行，你登出或 VM reboot 之後 service 會停：

```bash
sudo loginctl enable-linger $USER

# 驗證
loginctl show-user $USER | grep Linger
# 應該看到 Linger=yes
```

### 4.4 建立工作目錄 / Create workspace

```bash
mkdir -p ~/claude-vm/{daily,drive-upload,drive-download,logs,my-inbox}
mkdir -p ~/bin
mkdir -p ~/.config/systemd/user
```

### 4.5 寫啟動腳本 / The startup script

```bash
cat > ~/bin/claude-tmux-start.sh << 'EOF'
#!/bin/bash
setsid /usr/bin/tmux -L android new-session -d -s android \
  -c "$HOME/claude-vm" \
  '/home/$USER/.local/bin/claude' \
  < /dev/null > /dev/null 2>&1 &
sleep 5
/usr/bin/tmux -L android send-keys -t android "/remote-control on" Enter
exit 0
EOF

chmod +x ~/bin/claude-tmux-start.sh
```

⚠️ **請把 `/home/$USER/.local/bin/claude` 換成你 `which claude` 的實際輸出**（使用 heredoc 時 `$USER` 不會展開，但更保險的做法是直接寫絕對路徑）。

### 4.6 寫 systemd service / The service file

```bash
cat > ~/.config/systemd/user/claude-android.service << 'EOF'
[Unit]
Description=Claude Code for Android remote access
After=network-online.target

[Service]
Type=oneshot
RemainAfterExit=yes
WorkingDirectory=%h/claude-vm
Environment="TERM=xterm-256color"
ExecStart=%h/bin/claude-tmux-start.sh
ExecStop=/usr/bin/tmux -L android kill-server

[Install]
WantedBy=default.target
EOF
```

### 4.7 啟用並驗證 / Enable & verify

```bash
systemctl --user daemon-reload
systemctl --user enable --now claude-android.service

# 等 5–7 秒讓 claude 完全啟動 + send-keys 送進去
sleep 7

# 驗證三件事
systemctl --user status claude-android.service | head -5
tmux -L android ls
tmux -L android capture-pane -t android -p | tail -10
```

看到：

- service：`Active: active (exited)`
- tmux：`android: 1 windows`
- pane：`/remote-control is active · https://claude.ai/code/session_...`

→ 🎉 成功。

### 4.8 reboot 端到端驗證 / Full reboot test

```bash
sudo reboot
# 等 1–2 分鐘後重新 SSH
systemctl --user status claude-android.service
tmux -L android ls
```

看到同樣的輸出 = 整條鏈路自動化完成。

### 4.9 rclone 雙向同步（簡介） / rclone two-way sync

crontab 設兩條排程，每 30 分鐘一個方向：

```cron
# ~/.crontab
PATH=/usr/local/bin:/usr/bin:/bin
SHELL=/bin/bash

# VM → Google Drive（上傳，以 VM 為主）
*/30 * * * * /usr/bin/flock -n /tmp/rclone-up.lock /usr/bin/rclone sync /home/$USER/claude-vm/drive-upload/ gdrive:YourName/gcp-upload/ --log-file=/home/$USER/claude-vm/logs/upload.log --log-level INFO

# Google Drive → VM（下載，以 Drive 為主），錯開 15 分鐘避免同時跑
15,45 * * * * /usr/bin/flock -n /tmp/rclone-down.lock /usr/bin/rclone sync gdrive:YourName/gcp-download/ /home/$USER/claude-vm/drive-download/ --log-file=/home/$USER/claude-vm/logs/download.log --log-level INFO

# 每週日凌晨 3 點清 14 天前的 log
0 3 * * 0 find /home/$USER/claude-vm/logs/ -name "*.log" -mtime +14 -delete
```

重點：

- `flock -n` 防止前一次還沒跑完就被下一次排程撞上。
- 上下行分開 cron、錯開 15 分鐘，避免同時打 API 被 Google rate limit。
- log 有大小上限（14 天自動清），不會吃爆磁碟。

rclone 的完整設定（含 OAuth、headless VM 的小技巧）見 **[Appendix A: rclone + Google Drive 完整設定](./appendix-rclone-setup.md)**。

---

## 5. 成本與取捨 / Cost & Trade-offs

*Why these choices, at what price.*

### 5.1 GCP VM 規格與費用 / GCP VM spec & cost

| 機型 | vCPU | RAM | 預估月費 (asia-east1, 2026/04) | 適用情境 |
|---|---|---|---|---|
| `e2-micro` | 0.25–2 shared | 1 GB | ~US$7（部分美國區域 **free tier** 每月 744h 免費）| 極輕量、純記事；Claude Code 會吃力 |
| `e2-small` | 0.5–2 shared | 2 GB | ~US$14 | 入門可行，偶爾卡 |
| **`e2-medium`（本文用）** | **1–2 shared** | **4 GB** | **~US$25–30** | 流暢跑 Claude Code + tmux + rclone |
| `e2-standard-2` | 2 dedicated | 8 GB | ~US$50+ | 會同時跑多個重任務（MCP server 等） |

> 實際費用以 [GCP 官網當下價格](https://cloud.google.com/compute/vm-instance-pricing) 為準。以上估算僅含 VM compute，不含硬碟（本文 30 GB SSD 約 +US$5/月）與網路流量。

**為什麼選 e2-medium**：筆者實測，Claude Code 單 process 啟動後吃約 300–400 MB RAM，加上 tmux / rclone / 偶爾的 node / python 腳本，e2-small 的 2 GB 會 swap，e2-medium 剛好舒適。若只用來跑純 bash 任務，e2-micro free tier 也能玩。

### 5.2 為什麼不用 Termux 在 Android 本機跑 / Why not Termux

- **Claude Code 官方不支援 Android / Termux**，硬裝會踩到各種原生依賴。
- Termux 的 process 會被 Android 省電機制背景殺掉，做不到「常駐、隨時連上」。
- 手機關機 / 重開 = 所有 session 沒了。

雲端 VM 的核心價值：**session 獨立於你的客戶端**。

### 5.3 為什麼不直接用 Claude App / Why not just Claude App

官方 Claude App 很好，但：

- **沒 shell、沒檔案系統、沒 cron**：做不了「每 30 分自動同步 Drive」這種固定工作流。
- **會話即丟**：手機 App 每次新對話都重來，不適合當「長期記憶倉」。
- **無法跑 MCP / 自訂 tool**：筆者需要 Claude Code 的 bash / grep / file system 工具。

Claude App 是 Claude Code 的**遠端遙控介面**，不是替代品。本文架構是「手機用 App，背後真正的引擎是 VM 上的 Claude Code」。

### 5.4 為什麼選 tmux 而不是 screen / dtach / nohup

- **tmux 有獨立 socket（`-L <name>`）**：可以跟你日常手動開的 tmux session 徹底隔離，不會 `tmux ls` 一大堆東西打架。本文把 socket 名設成 `android`，service 管自己的 `/tmp/tmux-<UID>/android`，日常手動 tmux 還是用預設的 `/tmp/tmux-<UID>/default`。
- **tmux 有 `send-keys`**：可以從外部送指令進 session，本文用它自動觸發 `/remote-control on`。screen 也有類似功能但語法更糟。
- **dtach / nohup 沒有 session 概念**：無法中途 detach / attach，不符合「手機偶爾連上來看一眼」的使用模式。

### 5.5 第一次開機慢是正常的 / First boot takes a few seconds

service 啟動後 `sleep 5` 才 send `/remote-control on`，因為 Claude Code 啟動（載入 config、連 Anthropic API、初始化 TUI）需要 2–4 秒。總開機 → 可用時間約 10–15 秒，不是瞬間。

如果你改成 `sleep 3` 有時會送太早，Claude Code 還在載入畫面，`/remote-control` 會被當成普通訊息送給 AI。保持 5 秒比較穩。

---

## 6. 後續可擴充 / Future Work

*Things this post deliberately doesn't cover, but are worth adding.*

### 6.1 Mosh 解決手機網路切換斷線

手機在 Wi-Fi / 4G 之間切換時 SSH 會斷。裝 `mosh` 可以讓連線自動恢復：

```bash
sudo apt install -y mosh
# 手機端也裝對應 app（iOS: Blink Shell / Termius；Android: Termux + mosh）
```

本文沒展開，因為 Claude App 的 Remote Control 走 HTTPS，本來就不受網路切換影響。Mosh 比較是 PC / SSH 爽感用。

### 6.2 watchdog：claude 崩潰自動重啟

目前 `Type=oneshot` 的 service 設計，**claude 本體崩潰不會自動 restart**。如果你希望 claude 掛了能自動拉起，有兩條路：

1. **另寫一支 timer service 每 N 分鐘 check 一次 `ps aux | grep claude`**，沒看到就 `systemctl --user restart claude-android.service`。
2. **改成 `Type=simple` + `Restart=always`**，但啟動邏輯要重寫（因為 `Type=oneshot` 的 `RemainAfterExit` 語意跟 `Restart` 不兼容）。

筆者目前沒遇到 claude crash 的狀況，先放著。

### 6.3 多 tmux session 分不同用途

目前只有一個 `android` session。可以擴展成：

- `android`：日常 claude（本文）
- `work`：工作相關
- `ideas`：腦洞、長期思考專用
- `agent`：跑 autonomous agent 的獨立 session

每個對應一支 systemd user service 即可。socket 名當作 namespace。

### 6.4 把 VM 排程關機省錢

如果不是 7x24 都要在線，用 GCP 的 [instance schedule](https://cloud.google.com/compute/docs/instances/schedule-instance-start-stop) 設「每天早上 8 點開、半夜 12 點關」，費用可減半。

---

## 7. 常見問題 / FAQ

### Q1. 為什麼 `systemctl status` 顯示 `active (exited)` 但 tmux 還活著？

這是 `Type=oneshot + RemainAfterExit=yes` 的正常狀態。`exited` 指的是**啟動腳本**跑完了（一次性任務），`active` 指的是 **service 單元本身仍在啟用狀態**。tmux 是靠 `setsid` 脫離出去的獨立 process session，跟 service 的 `exited` 無關。

### Q2. `/remote-control on` 會被 Claude 當成 prompt 吃掉嗎？

不會，**前提是 Claude Code 已經完全啟動進入主 prompt 畫面**。Claude Code 的 TUI 會把以 `/` 開頭的輸入當 slash command。所以腳本裡 `sleep 5` 很重要 —— 確保載入完畢再送。

### Q3. VM reboot 後 Claude 會記得之前的對話嗎？

**不會**，reboot 會讓 claude process 重起，記憶體裡的對話 context 清空。但 Claude Code 本身會把 session 存到 `~/.claude/sessions/`，可以在新 session 裡用 `/resume` 挑回來繼續。

### Q4. 手機 Claude App 看不到 session URL 怎麼辦？

- 確認 App 登入的 Anthropic 帳號跟 VM 上 `claude auth` 登入的是同一個。
- VM 上跑 `tmux -L android capture-pane -t android -p | tail -20` 看看 `/remote-control is active` 那行 URL 有沒有出現，沒有的話 `/remote-control on` 可能沒送到。
- SSH 進 VM → `tmux -L android attach` 直接看 pane 狀況。

### Q5. 可以只用 GCP free tier (`e2-micro`) 嗎？

技術上可以，但 Claude Code 啟動時會吃 300 MB+ RAM，`e2-micro` 的 1 GB 常常會 swap、卡頓。如果你只用來跑 `rclone sync` 不跑 claude，free tier 夠。想跑 claude 建議 `e2-small` 起跳。

### Q6. 為什麼要用 `-L android` 獨立 socket？

避免跟日常手動開的 tmux 混。本文的 service 管 `/tmp/tmux-<UID>/android`，你手動 `tmux` 還是用預設的 `/tmp/tmux-<UID>/default`，兩者完全獨立，不會因為你誤殺 session 而搞到 service。

### Q7. `send-keys` 為什麼不用 `C-m` 而用 `Enter`？

兩者對 tmux 等價（都送 carriage return）。`Enter` 更直覺可讀，`C-m` 在某些 shell 的 quoting 下會被轉義出問題。本文選 `Enter`。

---

## 8. 附錄 / Appendix

- **Appendix A**：[rclone + Google Drive 完整設定步驟](./appendix-rclone-setup.md)
- **Appendix B**：完整檔案（直接下載）
  - [`assets/claude-android.service`](./assets/claude-android.service)
  - [`assets/claude-tmux-start.sh`](./assets/claude-tmux-start.sh)
  - [`assets/rclone-sync.cron`](./assets/rclone-sync.cron)

### Appendix C：debug checklist

當整套跑不起來時，依序跑：

```bash
# 1. linger 有開嗎
loginctl show-user $USER | grep Linger

# 2. service 狀態
systemctl --user status claude-android.service

# 3. 最近 log
journalctl --user -u claude-android.service -n 50 --no-pager

# 4. tmux 活著嗎
tmux -L android ls

# 5. claude process 真的在嗎（不能只信 service status）
ps aux | grep -E "tmux -L android|claude"

# 6. 進 pane 看畫面
tmux -L android attach -t android
# 按 Ctrl+b d 離開
```

---

## 結語 / Closing

這篇文章的核心不是「最終能動的那個 service 檔」，而是**那三個失敗版本與它們的錯誤訊息**。systemd 的坑踩過一次就懂，但 Google 搜不到一手資料時會卡很久。希望把失敗留在這裡，能讓後人少花幾個晚上。

筆者目前這台 VM 跑起來後，**手機隨手寫日記 → claude 整理 → 同步 Drive → 串 NotebookLM** 這條工作流順得可怕。跟家人的 notebook 也打通了，是意外的甜頭。

如果你也做了類似架構，歡迎分享你的版本號與踩坑訊息，補進這份清單。

---

*最後驗證環境 / Last verified: 2026-04-18 · Ubuntu 24.04 LTS · Claude Code v2.1.114 · GCP e2-medium · asia-east1-b*
