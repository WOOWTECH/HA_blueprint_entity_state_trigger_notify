# 通用感測器觸發雙通知 Blueprint

任意實體狀態改變時，同步送出「持久通知 + notify.notify」；支援時間/星期條件與可選 Global Condition。

## 功能特點

- **多實體支援**：可選擇多個實體，任一狀態改變即觸發
- **雙重通知**：同時發送持久通知（Persistent Notification）與 notify.notify 推播
- **時間條件**：可設定生效時間範圍
- **星期條件**：可指定生效的星期幾
- **Global Conditions**：支援任意額外條件（如：特定狀態、數值比較等）
- **自訂內容**：通知標題與內容支援 Jinja2 模板
- **自動產生**：標題/內容留空時自動產生，包含區域、狀態變化等資訊

## 安裝方式

### 方法一：透過 URL 匯入

1. 前往 Home Assistant
2. 設定 → 自動化與場景 → 藍圖
3. 點擊右下角「匯入藍圖」
4. 輸入 URL：
   ```
   https://github.com/woowtech/ha-blueprints/blob/main/automation/entity_state_trigger_notify.yaml
   ```

### 方法二：手動安裝

1. 將 `entity_state_trigger_notify.yaml` 複製到：
   ```
   /config/blueprints/automation/woowtech/
   ```
2. 前往 開發者工具 → YAML → 重新載入自動化

## 使用說明

### 基本設定

1. **觸發實體**：選擇要監控的實體（可複選）
2. **執行時間**（選填）：設定開始/結束時間與生效星期
3. **Global Conditions**（選填）：加入額外條件
4. **通知內容**（選填）：自訂標題與內容

### 可用變數（Jinja2）

在自訂通知內容時，可使用以下變數：

| 變數 | 說明 |
|------|------|
| `trigger.entity_id` | 觸發的實體 ID |
| `trigger.from_state.state` | 變更前狀態 |
| `trigger.to_state.state` | 變更後狀態 |
| `now()` | 當前時間 |

### 預設通知格式

```
標題：狀態變化 - {實體名稱}
內容：
  時間：2026-01-28 10:30:00
  區域：客廳
  狀態：off ➜ on
```

## 範例

### 範例一：門窗感測器通知

監控所有門窗感測器，狀態改變時發送通知：

- 觸發實體：選擇所有 `binary_sensor.door_*` 或 `binary_sensor.window_*`
- 時間條件：全天（預設）
- 通知內容：留空（使用預設格式）

### 範例二：工作時間設備監控

僅在上班時間監控特定設備：

- 觸發實體：`switch.office_equipment`
- 開始時間：`09:00:00`
- 結束時間：`18:00:00`
- 生效星期：週一至週五

### 範例三：搭配 Global Condition

僅當家中有人時才發送通知：

- 觸發實體：任意感測器
- Global Conditions：
  ```yaml
  - condition: state
    entity_id: binary_sensor.home_occupancy
    state: "on"
  ```

## 版本相容性

- Home Assistant 2024.1+（建議 2026.x）
- 使用新版語法：`triggers`, `conditions`, `actions`, `action`

## 作者

**WOOW TECH CO., LTD.**
- 作者：Matt
- GitHub：[woowtech/ha-blueprints](https://github.com/woowtech/ha-blueprints)

## 授權

MIT License
