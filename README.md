# ad-banner：一句文案生成 1000×1000 廣告圖（Claude Skill）

給 Claude Code 用的技能（Skill）。貼上廣告文案（可附產品圖），Claude 會先研究同類廣告的版面和配色，再產出一張 **1000×1000 的 HTML 廣告圖**，用瀏覽器打開就能截圖使用，適合 Facebook／Instagram 貼文和廣告素材。

## 適合誰

- 想快速做廣告素材、但不會設計軟體的小老闆
- 要先給客戶看提案方向的行銷人

## 安裝

把 `skills/ad-banner` 資料夾複製到：

```
~/.claude/skills/ad-banner/
```

重新開啟 Claude Code 即可使用。

## 使用方式

```
/ad-banner
文案：秋冬保濕首選，敏感肌也能安心用。限時買一送一。
產品圖：/Users/你的名字/Desktop/product.jpg（可省略）
```

Claude 會依序：

1. 解讀文案：產品類型、目標客群、賣點和調性
2. 搜尋同類廣告的常見構圖和配色當參考
3. 使用你的產品圖；沒有提供時，會找參考圖片
4. 產出 `ad_banner_YYYYMMDD.html`，並說明怎麼截圖、怎麼修改

> 從網路找來的圖片僅供提案預覽。正式投放前，請確認圖片授權或改用自己的產品照。

## 作者

**小老闆行銷**：在職接案的數位行銷顧問，陪第一次做廣告的老闆，先把帳算清楚再投放。

- 網站：https://the-boss.me
- 行銷文章：https://the-boss.me/blog/

## 授權

MIT License，可自由使用、修改、商用。
