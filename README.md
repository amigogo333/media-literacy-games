# 查證報攤

繁體中文的媒體識讀小遊戲網站，手機與電腦都能玩。

- 要不要轉？：看八則訊息，決定可以相信還是先查證
- 抓出疑點：點出貼文裡可疑的句子，題庫 12 則，每次隨機出 5 則
- 圖表魔術：拉動滑桿，看數據怎麼被誤導呈現
- 事實或觀點：60 秒內分類十句話

## 使用方式

網站只有一個 `index.html`，直接用瀏覽器開啟就能玩。
放上 GitHub Pages：Settings → Pages → Deploy from a branch → 選 `main` 與 `/ (root)`。

## 修改題目

題目都在 `index.html` 的 `SORT`、`SPOT`、`CH`、`FACT` 四個陣列。`SPOT` 可以直接增加貼文；其他三個增減題數時，`total()`、各關的題數與首頁文字也要一起改。

## 資料與隱私

訊息、店家、品牌與統計數據皆為虛構教材。成績存在玩家自己的瀏覽器。四關都拿到星星後可以自願留名，名字和分數會送到排行榜（設定見 [thinking-games/leaderboard](https://github.com/amigogo333/thinking-games/tree/main/leaderboard)）。字型由 Google Fonts 載入。
