# 楊琇惠｜履歷自傳

這是一個不需要建置工具的靜態一頁式履歷自傳網站，使用 HTML、CSS 與原生 JavaScript 製作，適合直接部署到 GitHub Pages。

## 一鍵部署到 GitHub Pages

1. 在 GitHub 建立一個新的 repository，建議名稱使用 `resume` 或 `yang-resume`。
2. 將本專案解壓縮後的所有檔案放到 repository 最外層，和 `index.html` 同一層。可以使用 `main` 或現有的 `master` 分支，或執行：

   ```bash
   git init
   git add .
   git commit -m "Deploy Yang Hsiu-Hui resume"
   git branch -M main
   git remote add origin https://github.com/YOUR_USERNAME/YOUR_REPOSITORY.git
   git push -u origin main
   ```

3. 到 repository 的 **Settings → Pages**，將 **Source** 設為 **GitHub Actions**。
4. 回到 **Actions** 頁面，等待 `Deploy resume to GitHub Pages` 完成。之後每次推送到 `main` 或 `master`，網站都會自動重新部署。

部署網址通常會是：

```text
https://YOUR_USERNAME.github.io/YOUR_REPOSITORY/
```

如果 repository 名稱是 `YOUR_USERNAME.github.io`，網址則會是：

```text
https://YOUR_USERNAME.github.io/
```

## 本機預覽

不需要安裝套件，可直接使用 Python 啟動：

```bash
python3 -m http.server 3000
```

接著開啟 `http://localhost:3000/`。

## 可修改的主要檔案

- `index.html`：履歷內容與頁面結構
- `styles.css`：暖色視覺與響應式版面
- `script.js`：手機選單與滾動進場效果
- `yang-profile.jpg`：個人照片
- `.github/workflows/deploy-pages.yml`：GitHub Pages 自動部署設定
