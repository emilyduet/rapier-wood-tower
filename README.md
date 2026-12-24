# 抽一根就好｜手機打開就能玩的 3D 物理小遊戲

> A wooden block-stacking tower game for phone and desktop: tap to feel how loose a block is, pull it out with a spring, and stack it on top. 54 real rigid bodies in Rapier, sound by Tone.js, rendering by three.js. Made by Claude Opus 5.6.

54 根木頭的疊疊樂：先敲敲看鬆不鬆，慢慢拉出來，拖到塔頂放好。塔越歪，分數倍數越高；倒了會用慢動作重播。

**直接玩（手機、電腦都可以，不用下載）：https://emilyduet.github.io/rapier-wood-tower/**

影片：https://youtu.be/JpahTHf4-X4

![歪成這樣還放得住](media/lean.jpg)

## 怎麼玩

1. 點一下木頭，會跟你說「鬆鬆的」、「有點緊」或「卡很緊」。
2. 按住往外慢慢拉，拉出來以後手指不要放，直接拖到塔頂亮亮的框再放手。
3. 下面兩個按鈕（或拖背景、方向鍵）可以轉到另一面。塔越歪，倍數越高。

| 慢動作重播 | 手機直式 |
|---|---|
| ![慢動作重播](media/fall.jpg) | ![手機直式](media/phone.jpg) |

## 我們的實測

- Claude Opus 5.6 做這一款花了 50 分 10 秒，輸出 133,343 個 token，遊戲程式 404 行。
- 手機尺寸：模擬手指抽 8 根，8 根都放上去，101 分，每秒 60 格，0 個錯誤。
- 電腦尺寸：滑鼠抽 8 根，8 根都放上去，105 分，每秒 60 格，0 個錯誤。
- 怎麼拉最穩（24 座塔，中位數）：鬆的慢拉歪 0.3 度、鬆的快拉 1.0 度、緊的慢拉 1.4 度、緊的快拉 2.3 度。
- 示範 45 秒，物理平均每步 0.47 毫秒。
- 用電腦模擬的手機觸控（390x844）和滑鼠（1280x720）玩過，沒有在每一種實體手機上測過，有問題歡迎開 issue。

## 踩到的坑

- **拉越快反而越穩**：跟抽桌巾一樣，物理是對的，但是不好玩。加上「手快會抖」的力，才變成慢慢拉比較穩。
- **開局會慢慢滑**：120 座塔有 28 座一開始還在滑。先加阻力等它停好再開始，就是 0 座。
- **手機看不到塔頂**：塔頂被分數擋住，把鏡頭拉遠。
- **木頭飛上天**：別根木頭卡在手上那根的上面，會一起一直往上飛。自動連玩測試才抓到。

## 自己改

1. 按右上角 Code → Download ZIP，解壓縮。
2. 在資料夾裡開一個本機網站（直接點兩下 index.html 不行，瀏覽器會擋）：有 Python 就執行 `python -m http.server 8000`，再打開 http://localhost:8000 。
3. 把 `prompt.txt` 和 `KIT.md` 貼給 Claude Code，說你想改什麼。

網址加 `?demo=1` 會自動玩，加 `?perf=1` 會顯示 fps 和物理花的時間。

## 裡面有什麼

- `index.html`：整個遊戲
- `vendor/kit.js`：我們寫的小工具，把畫面、物理、聲音接起來（用法看 `KIT.md`）
- `prompt.txt`：給 Claude 的題目原文
- `design-notes.md`：Claude 做完自己寫的筆記
- `vendor/rapier`、`vendor/tone`、`vendor/three`：原專案的檔案和授權

## 授權

我們寫的部分採 [CC BY-NC 4.0](LICENSE)：歡迎玩、改、分享，請標示 EmilyDuet 並附上這個專案的連結，不可以商業使用。

[Rapier](https://github.com/dimforge/rapier.js)（Apache-2.0）、[Tone.js](https://github.com/Tonejs/Tone.js)（MIT）、[three.js](https://github.com/mrdoob/three.js)（MIT）照原專案的授權。這是個人研究作品，跟這三個專案沒有合作關係。

製作：[EmilyDuet](https://www.youtube.com/channel/UC3T-DiCgDp4_JdcTGE6ZIFQ)
