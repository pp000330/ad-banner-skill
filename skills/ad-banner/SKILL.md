---
name: ad-banner
description: Generate a 1000x1000 HTML advertising banner from ad copy and an optional product image. Use when the user runs /ad-banner or asks to create a product/advertising banner image.
---

# ad-banner — 廣告圖製作技能

當使用者輸入 `/ad-banner` 時，執行以下完整流程：

---

## 觸發方式

使用者輸入：
```
/ad-banner
```
並附上文案（必填），以及可選的產品圖片路徑或 URL。

---

## 執行流程

### Step 1｜解讀文案與找尋參考
1. 閱讀使用者提供的文案，理解：
   - 產品類型與品類
   - 目標受眾與訴求
   - 關鍵賣點與風格調性
2. 使用 `WebSearch` 搜尋市面上同類型產品的廣告圖參考，了解：
   - 常見版面配置（構圖）
   - 主流視覺風格（配色、字型氛圍）
   - 圖片主體慣例（產品角度、背景處理）

### Step 2｜取得產品圖片
**情境 A：使用者有提供圖片**
- 接受本地路徑（如 `/Users/.../photo.jpg`）或網路 URL
- 直接使用該圖作為主視覺

**情境 B：使用者未提供圖片**
- 使用 `WebSearch` 搜尋「[產品名稱] product photo」或「[產品名稱] 產品圖」
- 從搜尋結果中找出合適、授權友善的圖片 URL
- 將 URL 直接嵌入 HTML 的 `<img src="">` 中

### Step 3｜生成 HTML 廣告圖
建立一個 HTML 檔案，規格如下：

**尺寸規格**
- 畫布：1000px × 1000px（固定不縮放）
- `<html>` 與 `<body>` 皆設定 `margin: 0; padding: 0; overflow: hidden`
- 使用 `position: absolute` 精準定位元素

**視覺設計原則**
- 配色與文案調性一致（科技感用深色/藍、天然感用米白/綠、醫美用白金）
- 字型優先使用 Google Fonts（Noto Sans TC 適合中文）
- 圖片使用 `object-fit: cover` 並置中裁切
- 留白充足，避免元素過於擁擠
- 加入漸層、陰影、圓角等細節提升質感

**必要版面元素**
- 產品主圖（佔畫面 40–60%）
- 主標題（文案的核心訴求，大字、醒目）
- 副標題或說明文字（1–2 行）
- 品牌名稱或 CTA（如：立即選購、了解更多）
- 可選：背景紋理、幾何裝飾、LOGO 佔位框

**HTML 檔案輸出格式**
```html
<!DOCTYPE html>
<html>
<head>
  <meta charset="UTF-8">
  <link href="https://fonts.googleapis.com/css2?family=Noto+Sans+TC:wght@400;700;900&display=swap" rel="stylesheet">
  <style>
    * { margin: 0; padding: 0; box-sizing: border-box; }
    body {
      width: 1000px;
      height: 1000px;
      overflow: hidden;
      font-family: 'Noto Sans TC', sans-serif;
      position: relative;
      background: /* 根據調性設計 */;
    }
    /* 其他樣式... */
  </style>
</head>
<body>
  <!-- 版面內容 -->
</body>
</html>
```

### Step 4｜儲存檔案與回報
- 將 HTML 存至使用者指定位置，預設存到目前工作目錄，命名為 `ad_banner_YYYYMMDD.html`
- 告知使用者：
  1. 檔案路徑
  2. 截圖建議（用瀏覽器開啟，設定縮放 100%，使用截圖工具或開發者工具截取 1000×1000 區域）
  3. 若需調整風格、文字或圖片，說明可以如何要求修改

---

## 注意事項
- 所有文字元素皆根據使用者文案內容填入，不使用預設範本文字（不寫 Lorem Ipsum）
- 圖片來源若為外部 URL，需確認可正常載入（非 base64 限制環境）
- 若文案為中文，優先使用繁體中文字型與排版習慣
- 從網路找來的圖片僅供提案預覽；正式投放或商用前，請確認圖片授權或改用自己的產品照
- 每次執行前確認使用者的文案已完整提供，若無則主動詢問
