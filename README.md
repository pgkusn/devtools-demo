# Vue DevTools Standalone App 基本使用範例

這是一個展示如何使用 Vue DevTools Standalone 的完整範例專案。

## 📋 專案介紹

此專案展示了如何設定和使用 Vue DevTools Standalone App，讓您可以在獨立的桌面應用程式中調試 Vue 3 應用程式。

## 🚀 快速開始

### 1. 安裝依賴

```bash
npm install
```

### 2. 啟動 Vue DevTools

在第一個終端機視窗中執行：

```bash
npm run devtools
```

這會啟動 Vue DevTools Standalone 應用程式，預設會在 `http://localhost:8098` 運行。

### 3. 啟動開發伺服器

在第二個終端機視窗中執行：

```bash
npm run dev
```

這會啟動 Vite 開發伺服器，應用程式將在 `http://localhost:3000` 運行。

### 4. 開始調試

1. 在瀏覽器中開啟 `http://localhost:3000`
2. Vue DevTools 會自動偵測並連接到您的應用程式
3. 在 DevTools 視窗中，您可以看到：
   - **組件樹狀結構**
   - **組件的 props 和 state**
   - **事件歷史**
   - **性能指標**
   - 以及更多調試資訊

## 📁 專案結構

```
devtools-demo/
├── index.html              # HTML 入口檔案（包含 DevTools 連線腳本）
├── package.json            # 專案設定檔
├── vite.config.js          # Vite 設定檔
├── src/
│   ├── main.js            # Vue 應用程式入口
│   └── App.vue            # 主要組件（包含多個範例）
└── README.md              # 說明文件
```

## 🔧 兩種連接方式

### 方式 1: HTML Script 標籤（本專案使用）

在 `index.html` 中加入：

```html
<script src="http://localhost:8098"></script>
```

這種方式最簡單，適合大多數使用情境。

### 方式 2: JavaScript API

在 `main.js` 中使用：

```javascript
import { devtools } from '@vue/devtools'

if (import.meta.env.DEV) {
  devtools.connect(/* host, port */)
}
```

這種方式提供更多控制權，但需要在建立 Vue 應用程式之前執行。

## 📱 遠端設備調試

如果需要在遠端設備（如手機）上調試，請修改 `index.html`：

```html
<script>
  window.__VUE_DEVTOOLS_HOST__ = '192.168.1.100' // 您的本機 IP
  window.__VUE_DEVTOOLS_PORT__ = '8098'
</script>
<script src="http://192.168.1.100:8098"></script>
```

## 🎯 範例功能

本專案包含三個互動式範例：

1. **計數器** - 展示響應式狀態 (`ref`)
2. **待辦事項** - 展示陣列操作和條件渲染
3. **使用者資訊** - 展示表單綁定和響應式物件 (`reactive`)

## 🔍 DevTools 使用技巧

- 點擊組件可以查看其詳細資訊
- 修改 DevTools 中的狀態值可以即時更新畫面
- 使用時間旅行功能查看狀態變化歷史
- 檢查組件的渲染性能

## 📚 參考資源

- [Vue DevTools 官方文檔](https://devtools.vuejs.org/)
- [Standalone App 指南](https://devtools.vuejs.org/guide/standalone)
- [Vue 3 官方文檔](https://vuejs.org/)

## ⚠️ 注意事項

- 確保先啟動 `vue-devtools` 再啟動應用程式
- DevTools 預設在 port 8098 運行
- 應用程式預設在 port 3000 運行
- 僅在開發環境中使用 DevTools

## 📝 授權

MIT
