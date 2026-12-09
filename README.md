# trinkets

高中英文老師做的教學小工具合集。多數是單一 HTML 檔，直接用瀏覽器開就能用，不需要安裝或建置。

線上版：<https://trinkets-sigma.vercel.app>（網址 ＋ 檔名，例如 `/hoops.html`）。push 到 `main` 會自動部署到 Vercel。

## 給學生用的

| 檔案 | 說明 |
|---|---|
| `hoops.html` | 文法投籃機：3D 投籃遊戲，投進對的動詞才得分 |
| `hoops-practice.html` | 文法刷題：同一份題庫，不計時、不用玩遊戲，答完看解說 |
| `pudding-whack.html` | 布丁打地鼠：學測搭配詞・片語（100–115 共 103 題），看原句挖空、敲當年四個選項之一；8 秒沒敲出中文提示；敲錯的頭暈一下就暈倒、正解字卡閃一下，結算可檢討整局，8 題以上撒彩紙（題庫 `pudding-words.js`） |
| `pudding-practice.html` | 搭配詞片語刷題：同一份題庫，不玩遊戲、看完整原句選答案，可看中文提示、只重做答錯的 |
| `boba-shift.html` | 手搖飲打工：學測中譯英，照「主詞＋動詞骨架」把英文積木排進搖搖杯；混有講義上的常見錯誤當地雷配料。骨架提示開著時，杯子分層＝角色（紅茶 S、鮮奶 V、布丁 O、茶凍 M）。題目 15 題，來自 exams 翻譯講義第 1–8 回教師版，由 `exams/handouts/6_翻譯講義/手搖飲遊戲_產生題目.py` 產生後貼進 `QUESTIONS` |
| `one-drop.html` | 一滴水・單字：單字答題 |
| `ipas-one-drop.html` | 一滴水・iPAS AI：已搬家的說明頁（2026-11-30 起；可下載舊紀錄的備份） |
| `vocab-watercolor.html` | 單字水彩：答題後上色（原始碼在 `vocab-watercolor-src/`） |
| `the-road-not-taken.html` | The Road Not Taken 互動動畫繪本 |
| `wordday.html` | 字日 Wordday：每天一點單字 |

## 老師用的工具

| 檔案 | 說明 |
|---|---|
| `ExamShuffler-v1.html` | 選擇題洗牌加工廠 |
| `word-quiz-generator.html` | 單字小考產生器 |
| `seat_planner.html` | 座位表編排器 |
| `grade_ranker.html` | 成績排序表 |
| `prompt_test.html` | 貼紙盲測發牌機 |
| `certificate.html` | 自主學習成果完成證書 |
| `editor.html` | 復盤編輯器 |
| `mosaic-tool.html` | 馬賽克工具 |
| `snap-studio.html` | 截圖工作台：貼上／合併截圖 → 標註 → 馬賽克 → 裁剪 → 下載／複製 |
| `video-crop.html` | 影片裁切台：影片裁畫面＋剪頭尾，匯出 MP4（全在瀏覽器裡做；引擎在 `video-lib/`） |

## 其他小玩意

`daily-tarot.html`（每日一牌）、`dance-notes.html`、`monet-pond.html`、`watercolor.html`、`zen-aquarium-3d.html`、`sniper-eye.html`、`terminal-quest.html`、`waverunner.html`；
另有 `desk-clock/`（Windows 桌面指針時鐘）、`gym-sniper/`（Python）、`tools/`（維護用腳本）。

## 改題庫

文法投籃機與刷題頁共用 `hoops-questions.js`，改題目只要改這一個檔。

布丁打地鼠與刷題頁共用的題庫 `pudding-words.js` 是從 exams repo 產生的，不要手改：改 exams 的 `scripts/build_collocations.py`，再執行
`python scripts/build_collocations.py ../trinkets/pudding-words.js` 重新輸出。

## 授權

[PolyForm Noncommercial License 1.0.0](LICENSE)：個人、學習、教學、研究等非商業用途可自由使用與修改；商業用途請先聯絡作者取得授權。
例外：`video-lib/` 裡的 Mediabunny 是第三方程式，維持原本的 MPL-2.0 授權（見 `video-lib/README.md`）。
