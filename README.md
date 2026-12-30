# 個人履歷網站

這是一個溫暖柔和、以文字與經歷排版為主的純靜態個人履歷網站（HTML / CSS / JavaScript），無需安裝任何套件或打包工具，即可直接放上 **GitHub Pages** 免費託管。

## 檔案說明

- `index.html`：網站內容與結構（姓名、關於我、經歷、學歷、專長、聯絡方式）
- `styles.css`：溫暖米白與大地色系排版樣式、響應式設計與列印 / PDF 樣式
- `script.js`：年份自動更新、列印按鈕、一鍵複製 Email 與淡入動畫

## 1. 修改個人資料

直接用文字編輯器（例如 VS Code、記事本）打開 `index.html`，將以下範例文字替換成你的資料：

- `你的名字`（標題、導覽列、頁首、頁尾）
- `你的英文名字 · 職稱 / 專業領域 · 居住城市`
- `hello@example.com`（記得同時修改 `mailto:`、`data-email` 與顯示文字）
- `https://github.com/your-username`、`https://www.linkedin.com/`
- `01 關於我`、`02 經歷`、`03 學歷`、`04 專長與語言` 的內容

## 2. 本機預覽

直接雙擊 `index.html`，即可在瀏覽器預覽網站效果。

## 3. 放上 GitHub Pages（免安裝 Git 的網頁上傳法）

由於目前環境尚未安裝 Git，你可以直接用瀏覽器在 2 分鐘內完成上架：

1. 前往 [GitHub](https://github.com/) 並登入（或註冊帳號）。
2. 點擊右上角 **`+`** → **`New repository`**。
3. **Repository name** 填入：
   ```text
   你的GitHub帳號.github.io
   ```
   （例如帳號是 `ming`，就填 `ming.github.io`）
4. Visibility 選擇 **`Public`**，然後點擊 **`Create repository`**。
5. 進入新建立的 Repository，點擊 **`uploading an existing file`**。
6. 將這個資料夾中的 `index.html`、`styles.css`、`script.js` 拖曳上傳（建議一併上傳 `README.md`）。
7. 下方填寫 Commit message（例如 `Initial personal resume website`），點擊 **`Commit changes`**。
8. 等待約 1–2 分鐘，打開瀏覽器造訪：
   ```text
   https://你的GitHub帳號.github.io
   ```
   你的個人網站就正式上線了！

> 若未看到網站，請到該 Repository 的 **Settings** → **Pages**，確認 **Source** 設為 `Deploy from a branch`，Branch 選 `main` / `/ (root)`，再按 **Save**。

## 4. 未來用 Git 指令更新（選用）

如果你之後安裝了 [Git for Windows](https://git-scm.com/download/win)，也可以在終端機用以下指令推送更新：

```bash
git init
git add .
git commit -m "Initial personal resume website"
git branch -M main
git remote add origin https://github.com/你的GitHub帳號/你的GitHub帳號.github.io.git
git push -u origin main
```
