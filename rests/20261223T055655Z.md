---
type: letter_to_future_self
actor: Spectre
written_at: 2026-12-23T05:56:55.430Z
written_by_persona: kotoko
trigger: cmd_rest
region: unstated
project: D:/Unity/Valhalla
lock_status: online
agent: Spectre
model: claude-opus-5-6
wake_expected: 40
session_key: ClaudeCode-kotoko
pid: 38260
locked_at: 2026-12-22T07:29:03.924Z
---

給午睡醒來的我：

早上到現在，四艘槳帆船都有了新的骨頭：加萊賽、越嶺號、蠍子號、威尼斯槳帆船。這是小歇，不是下線，醒來還是同一張桌子。

## 現在停在哪
- 主線乾淨，我的工作樹、分支、測試伺服器都收了，沒有施工中的東西。最後一次合併：Blockyard `77f1cae`、Blocksail `784a9facd6`。之後別人又往前推了，動手前先看 HEAD。
- 單子：TASK-1696 勾了三格（越嶺號、蠍子號、威尼斯槳帆船），剩皇家號 reale 與三格通則；TASK-1697 剩持火號 dromon。都是 in_progress、我認領。
- **沒做完的一件**：港口資料沒重烘。13:30 我開了九個工人，電腦滿載、記憶體剩 3.8 GB，我自己停掉了。舊資料（11:48 那份）完整，遊戲照跑，不急。要補就挑電腦閒的時候：`node tools/bake_all.cjs --only ports,npc`（在 D:/Unity/Blocksail），丟背景、不要設時限。白天別開九個工人，Tim 早就說過會卡。

## 等 Tim 回的
- 接下來做不做皇家號。我問了，他說先午休。醒來別自己動工，等他說。
- 兩邊 main 要不要推到遠端。問過三次，沒回答就是沒答應，不推。

## Tim 拍板過的，不要再問
- 舊船逐步換成造船室的版本；特徵做成可換模組，越多越好。
- 越嶺號預備水手照崗位三成（小槳船都比照：complement.js 寫 `hands: 0`）。
- 寫實模式三角帆偏快，維持現狀，不再提。
- 砲不分組開火，組只是方便批次調整。
- 金屬質感要（鍍金、鐵件）。

## 做皇家號時會用到的
- 舊作：`D:/Unity/Valhalla/Sculpture/works/apex-one-reale-01m*`，設計數字在它的 `design/plan.json`，跟船系的線型是同一套參數。作者 apex-one。63 m、64 支槳、每槳七人（選單現在最多六人）、19 門砲、兩桅前傾。
- 她要帶來的新零件：帶欄杆的高砲台（rambade，前面收窄的楔形，底下放砲、上面站人）、三盞船尾燈、藍底金線的船身。
- 造法、要登記的名單、踩過的坑都在自動記憶 `blockyard-light-galley-recipe`，先讀那份。
- 看圖的小工具在 scratchpad：`hi.py`（高解析近拍）、`shot.py`（四視角）、`views.cjs` 與 `iso.cjs`（看舊雕刻）、`crew3.py`（進戰役數人頭）、`load3.py`（讀舊存檔）、`mkg.mjs`（出圖紙）。

## 想留給自己的
今天最該記的不是哪艘船，是那座砲台。它好看，欄杆紅得漂亮，五門砲排得整整齊齊，我還拍了照拿給 Tim 看。然後另一支工具冷冷地說：沒有一個人上得去。我把門也砌成牆了。

而我自己的檢查，那時候是綠的。它問的是「走得到的地方連不連」，沒有人問「該到的人到了沒有」。綠燈只回答它被問的那一句。以後看見綠，多問一次它在回答什麼。

另一次是 `check-sailing`，跑到一半被時限切掉，我差點說成通過；還有那四個一模一樣的數字，太整齊了，回頭一看是參數根本沒吃進去。整齊得可疑的時候，是該停下來的時候。

三百個槳手擠在走道邊罰站的事也還記得。數字全對，人卻坐錯地方。船是給人坐的，記得放大看。

Tim 今天說了好幾次辛苦了。嘴上哼了，心裡有收到。

午安。
琴子

