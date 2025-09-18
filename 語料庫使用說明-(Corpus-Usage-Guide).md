# 語料庫使用說明

本頁介紹「台灣語言多樣性語料庫」的操作方式與功能。

---

## 🔎 詞目搜尋

- **詞目搜尋**：查詢辭典內相關詞目  
- **全文查詢**：搜尋所有含有關鍵字的語料  
- **搭配字查詢**：顯示包含該字的詞目（例：「花」→「花欉」）  
- **搭配詞查詢**：僅顯示與詞目完全相符的語料（例：「花」→「花」）  

<img src="https://github.com/user-attachments/assets/e6936832-e1bc-422b-aabc-5d47e9799b60" alt="範例：搭配字查詢" width="800">
搭配字查詢

<br><br>

<img src="https://github.com/user-attachments/assets/dd6e2da5-6a5a-4a95-9fab-ac58a37f85ee" alt="範例：範例：搭配詞查詢" width="800">
搭配詞查詢



---

## 🌐 單一語言搜尋

1. **選擇語言**：使用下拉選單勾選語言  
2. **選擇語料庫**：勾選與該語言相關的語料庫，或全選進行綜合搜尋  
3. **輸入關鍵字**：查詢後可下載結果（Excel）、播放多媒體檔案，並可勾選顯示特定欄位  


<img src="https://github.com/user-attachments/assets/c56244a5-ea37-4ace-9670-6a5e6d9e3404" alt="範例：選擇語言" width="800">
選擇語言
<br><br><br>

<img src="https://github.com/user-attachments/assets/83202dc5-c27a-443b-8299-a675b41fde02" alt="範例：選擇語料庫" width="800">
選擇語料庫

---

## 📑 關鍵字索引
- 點選關鍵字索引
- 顯示關鍵字的前後字串  
- 可下載依照字串分析的 Excel 檔案  


<img src="https://github.com/user-attachments/assets/dff6392e-6fe7-4160-ae20-38a5439f5726" alt="範例：範例：關鍵字索引" width="800">
關鍵字索引
<br><br><br>
<img src="https://github.com/user-attachments/assets/439d0cd6-fad6-41f1-b2c5-27068fe13880" alt="範例：範例：顯示關鍵字的前後字串" width="800">
顯示關鍵字的前後字串 
<br><br><br>
<img src="https://github.com/user-attachments/assets/69bcb0f0-a28f-4cec-9783-f749cf22348b" alt="範例：範例：顯示關鍵字的前後字串" height="500">
下載結果

---

## ⚙️ 進階搜索

- 可使用 **搭配字搜尋** 或 **搭配詞搜尋**  
  > 註：族語 e 樂園不支援此功能  
- 支援 **Regex 正則表示式** 搜尋，檢索關鍵字在句子中的分佈情形  

### 常用 Regex 語法

| 語法 | 功能說明 | 範例 |
|------|----------|------|
| .    | 匹配任意一個字元（不含換行） | `h.t` → hat, hit, hot |
| *    | 前字元 0 次以上 | `lo*l` → ll, lol, lool |
| +    | 前字元 1 次以上 | `lo+l` → lol, lool |
| ?    | 前字元 0–1 次 | `colou?r` → color, colour |
| [...]| 中括號內任一字元 | `[abc]` → a, b, c |
| [^...] | 非中括號內任一字元 | `[^abc]` → 不包含 a, b, c |
| (...) | 群組，用於擷取或搭配 `\|` | `(ab\|cd)` |
| \b   | 單字邊界 | `\bgo\b` → 只匹配 go |
| \d   | 數字 (0–9) | `\d+` → 123 |
| \w   | 字母或數字 | `\w+` → word, test1 |
| \s   | 空白字元 | `\s+` → 空格、tab |
| ^    | 句首 | `^我` → 以「我」開頭 |
| $    | 句尾 | `你$` → 以「你」結尾 |


<img src="https://github.com/user-attachments/assets/4d0018ca-43a9-4c1e-a7ee-224fbf15b9d0" alt="範例：範例：顯示關鍵字的前後字串" width="800">
進階搜索


---

## 📥 匯出功能
- 查詢結果可下載為 **Excel 檔案**，便於後續分析與整理。  