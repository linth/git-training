# Git Worktree

![alt text](image.png)

情境:
突然間，我收到一個緊急修改 C.py 檔案的一個小 bug 的緊急需求，需要開一個 branchC 來解決。
由於我的 A.py 與 B.py 都還在編輯中，我不想要 commit 或 stash，也不想把 A.py 與 B.py 編輯紀錄帶到 branchC 上，這時候我可以下這個指令：


## 指令1: 建立新的工作目錄並切換分支
```cli
$ git worktree add <path> <branch>
```

## 指令2: 列出目前專案中所有的工作目錄與對應分支
```cli
$ git worktree list
```

## 指令3: 刪除指定的工作目錄並清理紀錄
```cli
$ git worktree remove <path>
```

## 指令4: 清理已經被手動刪除的死掉 worktree 紀錄
```cli
$ git worktree prune
```

最終使用指令:
```cli
git worktree add ../new-git-traning -b feat
```

# Reference
- [Git Worktree：有效管理多個分支和工作目錄的秘訣](https://notes.boshkuo.com/docs/DevTools/Git/git-worktree)