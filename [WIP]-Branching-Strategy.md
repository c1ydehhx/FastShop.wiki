`main`, `frontend`, `backend`, `feature`, `hotfix`

## The main branches

以下 branch 會一直存在 (and they should be protected)

- `main`
- `frontend`
- `backend`

所有併入 `main` 的動作都必須經過 pull request 和 2 位以上的 reviewer approve。
結束了一個週期的功能開發之後會併入 `main`。因為我們的前後端在不同的分支上開發，而我們的開發規模不必要再建立一個 `develope`，
因此我們容許 `main` 上出現衝突，但須優先修復，盡量保持 production ready。

### Developping branches

#### 開始新的開發週期

當每次決定下一個週期要完成的 feature 之後，我們在 *GitHub Issues* 上新增一個 feature list 條列這些功能，而後`frontend` 和 `backend` 會將 `main` 併入以取得最新狀態，各自帶開進行開發。

```bash
$ git checkout frontend
$ git merge --no-ff main
```

#### 結束開發週期

當此週期的 feature list 上的項目都完成，且通過 CI workflow，我們稱「此週期開發結束」(前後端分開)，併入 `main`。

```bash
$ git checkout main
$ git merge --no-ff frontend
```

## Supporting branches

我們用 *GitHub Issues* 來 track 我們的 work in progress。

### Feature branches

#### 開始開發一個新功能

從 feature list 中挑選一個 feature，然後開一個新的 issue 來描述其細節，接著根據其是前或後端來選擇他從哪個 branch 分支。
假設要新增「商品搜尋」，其細節應該包含前後端各自需實作的內容：

Issue #10
- [ ] 新增搜尋欄 (frontend)
- [ ] 新增對資料庫的 `SELECT` SQL (backend)
- [ ] 提供搜尋 api (backend)

##### feature 分支的命名

`{issue number}-{sub issue number (if necessary)}-{feature description}`

對前端而言只有一件事要做，因此不需要 sub issue number。先從 `frontend` 切出分支。

```bash
$ git checkout -b 10-add-search-bar frontend
```

對後端而言有兩件事情，因此需進行細分標號（按照預期開發順序），即 sub issue number，

1. 新增對資料庫的 `SELECT` SQL
2. 提供搜尋 api

```bash
$ git checkout -b 10-1-support-select-sql backend
```

#### 結束一個新功能的開發

當 feature 開發完成且通過 CI workflow 後，即可提出 pull request，並設定讓對應的 issue 在此 PR 成功併入後 close。
須經過 1 位 reviewer approve 後才可併入對應的前後端分支。若導致 broken，必須解決後才可進行下個新功能的開發。

```bash
$ git checkout frontend
$ git merge --no-ff 10-add-search-bar
```

### Hotfix branches

