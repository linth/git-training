# 01　參與開源專案，從 Issue 到 PR

[回指令速查](README.md) · [自己做專案](02-solo.md) · [和 AI 分工](03-ai.md)

**先看規則 → 同步主線 → 開分支 → 改、測、提交 → 推分支 → 開 PR → 同一分支補修。**

先讀專案的 README、CONTRIBUTING 和 Issue。確認問題能重現、沒有人正在修，並看清楚測試方式、目標分支與 PR 模板。大改動先在 Issue 討論，小修正一次處理一件事。

## 先選一條路

| 你在專案裡的角色 | 怎麼開始 | 改完推去哪裡 |
| --- | --- | --- |
| 外部貢獻者，沒有寫入權限 | 在 GitHub Fork 一份到自己帳號，再 clone 自己的 Fork | 自己的 Fork，然後向原專案開 PR |
| 協作者，可以推功能分支 | 直接 clone 原專案，略過 Fork | 同一個專案的功能分支，然後開 PR |

**Fork 是放在 GitHub 的副本，clone 是下載到電腦，PR 是請維護者把你的修改合進去。** 這裡用 `linth/git-training` 的 `master` 示範。別的專案若用 `main`，就把範例中的 `master` 換成 `main`。

> 只想練習，可以做到本機 commit 就停，或只對自己控制的測試專案開 PR。請勿送練習用 PR 給原作者。下面的 `git-contrib` 是另一個資料夾，不必改動現有教材的遠端。

## 1　第一次設定 Fork

在 GitHub 完成 Fork 後，複製**自己那份**的 HTTPS 網址。請在全新的 `git-contrib` 資料夾練習。指令逐行執行，若 clone 失敗就停下來。

```powershell
Set-Location E:\github_project
$forkUrl = Read-Host "貼上自己 Fork 的 HTTPS 網址"
git clone $forkUrl git-contrib
Set-Location .\git-contrib
git remote add upstream https://github.com/linth/git-training.git
git remote -v
```

記住兩個名字。**從 `upstream` 拿更新，往 `origin` 推修改。** 這是本例取的名字，先看網址確認。若是直接 clone 原專案，`origin` 就是原專案。

## 2　每個任務都從最新主線開分支

先看 `git status -sb`，有未完成的修改就先處理。以下兩段依權限**只選一段**。

**有 Fork**　把原專案的進度帶回本機，再開分支。

```powershell
git switch master
git fetch upstream
git merge --ff-only upstream/master
git switch -c fix/mul-output
```

**有寫入權限，直接在原專案工作**　進入乾淨的原專案 clone，已追蹤 `origin/master` 時執行。

```powershell
git switch master
git pull --ff-only
git switch -c fix/mul-output
```

若更新被拒絕，先用 `git log --oneline --graph --all -12` 看分岔，別繼續開分支。第一次提交前，確認[作者姓名與信箱](02-solo.md)已設定。

## 3　改一件事，推自己的功能分支

例如把 `main.py` 最後的 `mul(2, 3)` 改成 `print(mul(2, 3))`。檢查差異，依專案規定測試。本例有 Python 時執行 `python main.py`，預期最後一行是 `6`。

```powershell
git status -sb
git diff -- main.py
git add -- main.py
git diff --staged
git commit -m "印出乘法範例的計算結果"
git diff master...HEAD
```

確認只含這個任務的修改，且 `git remote -v` 顯示的 `origin` 是你能推送的地方。準備好分享才執行 `git push -u origin fix/mul-output`。

## 4　送 PR，收到意見繼續用同一支

在 GitHub 建立 Pull Request，確認方向。**來源是你改的分支，目標是維護者要收的分支。**

```text
你的 fix/mul-output（head / compare） ──▶ 原專案 master（base）
```

說明寫三件事就好。若有相關 Issue，附上編號。

> **問題**　乘法範例算出了值，終端機卻看不到結果。
>
> **改動**　印出回傳值，保留原本的乘法函式。
>
> **驗證**　填入實際執行的測試與結果。未執行時，說明還沒測到的部分。

| 遇到的事 | 下一步 |
| --- | --- |
| CI 自動測試失敗 | 打開失敗的檢查，看第一個錯誤，在本機重現、修正並重測 |
| 維護者請你改 | 留在 `fix/mul-output`，修改後再 `git add -- main.py`、`git diff --staged`、`git commit -m "依審查意見調整輸出"`、`git push`。原 PR 會更新，回覆改了什麼 |
| PR 與主線衝突 | 若專案允許 merge，在功能分支 `git fetch upstream` → `git merge --no-edit upstream/master`。直接協作改用 `origin`。按[衝突處理步驟](02-solo.md)解決，再測試、推送 |
| 輪到你審 PR | 先讀目的和測試結果，再看變更檔案。確認沒有混入無關改動，提出具體修改建議或核准 |

## 5　PR 已合併，更新主線

**Fork 路線**　在工作區乾淨時執行。最後一行把本機更新帶回自己 GitHub 上的 Fork。

```powershell
git switch master
git fetch upstream
git merge --ff-only upstream/master
git push origin master
```

**直接協作**　只要 `git switch master` → `git pull --ff-only`。兩條路都不需要再手動合一次 PR。確認遠端已合併、修改都在主線後，可用 `git branch -d fix/mul-output` 刪除本機分支。若 Git 提示未合併，先保留分支並核對 PR，尤其是多筆提交被壓成一筆（squash）的情況。

GitHub 圖文說明可參考[從 Fork 開 PR](https://docs.github.com/en/pull-requests/how-tos/create-pull-requests/creating-a-pull-request-from-a-fork)和[同步 Fork](https://docs.github.com/en/pull-requests/how-tos/work-with-forks/syncing-a-fork)。
