# Appendix A：rclone + Google Drive 完整設定步驟
## Appendix A: Setting up rclone with Google Drive (Headless VM Edition)

> 這份附錄是主文 [《手機一支走天下：用 GCP VM + Claude Code + systemd 打造個人 AI 工作站》](./gcp-claude-code-tmux-systemd.md) 的配套。主文假設你已經設好 `gdrive:` 這個 rclone remote，本文補齊完整流程，包含 headless VM（沒有瀏覽器）的 OAuth 小技巧。
>
> *Companion appendix covering rclone install, OAuth on a headless VM via local-machine authorize trick, and the complete crontab with `flock` and log rotation.*

---

## 目次 / Table of Contents

1. [安裝 rclone / Install rclone](#1-安裝-rclone--install-rclone)
2. [建立 Google Drive remote（headless 版） / Create the gdrive remote](#2-建立-google-drive-remotehead-less-版--create-the-gdrive-remote)
3. [資料夾結構設計 / Folder structure design](#3-資料夾結構設計--folder-structure-design)
4. [完整 crontab 設定 / Full crontab](#4-完整-crontab-設定--full-crontab)
5. [驗證與 debug / Verify & debug](#5-驗證與-debug--verify--debug)
6. [常見坑 / Common pitfalls](#6-常見坑--common-pitfalls)

---

## 1. 安裝 rclone / Install rclone

官方腳本最省事：

```bash
curl https://rclone.org/install.sh | sudo bash
rclone version
```

預期輸出類似：

```
rclone v1.65.x
- os/version: ubuntu 24.04 (64 bit)
- os/kernel:  6.17.0-1012-gcp (x86_64)
```

---

## 2. 建立 Google Drive remote（headless 版）/ Create the gdrive remote

### 2.1 為什麼 headless VM 需要特殊技巧

`rclone config` 預設流程會打開瀏覽器做 Google OAuth。但 GCP VM **沒有圖形界面**，瀏覽器打不開 → OAuth callback 會卡住。

解法：**在你本機（有瀏覽器的電腦）跑 `rclone authorize`，拿到 token 後手動貼到 VM 的 config**。

### 2.2 步驟（兩台機器配合）/ Two-machine dance

**Step 1：VM 上啟動 `rclone config` 互動流程**

```bash
rclone config
```

依序回答：

```
e/n/d/r/c/s/q> n                              # new remote
name> gdrive                                   # remote 名稱
Storage> drive                                 # 選 Google Drive（輸入 drive 或編號）
client_id>                                     # 直接 Enter（用 rclone 預設 client_id 就好）
client_secret>                                 # 直接 Enter
scope> 1                                       # 1 = Full access
service_account_file>                          # 直接 Enter（不用 service account）
Edit advanced config> n                        # 不用進階設定
Use auto config? y/n> n                        # 關鍵：選 n，因為 VM 沒瀏覽器
```

這時候 rclone 會印出一段類似這樣的提示：

```
For this to work, you will need rclone available on a machine that has a web browser available.
Execute the following on the machine with the web browser:
    rclone authorize "drive" "eyJzY29wZSI6ImRyaXZlIn0"
Then paste the result.

result>
```

**Step 2：在本機（有瀏覽器的電腦）跑 `rclone authorize`**

把上面那行 `rclone authorize "drive" "<長字串>"` **原樣**在本機執行。要求你本機也先裝好 rclone（`brew install rclone` 或 Windows 下載官方 installer）。

跑完會自動打開瀏覽器 → Google 登入 → 授權 → 網頁顯示：

```
Success!
All done. Please go back to rclone.
```

本機的 terminal 會印出一段 JSON token：

```
{"access_token":"ya29....","token_type":"Bearer","refresh_token":"1//0...","expiry":"2026-04-18T..."}
```

**Step 3：把 JSON 貼回 VM 的 `result>` prompt**

貼完 Enter。rclone config 繼續問：

```
Configure this as a Shared Drive? y/n> n       # 除非你用 Team Drive，否則 n
Keep this remote? y/e/d> y                     # 確認
Current remotes: ...
e/n/d/r/c/s/q> q                               # quit
```

### 2.3 驗證 remote 能用

```bash
rclone lsd gdrive:
```

看到你 Google Drive 最上層的資料夾清單 = OK。

---

## 3. 資料夾結構設計 / Folder structure design

*The directory layout used in the main article.*

### 3.1 Google Drive 端 / On Google Drive

```
YourName/
├── gcp-upload/        ← VM 同步上來的（VM → Drive）
│   ├── daily/         ← 日誌
│   ├── my-inbox/      ← 要給家人看的整理成果
│   └── ...
└── gcp-download/      ← 要給 VM 的（Drive → VM）
    ├── ideas-from-phone.md
    └── ...
```

**設計原則**：兩個方向用兩個資料夾、各自有明確 ownership。避免同一個資料夾雙向同步（rclone `sync` 是單向、會刪目標端的多餘檔案，雙向衝突很難收拾；`bisync` 能用但複雜）。

### 3.2 VM 端 / On the VM

```
~/claude-vm/
├── CLAUDE.md              # 給 Claude Code 讀的專案說明
├── daily/                 # 日誌主檔（結構化）
├── drive-upload/          # cron 會把這裡同步到 Drive
├── drive-download/        # cron 會把 Drive 的資料同步下來
├── my-inbox/              # 暫存、待整理
├── logs/                  # rclone log
└── .claude/               # claude 本地 state（auto-memory, history 等）
```

**設計原則**：

- `drive-upload/` 是**「要讓 Drive 看到的」輸出區**。
- `drive-download/` 是**「從 Drive 取回來的」輸入區**。
- `daily/`、`my-inbox/` 這類資料要上 Drive 的話，用 symlink 或 rsync 放進 `drive-upload/`，不要直接把 cron target 換掉。

---

## 4. 完整 crontab 設定 / Full crontab

### 4.1 開啟 crontab

```bash
crontab -e
```

### 4.2 完整內容 / Full content

```cron
# 環境變數（cron 預設 PATH 很窄，rclone 可能找不到）
PATH=/usr/local/bin:/usr/bin:/bin
SHELL=/bin/bash

# 每 30 分鐘：VM → Google Drive（上傳，以 VM 為主）
*/30 * * * * /usr/bin/flock -n /tmp/rclone-up.lock /usr/bin/rclone sync /home/$USER/claude-vm/drive-upload/ gdrive:YourName/gcp-upload/ --log-file=/home/$USER/claude-vm/logs/upload.log --log-level INFO

# 每 30 分鐘：Google Drive → VM（下載，以 Drive 為主），錯開 15 分鐘避免同時跑
15,45 * * * * /usr/bin/flock -n /tmp/rclone-down.lock /usr/bin/rclone sync gdrive:YourName/gcp-download/ /home/$USER/claude-vm/drive-download/ --log-file=/home/$USER/claude-vm/logs/download.log --log-level INFO

# 每週日凌晨 3 點清 14 天前的 log
0 3 * * 0 find /home/$USER/claude-vm/logs/ -name "*.log" -mtime +14 -delete
```

> 請把 `/home/$USER/` 替換成你實際的家目錄路徑（`echo $HOME` 查），把 `YourName` 替換成你 Google Drive 上的根資料夾名。

### 4.3 每個細節的「為什麼」/ Why each piece matters

| 設定 | 為什麼這樣寫 |
|---|---|
| `PATH=...` | cron 預設 PATH 不含 `/usr/local/bin` 之類，rclone 裝在那會找不到 |
| `flock -n /tmp/rclone-up.lock` | 前一次 sync 還沒跑完就被下一次排程啟動會 race，`-n` = 拿不到 lock 直接放棄（別堆積） |
| 上下行分開、錯開 15 分鐘 | 同時跑雙向 rclone 會打 Google API 兩倍量、更容易被 throttle |
| `--log-file` + `--log-level INFO` | cron 預設把 stdout 寄 email，沒 MTA 會卡；改寫檔案乾淨可追 |
| 每週清 14 天前 log | 不清的話半年後發現 `logs/` 已經幾 GB |

### 4.4 install crontab

```bash
# 編輯完 :wq 離開，cron daemon 會自動 reload
crontab -l   # 確認內容
```

### 4.5 手動觸發一次看看

```bash
# 先確保目錄有東西
echo "test $(date)" > ~/claude-vm/drive-upload/test.txt

# 手動跑一次上傳（繞過 flock 看原始輸出）
/usr/bin/rclone sync ~/claude-vm/drive-upload/ gdrive:YourName/gcp-upload/ -v

# 到 Google Drive 網頁確認 test.txt 出現
```

---

## 5. 驗證與 debug / Verify & debug

### 5.1 看 cron 真的跑了沒

```bash
# 系統 log 裡 cron 的啟動記錄
grep CRON /var/log/syslog | tail -20

# rclone 自己的 log
tail -50 ~/claude-vm/logs/upload.log
tail -50 ~/claude-vm/logs/download.log
```

預期看到類似：

```
2026/04/18 08:00:01 INFO  : Google drive root 'YourName/gcp-upload': Waiting for checks to finish
2026/04/18 08:00:02 INFO  :
Transferred:              0 B / 0 B, -, 0 B/s, ETA -
Elapsed time:         0.5s
```

### 5.2 rclone 本身的健康檢查

```bash
# 列出 remote 資料夾
rclone lsd gdrive:YourName/

# 看當前 token 狀態
rclone about gdrive:
```

### 5.3 flock 狀態

```bash
# 看有沒有卡住的 lock（應該沒有）
ls -la /tmp/rclone-*.lock
```

如果看到有 `.lock` 檔案存在 + 很舊，可能是上次 rclone 意外被 kill。`flock` 是以 file descriptor 為準，單純 `rm .lock` 不會影響真的在跑的 process，但通常交給 OS reboot 時自己清即可。

---

## 6. 常見坑 / Common pitfalls

### 6.1 OAuth token 過期

rclone 用的是 refresh token，理論上不會過期。但如果你在 Google 帳號安全頁把 rclone 的授權撤銷，會看到：

```
Failed to create file system for "gdrive:...": failed to refresh token: oauth2: cannot fetch token: 400 Bad Request
```

解法：回到第 2 節重新 `rclone config` 一次（選 edit 現有 remote 的 token）。

### 6.2 rclone sync 誤刪檔案

`rclone sync` 是**單向 mirror**，來源端刪了、目標端也會刪。如果你在手機上誤刪了 `gcp-download/` 裡的檔案，下次 sync 會把 VM 上的對應檔案也刪掉。

解法：

- 重要資料用 `rclone copy` 而非 `sync`（不刪目標端）。
- 開 Google Drive 的版本紀錄 / 垃圾桶 30 天保留，萬一誤刪還救得回來。

### 6.3 中文檔名在 Drive 端顯示亂碼

Ubuntu 24.04 預設 locale 應該是 `en_US.UTF-8`，沒問題。如果你看到亂碼，檢查：

```bash
locale
# 應該看到 LC_ALL, LANG 是 UTF-8
```

如果不是，`sudo dpkg-reconfigure locales` 改成 `en_US.UTF-8` 或 `zh_TW.UTF-8`。

### 6.4 rate limit

Google Drive API 有每日配額（一般帳號：每用戶 1,000,000,000 quota units / day，單次 read 1、write 10）。個人用情境幾乎不可能碰到，但如果你同步上萬檔案又很頻繁，會看到：

```
Error 403: User rate limit exceeded
```

解法：rclone 加 `--tpslimit 10` 降速，或把 cron 間隔從 30 分拉到 60 分。

### 6.5 cron 不跑

檢查 cron service 有沒有啟動：

```bash
sudo systemctl status cron
```

GCP Ubuntu 預設會開。如果是 minimal image 可能要 `sudo apt install cron && sudo systemctl enable --now cron`。

---

## 結語 / Closing

rclone 本身非常穩定，設好之後幾乎不用管。真正會卡的地方是**一開始的 OAuth**（headless VM 的那個 dance）和**中文路徑 / locale**。這兩個過了，後面就順到忘記它在背景跑。

回主文：[《手機一支走天下：用 GCP VM + Claude Code + systemd 打造個人 AI 工作站》](./gcp-claude-code-tmux-systemd.md)

---

*最後驗證環境 / Last verified: 2026-04-18 · Ubuntu 24.04 LTS · rclone v1.65+ · GCP e2-medium*
