# Git 日常速查｜Windows PowerShell

**想邊做邊學？** 在專案根目錄雙擊 [index.html](../index.html)，開啟離線 Git 練習室。從第 1 課模擬日常提交，再到第 2 課建立自己的練習專案。

**看 → 選 → 存 → 傳**。每次只存一件能說清楚的事。想不起指令時，先打 `git status`。

```text
工作區（正在改） ── add ──▶ 暫存區（選好了） ── commit ──▶ 本機紀錄 ── push ──▶ 遠端
              ↑ git diff                 ↑ git diff --staged
```

| 今天想做什麼？ | 從這裡開始 |
| --- | --- |
| 看懂別人改了什麼 | 往下看「讀一筆真實提交」，不必設定帳號 |
| 參與開源專案、修 Issue、送 PR | [01　從 Fork 到回應審查](01-open-source.md) |
| 自己開專案、改功能、推到 GitHub | [02　用教材的乘法函式練一輪](02-solo.md) |
| 交給 AI 改、驗收，或同時分工 | [03　從一個分支到兩個工作資料夾](03-ai.md) |

如果不熟悉 Git，先讀下面的真實提交，再做第 02 篇。想參與別人的專案，直接看第 01 篇。各篇都用 PowerShell，看到 `檔名`、`提交代碼` 這類中文字樣時，請換成實際值。

## 讀一筆真實提交

在 PowerShell 逐行執行。這四行只讀取資料，看到分頁按 `q` 離開。

```powershell
Set-Location E:\github_project\git-training
git status -sb
git log --oneline --graph --all -8
git show a552592 -- main.py
```

找綠色或行首有 `+` 的程式碼。這次新增了 `mul(a, b)`，也呼叫了 `mul(2, 3)`。**為什麼看不到 6？** 函式回傳結果後，呼叫端沒有把它印出來。這就是開源和個人練習要改的地方。

> [這份教材](../README) 的主分支叫 `master`。個人專案範例用 `main`。用 `git branch --show-current` 看自己所在的分支，`git branch -a` 可看到 `origin/HEAD -> origin/master` 這類預設分支提示。

## 每天用的四步

以下假設你在自己的專案，已改好 `main.py`，且目前分支已連到自己的遠端。**逐步看完輸出再繼續。**

| 動作 | 指令 | 要回答的問題 |
| --- | --- | --- |
| 看 | `git status -sb` → `git diff` | 在哪個分支？改了哪些檔案、哪些行？ |
| 選 | `git add -- main.py` → `git diff --staged` | 這次只想存這些嗎？ |
| 存 | `git commit -m "印出乘法結果"` | 這筆本機紀錄做了什麼？ |
| 傳 | `git push` | 要把提交傳到遠端嗎？只在本機練習可以跳過。 |

**最容易搞混的地方**　`add` 選的是當下的內容。之後再改同一檔，新的修改要重新選。想只選其中幾段，用 `git add -p -- main.py`，按 `y` 收、`n` 跳過、`q` 結束。只有在目前目錄和子目錄的變更都想提交時，才用 `git add .`。

| `git status -sb` 出現 | 意思 | 接下來看 |
| --- | --- | --- |
| `?? notes.md` | 新檔，Git 還沒追蹤 | 先開檔讀，普通的 `diff` 看不到它 |
| ` M main.py` | 改了，還沒選 | `git diff` |
| `M  main.py` | 已經選好 | `git diff --staged` |
| `MM main.py` | 選完又改了 | 兩種 diff 都看 |
| 只有 `## main...origin/main [ahead 1]` | 本機比上次取得的遠端紀錄多一筆 | `git log -1 --oneline`，確認後再推 |

看檔名前兩欄，**左邊是已暫存，右邊是未暫存**。`--staged` 和 `--cached` 意思相同。

## 三種流程，一次看懂

| 情境 | 記住順序 |
| --- | --- |
| 自己的小專案 | 在自己的分支改一件事 → 測試 → 看、選、存 → 有遠端才傳 |
| 開源貢獻 | 同步原專案 → 開分支 → 改、測、提交 → 推自己的分支 → 開 PR → 同一分支補修 |
| AI 協作 | 先留乾淨起點 → 分支或 worktree → 交辦 → 驗收差異和測試 → 決定是否合併 |

舊教學常用 `git checkout` 切分支。記住 **`switch` 切換，`switch -c` 建立並切換**。若只有 `origin/dev`，可用 `git switch --track origin/dev` 建立本機追蹤分支。

## 每天開工和收工

| 我要做什麼 | 指令 |
| --- | --- |
| 建全新專案／下載現有專案 | 二選一。新專案用 `git init -b main`，已有專案用 `git clone 專案網址` |
| 更新目前分支 | 工作區乾淨且有追蹤遠端時用 `git pull --ff-only`。兩邊各有新提交時會停下來 |
| 換工作／開新功能 | 切到已有分支用 `git switch main`，從目前位置另開用 `git switch -c feat/output` |
| 第一次推新分支 | `git push -u origin feat/output` 設定追蹤，之後在該分支用 `git push` |
| 合回自己的主線 | `git switch main` → `git merge --ff-only feat/output`。有 PR 的專案由維護者合併 |

## 卡住時，按情境查

| 我想… | 做法 |
| --- | --- |
| 確認會推去哪 | `git remote -v` 看網址，`git branch -vv` 看每個分支追蹤誰 |
| 只抓遠端消息，先不動檔案 | `git fetch origin`，再用 `git log --oneline HEAD..origin/main` 看遠端多了哪些提交 |
| 看某檔的歷史 | `git log --oneline -- main.py`，再用 `git show 提交代碼 -- main.py` 看內容 |
| 加錯檔，保留修改 | 有過首次提交後，用 `git restore --staged -- main.py` 取消暫存 |
| 確定不要尚未暫存的修改 | 先看 `git diff -- main.py`，確定才用 `git restore -- main.py`。**這會丟掉未暫存的修改** |
| 暫時換工作 | `git stash push -u -m "乘法做到一半"`，回原分支後 `git stash list`，確認最新一筆是它再 `git stash pop` |
| 撤銷已分享的一般提交 | 工作區乾淨時用 `git revert --no-edit 提交代碼`，產生一筆反向提交，確認後再推 |
| 同時有兩件事 | 用 [worktree](03-ai.md) 讓不同分支各有自己的資料夾 |

> **分支分岔、推送被拒或合併衝突**　先停下來看 `git status`，照[個人篇的排查步驟](02-solo.md)處理。別急著強推或清空工作區。

**記憶小測驗**　`git add` 後，`git diff` 空白，改動去哪了？　→　用 `git diff --staged` 看即將提交的內容。
