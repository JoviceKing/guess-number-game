# 數字猜猜看 🎯

一個用純 HTML / CSS / JavaScript 製作的網頁小遊戲，不需要任何後端或安裝，開啟瀏覽器即可遊玩。

🔗 **線上遊玩：[joviceking.github.io/guess-number-game](https://joviceking.github.io/guess-number-game/)**

---

## 遊戲玩法

系統會在指定範圍內隨機產生一個整數，玩家在有限次數內猜出答案。

每次猜測後會得到以下提示：

| 提示 | 說明 |
|------|------|
| 🔥 超近了！ | 差距在 3 以內 |
| 🌡️ 很近！   | 差距在 10 以內 |
| 🌊 有點近   | 差距在 25 以內 |
| 🧊 差很遠   | 差距超過 25   |

---

## 難度

| 難度 | 範圍 | 次數上限 |
|------|------|----------|
| 簡單 | 1 ～ 50  | 15 次 |
| 普通 | 1 ～ 100 | 10 次 |
| 困難 | 1 ～ 200 |  8 次 |
| 地獄 | 1 ～ 500 |  6 次 |

---

## 功能特色

- 4 種難度，挑戰不同級距
- 距離提示，讓猜測更有策略
- 進度條顯示剩餘次數
- 猜測紀錄標籤（太小 / 太大）
- 猜對時煙火動畫
- 計分系統（剩餘次數越多、耗時越短分數越高）
- 多局連玩，累計總分與最終評語
- 支援 Enter 鍵送出

---

## 本地執行

不需要任何安裝，直接用瀏覽器開啟 `guess_number.html` 即可。

```bash
git clone https://github.com/JoviceKing/guess-number-game.git
cd guess-number-game
# 用任意瀏覽器開啟 guess_number.html
```

---

## 技術

- 純前端：HTML5 / CSS3 / Vanilla JavaScript
- 無任何外部套件或框架依賴
- 使用 GitHub Pages 部署
