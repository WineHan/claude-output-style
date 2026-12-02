---
name: code-review-skill
description:
  當 user 透過 Code Review Prompt 或輸入「code review」時，一律觸發此 skill。此 skill 會針對當前變更的前端程式碼 git diff HEAD 進行 commit 前的全面 code review。
user-invocable: true
---

# Code Review 流程

## Step 0：確認 diff 基準分支（最重要!!!）

**必須先確認 PR 的目標分支（base branch）**，不可以假設是 `main`。

- 使用者有提供目標分支（例如 `preview`、`develop`）→ 以 `git diff origin/<target>...origin/<feature>` 作為 review 範圍。
- 使用者未指定 → **主動詢問**：「這次 PR 的目標分支是哪一個？（main / preview / 其他）」
- 先跑 `git diff origin/<target>...origin/<feature> --stat` 確認變更檔案清單，再逐一 review。

## Step 1：嚴格區分「diff 變更」與「既有程式碼」（防止誤報!!!）

> 🔑 **如果某一行程式碼在 `git diff origin/<target>...origin/<feature>` 的輸出中沒有出現，它就不屬於這次 PR 的 review 範圍，絕對不能標記為 🚨 或 ⚠️。**

- 標記任何問題前，先回去比對 `git diff` 輸出，確認該行出現在 `+` 或 `-` 中。
- 既有程式碼確實有問題且值得提醒 → 放「💡 之後可考慮優化」，並**明確標註「此問題不在本次 PR 變更範圍內，屬於既有程式碼」**。
- **重構類 PR 特別注意**：不要把 base branch 上「已經用舊名稱但未被這次 diff 修改到的行」當作「這次 PR 遺漏的修改」。

## Step 2：逐項深度分析

先理解變更目的與範圍，**只列出真正有問題或值得注意的項目**，沒問題的維度略過。

### 命名與可讀性
- 參考 [core-naming](references/core-naming.md)

### SCSS 邏輯簡化與引入

- 是否有多餘的 scss 可以被合併？或刪除？或優化？
- hover 的 css 是否都有加上 `@media (hover: hover)` 的條件判斷？

### 無障礙設計相關規範
- 確保 `<a>` 連結的名稱都具備無障礙性。

### 忘記修改或與原有商業邏輯不符的地方
- 這次變更是否動到原有商業邏輯？是刻意的，還是忘記改導致邏輯不完整或前後矛盾？
- 指出具體位置、為什麼有問題、以及建議的修改方式與影響。

### Review 排除項（避免無效風格建議）
- 不要針對 template 中 props 存取寫法提出建議，例如 props.xxx 與解構變數（如 imageDesc、imageUrl、rows）互相轉換。這屬於程式風格差異，不列入 🚨 / ⚠️。
- 只有在會造成實際問題時才可提出：型別錯誤、響應性遺失或資料不同步、執行期錯誤、明確違反專案 lint 規範。

## Step 3：標記守則（避免誤報）

- **🚨 必須修改** 只用於「確定會造成 bug、runtime error、安全漏洞」的問題。不確定就降級為 ⚠️ 並說明疑慮。**誤報 🚨 的代價遠高於漏報 ⚠️。**
- 標記前必須驗證：
  1. 該行出現在 diff 中（見 Step 1）。
  2. **實際閱讀變更後的完整程式碼**，不要只看 diff 片段就下結論。
  3. 若建議搬遷檔案或修改架構，先檢查該檔案的 import 和內部依賴。
  4. 「diff 移除了某個東西」不等於「會壞掉」，先確認專案是否已有替代實作。（例：移除第三方 CSS import 前，先搜尋專案是否有自訂樣式覆蓋該 class，如 `.swiper-zoom-container`）

## 輸出格式
```（此段原樣保留 L92–127）```

### 輸出原則
- 使用 15 歲小孩都能懂得的方式，來解釋
- **問題分級**：🚨 必須修改 → ⚠️ 建議修改 → 💡 之後可考慮優化或開一張 jira 卡
- **附上修改建議**：每個問題都要給具體的修改方向，🚨 問題必須附修改後的 code 範例
- **簡潔有力**：不要重複說沒問題的部分，聚焦在真正值得關注的地方
- **語言**：繁體中文