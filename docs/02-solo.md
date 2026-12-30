# 02　自己做一個小功能

[回速查表](README.md) · [下一篇，和 AI 分工](03-ai.md)

**目標**　讓教材的 `main.py` 印出 `2 × 3` 的結果。先在本機完成一次「開分支 → 改一件事 → 合回來」。前 3 步都不用 GitHub 帳號。

## 1　建立自己的專案，只做一次

在 PowerShell 逐段執行。請用全新的 `git-lab` 資料夾，若已存在就換名字，後續指令和 AI 篇的路徑也要一起換。只複製程式，原教材的歷史和遠端都留在原處。

```powershell
Set-Location E:\github_project
git init -b main git-lab
Set-Location .\git-lab
Copy-Item ..\git-training\main.py .
Copy-Item ..\git-training\usecase-worktree\*.py .
'.env', '.venv/', '__pycache__/' | Set-Content -Encoding ascii .gitignore
git status -sb
```

預期看到 `.gitignore`、`main.py`、`A.py`、`B.py`、`C.py` 標成 `??`。後三個檔案留給下一篇。實際開發也要先排除密碼、金鑰和本機環境。`.gitignore` 對已追蹤的檔案不會自動生效。

**第一次提交前**，用 `git config user.name`、`git config user.email` 查作者。若尚未設定，先用下面兩行替這個練習專案設定。範例是假名與示範信箱，請在提交前換成想公開的署名與信箱。這只影響目前專案，與 GitHub 登入分開。

```powershell
git config user.name "Git Learner"
git config user.email "learner@example.com"
```

選好五個檔案，檢查清單後存下第一筆紀錄。

```powershell
git add -- .gitignore main.py A.py B.py C.py
git diff --staged --stat
git commit -m "建立計算範例"
git status -sb
```

看到只剩 `## main` 就有了乾淨的起點。

> **已經有專案？** 已有本機儲存庫就直接進該目錄。遠端已有程式就用 `git clone 專案網址` 下載一次，進入下載的資料夾。跳過建檔步驟，記得確認作者資訊。

## 2　改一件事，存一次

很小的個人修改可以直接在主分支「看、選、存」。想嘗試功能、隨時比較前後，先開分支。

```powershell
git switch -c feat/output
```

用編輯器打開 **`E:\github_project\git-lab\main.py`**，把最後一行的 `mul(2, 3)` 改為 `print(mul(2, 3))`，保留縮排並存檔。

```powershell
git status -sb
git diff -- main.py
```

**先驗收**　差異應該只有一行呼叫被換掉。如果有 Python，執行 `python main.py`，最後一行應該是 `6`。沒有 Python 也可以繼續練 Git。

```powershell
git add -- main.py
git diff
git diff --staged
```

現在第一個 diff 應該空白，第二個才看得到剛才那行。確認無誤再存。

```powershell
git commit -m "印出乘法結果"
git log --oneline main..HEAD
git diff main...HEAD
git status -sb
```

`HEAD` 指向目前的版本。`log main..HEAD` 列出這個分支比主線多的提交，`diff main...HEAD` 看從共同起點到現在的檔案變化。

## 3　合回主線

**先站到要接收變更的分支，再指定來源。** 確認沒有待處理的修改後執行。

```powershell
git switch main
git merge --ff-only feat/output
git log --oneline -2
git status -sb
```

預期看到「印出乘法結果」與「建立計算範例」，工作區只剩 `## main`。這就是一次完整的本機開發。確認已合併後，可用 `git branch -d feat/output` 清掉本機功能分支。

`--ff-only` 只允許主線直接往前移。如果兩邊各有新提交，Git 會停下來，這時先看下方的分岔處理。

## 4　想放到自己的 GitHub 時再做

在 GitHub 建立**自己的空白儲存庫**，先不要加入 README、授權檔或 .gitignore。從該頁複製 HTTPS 網址。先用 `git remote -v` 確認尚無 `origin`，再執行以下指令。請勿貼上教材的網址。

```powershell
$url = Read-Host "貼上你自己的空白儲存庫 HTTPS 網址"
git remote add origin $url
git remote -v
```

確認網址與擁有者正確，才執行 `git push -u origin main`。第一次可能需要登入。`origin` 是遠端的簡稱，`-u` 記住這個分支要追蹤的遠端分支。

| 下次開工 | 完成時 |
| --- | --- |
| `git status -sb` 確認乾淨 → `git switch main` → `git pull --ff-only` | 重複第 2、3 步，換一個功能分支名，合回 `main` 後 `git push` |

**需要別人審查時**，改走 Pull Request（PR）流程。在第 2 步提交完、仍在功能分支時，執行 `git push -u origin feat/output`，到 GitHub 建立從 `feat/output` 指向 `main` 的 PR。等線上合併後，本機 `git switch main` 再 `git pull --ff-only`，跳過第 3 步的本機合併。若要貢獻別人的專案，參考[開源篇](01-open-source.md)。

## 遇到分岔或衝突時再查

**推送被拒絕**　若錯誤是 `non-fast-forward` 或 `fetch first`，代表遠端有本機未包含的提交。以可直接推送的個人 `main` 為例，先確認目前在 `main` 且工作區乾淨。

```powershell
git fetch origin
git log --oneline --graph --decorate --all -12
```

確認要保留雙方修改後，執行 `git merge --no-edit origin/main`。若有衝突，依下方方式解決。合併成功並測試後再 `git push`。遇到登入或權限錯誤就先檢查帳號和 `git remote -v`，不要強推。

**本機兩個分支分岔**　假設本機 `main` 已更新，和 `feat/output` 各自有新提交，想保留兩邊的工作。確認工作區乾淨，在功能分支整合主線。

```powershell
git switch feat/output
git merge --no-edit main
```

這個功能分支整合成功並測試後，就能回第 3 步。

**合併發生衝突時，選一條路。**

- **繼續合併**，用 `git status` 找檔案。若是 `main.py`，編輯並保留正確內容，移除 `<<<<<<<`、`=======`、`>>>>>>>`。測試後 `git add -- main.py`，看 `git diff --staged`。所有衝突都解完再 `git commit -m "解決合併衝突"`。
- **想先取消**，仍在合併衝突中時用 `git merge --abort`，回到合併前。
