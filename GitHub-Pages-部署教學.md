# 🚀 GitHub Pages 部署教學

## 所需文件清單
- ✅ index.html（主要網站文件）
- ✅ README.md（倉庫說明）
- ✅ 部署指南.md（本文件）

---

## 📝 詳細步驟

### 第一步：創建 GitHub 帳號
1. 前往 https://github.com
2. 點擊右上角 **Sign up**
3. 填寫郵箱、密碼、用戶名
4. 完成驗證

---

### 第二步：創建新倉庫（Repository）

1. 登入後點擊右上角的 **+** 號
2. 選擇 **New repository**

3. 填寫倉庫資訊：
   ```
   Repository name: ai-image-generator
   Description: AI 圖片生成器 - 簡約風格
   ✅ Public（公開）
   ✅ Add a README file
   ```

4. 點擊 **Create repository**

---

### 第三步：上傳文件

#### 方法 A：網頁上傳（推薦新手）

1. 在倉庫頁面，點擊 **Add file** → **Upload files**

2. **把這三個文件拖進去**：
   - `index.html`
   - `README.md`（會覆蓋自動生成的）
   - `部署指南.md`

3. 在下方填寫提交信息：
   ```
   Commit message: 上傳 AI 圖片生成器
   ```

4. 點擊 **Commit changes**

#### 方法 B：使用 Git（進階）

```bash
# 1. Clone 倉庫
git clone https://github.com/你的用戶名/ai-image-generator.git

# 2. 進入資料夾
cd ai-image-generator

# 3. 複製文件到這裡
# 把 index.html, README.md, 部署指南.md 放進來

# 4. 添加文件
git add .

# 5. 提交
git commit -m "上傳 AI 圖片生成器"

# 6. 推送
git push
```

---

### 第四步：啟用 GitHub Pages

1. 在倉庫頁面，點擊 **Settings**（設定）

2. 左側選單滾動到 **Pages**

3. 在 **Build and deployment** 區域：
   - **Source**: Deploy from a branch
   - **Branch**: 
     - 選擇 `main`
     - 選擇 `/ (root)`
   - 點擊 **Save**

4. 等待 1-3 分鐘

5. 頁面頂部會出現綠色提示：
   ```
   Your site is live at https://你的用戶名.github.io/ai-image-generator/
   ```

---

### 第五步：訪問你的網站

在瀏覽器輸入：
```
https://你的用戶名.github.io/ai-image-generator/
```

🎉 **完成！你的網站已經上線了！**

---

## 🔧 後續設置

### 啟用 API 功能

目前網站的 API 功能需要配置才能使用。你有兩個選擇：

#### 選項 1：使用 Hugging Face（推薦免費）

1. 註冊 https://huggingface.co/
2. 獲取 Access Token
3. 修改 `index.html` 中的 API 端點

#### 選項 2：使用 Anthropic API

1. 註冊 https://console.anthropic.com/
2. 獲取 API 金鑰
3. 添加到代碼中

**⚠️ 安全提醒**：不要直接把 API 金鑰放在前端代碼！應該使用：
- Vercel/Netlify Serverless Functions
- 自建後端 API
- 環境變數

---

## 📱 自訂域名（可選）

如果你有自己的域名（例如 `mysite.com`）：

1. 在倉庫根目錄創建 `CNAME` 文件
2. 文件內容只寫一行：`mysite.com`
3. 在域名服務商設置 DNS：
   ```
   Type: CNAME
   Name: @
   Value: 你的用戶名.github.io
   ```

---

## 🐛 常見問題

### Q: 404 錯誤？
A: 確認 `index.html` 在根目錄，並且已啟用 Pages

### Q: 圖片生成失敗？
A: 需要配置 API 金鑰，見上方 API 設置

### Q: 修改後沒更新？
A: GitHub Pages 有緩存，等 5-10 分鐘或清除瀏覽器緩存

### Q: 想要 HTTPS？
A: GitHub Pages 預設就是 HTTPS，不用設置

---

## 🎨 修改網站

你可以直接在 GitHub 網頁編輯：

1. 點擊 `index.html`
2. 點擊右上角鉛筆圖示（Edit this file）
3. 修改代碼
4. 點擊 **Commit changes**
5. 等待 1-2 分鐘自動更新

---

## 📊 查看訪問統計（可選）

可以添加 Google Analytics：

1. 註冊 Google Analytics
2. 獲取追蹤代碼
3. 在 `index.html` 的 `<head>` 中添加代碼

---

## 💡 進階優化

- [ ] 添加 favicon
- [ ] 添加 Open Graph meta tags（分享預覽）
- [ ] 設置 robots.txt
- [ ] 使用 CDN 加速
- [ ] 添加 PWA 支持

---

## 📞 需要幫助？

如果遇到問題，可以：
- 查看 GitHub Pages 官方文檔
- 在倉庫開 Issue
- 詢問 ChatGPT/Claude

祝你部署順利！🚀
