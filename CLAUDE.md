# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Common Commands

### Development
```bash
npm install          # 安裝依賴項目
npm run dev          # 啟動開發伺服器（熱重載）
npm run build        # 建置生產版本
npm run preview      # 預覽建置結果
```

## Project Architecture

這是一個 Vue 3 + Vite 的專案，目標是建立一個 Chrome 擴充功能的待辦事項應用程式。

### 技術棧
- **Vue 3**: 使用 Options API 格式（非 Composition API）
- **Vite**: 建置工具和開發伺服器
- **Vue DevTools**: 開發工具支援

### 程式碼結構
```
src/
├── App.vue           # 主應用程式元件
├── main.js           # 應用程式進入點
├── assets/           # 靜態資源（CSS、圖片）
└── components/       # Vue 元件
    ├── ToDoForm.vue       # 新增待辦事項表單
    ├── ToDoItem.vue       # 單一待辦事項元件
    └── ToDoItemEditForm.vue # 編輯待辦事項表單
```

### 專案規範（基於 prompt.md）

#### 元件開發規則
- **必須使用 Options API 格式**，不使用 Composition API
- 事件名稱必須使用英文
- 所有元件都遵循特定的 props 和事件規範

#### 主要元件架構
1. **ToDoForm.vue**: 負責新增待辦事項，發出 "資料新增" 事件
2. **ToDoItem.vue**: 顯示單一待辦事項，支援編輯/刪除，發出 "checkbox變更"、"清單編輯"、"清單刪除" 事件
3. **ToDoItemEditForm.vue**: 編輯表單，發出 "清單編輯"、"取消編輯" 事件

#### 資料結構
- ToDoItems 陣列，每項包含 id（前綴 "todo-" + nanoid）、label、done 屬性
- 使用 computed 屬性計算完成狀況統計

### Chrome Extension Configuration
專案設計為 Chrome 擴充功能，需要相應的 manifest.json 配置（尚未實作）。

### Alias Configuration
- `@/` 指向 `src/` 目錄（在 vite.config.js 中配置）