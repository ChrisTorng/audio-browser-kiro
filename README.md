# Audio Browser

本機大量音檔的網頁瀏覽與管理工具，支援資料夾掃描、即時播放、循環、波形與頻譜、三星評分、描述、搜尋及鍵盤操作。評分與描述存於 SQLite；原始音檔維持原位。

## 開始使用

Node.js 18+ / npm 9+。建立專案根目錄的 `config.json`（支援 JSON5）：

```json
{
  "audioDirectories": [
    { "path": "../music-player", "displayName": "Music Library" }
  ]
}
```

```sh
npm install
npm run dev
```

正式模式：
```sh
npm run build
npm start
```

選擇資料夾及音檔，利用播放器、星級、描述、搜尋與篩選管理音樂。支援的鍵盤操作及音檔格式以畫面及應用程式為準。

## 開發

Node.js/Fastify、React、TypeScript、Vite、SQLite、Web Audio API / wavesurfer.js。執行 `npm test`；請先備份本機資料庫及設定再進行清理或升級。

[MIT License](LICENSE)。
