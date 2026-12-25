# 許家羚的數位日誌

復古電腦桌面風格的個人作品集，可以開視窗看故事、作品，也能和 AI 分身聊天。

## 功能

- 桌面、視窗和圖示介面，雙擊打開作品
- 個人故事與學習歷程
- 作品展示與技能面板
- AI 分身聊天

## 開始使用

需要 Node.js 20 以上。

```bash
git clone https://github.com/cometjolin-cmyk/JolinWeb.git ./JolinWeb
cd ./JolinWeb
npm install
cp .env.example .env    # 再把 .env 裡的 GEMINI_API_KEY 換成自己的金鑰
npm run dev
```

打開 http://localhost:3000 。

金鑰可以到 [Google AI Studio](https://aistudio.google.com/api-keys) 申請。沒有金鑰仍可瀏覽，只有聊天功能不能用。 不要把 `.env` 上傳到 GitHub。

建置正式版本：`npm run build`，結果在 `dist/`。

## 怎麼用

雙擊桌面圖示打開內容。想了解某件作品，也可以直接問聊天視窗。

## 使用技術

React、TypeScript、Vite、Tailwind CSS、D3、Recharts、Gemini API

## 檔案說明

`src/constants.ts`：個人資料、作品和連結，更新內容改這裡。

## 已知限制

- Gemini 金鑰會被打包進網頁程式。公開部署時，任何人都能從瀏覽器看到金鑰，所以只適合本機使用，或把呼叫 AI 的部分移到後端。
- `src/constants.ts` 有個人電子郵件，公開後可能收到垃圾信。
