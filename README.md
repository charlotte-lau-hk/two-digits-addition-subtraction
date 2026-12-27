# 兩位數加減遊戲 · Two-Digit Add & Subtract

一個給香港小學生的兩位數加減法練習遊戲。單一 HTML 檔案，純前端（HTML + CSS + JavaScript），無需自己的伺服器，可直接放上 GitHub Pages。只有「線上對戰」會連接外部服務（Supabase Realtime）。

A two-digit addition & subtraction practice game for Hong Kong primary school students. A single, client-only HTML file (HTML + CSS + JavaScript) — no server of its own, no build step. Ready to host on GitHub Pages. Only Online versus connects to an outside service (Supabase Realtime); Solo and Same-screen versus never load it.

**遊玩網址 · Play here:** [`https://charlotte-lau-hk.github.io/two-digits-addition-subtraction/`](https://charlotte-lau-hk.github.io/two-digits-addition-subtraction/)

有三個模式：**單人**（原本的玩法，完成後有證書）、**同屏對戰**（2–3 隊在同一部觸控大屏幕上比賽）及**線上對戰**（2–3 人各用自己的裝置比賽）。 · Three modes: **Solo** (the original game, with a certificate at the end), **Same-screen versus** (2–3 teams side by side on one big touch screen) and **Online versus** (2–3 players, each on their own device).

**第一版（只有單人模式）· Version 1 (solo only):** [v1.html](https://charlotte-lau-hk.github.io/two-digits-addition-subtraction/v1.html) — 加入對戰模式前的版本，保留作對照。 · The game as it was before Versus mode was added, kept for reference.

重製測試 Gemini Rebuild：以本遊戲的規格交給 Gemini 重新生成，用來對照「說明寫得再清楚，生成出來的程式是否真的符合」。 · Rebuild experiment: the same specification handed to Gemini, used to check whether a clearly-specified rule actually survives into generated code.

- **第一版（不完整）Version 1 (incomplete)**：[gemini-rebuild-v1-has_bugs.html](https://charlotte-lau-hk.github.io/two-digits-addition-subtraction/gemini-rebuild-v1-has_bugs.html) — 玩法與介面大致重現，但**遺漏了「等級 1 至 3 結果必須小於 100」這條規則**。 · Playable and visually complete, but it **dropped the "results must stay under 100 at Levels 1–3" rule**.
- **第二版（附測試按鈕）Version 2 (with test button)**：[gemini-rebuild-v2-with_test_button.html](https://charlotte-lau-hk.github.io/two-digits-addition-subtraction/gemini-rebuild-v2-with_test_button.html) — 在第一版之上加了一個 🧪 測試按鈕，每一級即時生成 2,000 題，逐條對照規則並報回違規率。按下去會顯示：**等級 1 約 53%、等級 2 約 33%、等級 3 約 24% 的題目結果大於或等於 100**（等級 4 容許破百，違規率 0%）。 · Adds a 🧪 test button that generates 2,000 questions per level in real time and reports the violation rate against each rule. It shows **~53% / ~33% / ~24% of Level 1–3 questions produce results ≥ 100** (Level 4 allows it, 0%).
> 本目錄的 `index.html`（原始版本）**沒有**這個問題：它的 `makeAddition(carry, allowOver100)` 明確限制總和，破百只在等級 4 按設計出現。 · The original `index.html` in this repository does **not** have this problem — its `makeAddition(carry, allowOver100)` caps the sum, and over-100 appears only at Level 4 by design.


---

## 玩法 · How to play

開始畫面先選模式：**🧑 單人 Solo**、**⚔️ 同屏對戰 Same-screen versus** 或 **🌐 線上對戰 Online versus**。 · The first screen asks for a mode: **🧑 Solo**, **⚔️ Same-screen versus** or **🌐 Online versus**.

### 單人模式 · Solo mode

- 先輸入名字，然後開始遊戲。 · Enter a name, then start.
- 每題四個選項，選出正確答案。 · Each question has four choices; pick the right answer.
- 每題有 **8 秒**限時（頂部的進度條會倒數）；時間到會當作答錯。分數超過 **500** 後，限時會逐漸縮短——每多 50 分減 0.5 秒，最快到 **3 秒**（約 1000 分時）。 · Each question has an **8-second** limit (the top bar counts down); running out of time counts as a wrong answer. Once your score passes **500**, the limit gradually shortens — by 0.5s for every 50 points — down to a floor of **3 seconds** (around 1000 points).
- 答對得 **10 分**，連續答對有額外獎分，答得快亦有 **⚡ 快手獎分**（越快分數越高）。 · **10 points** per correct answer, plus a streak bonus and a **⚡ fast bonus** for answering quickly (faster = more points).
- 你有 **3 條命**（❤️），答錯 3 次遊戲結束。 · You have **3 lives** (❤️); the game ends after 3 wrong answers.
- 每題作答後會顯示對／錯 2 秒（有倒數動畫），然後自動下一題。 · Correct/wrong is shown for 2 seconds (with a countdown animation), then the next question loads.
- 也可以用鍵盤 **1–4** 作答。 · You can also answer with keys **1–4**.

### 對戰模式 · Versus mode

為課室的觸控大屏幕（例如 75" / 86" 4K 智能白板）而設，2 或 3 位學生同時站在屏幕前比賽。 · Built for a classroom touch screen (e.g. a 75" / 86" 4K interactive panel): 2 or 3 students stand at the board and play at the same time.

- **老師設定**：選擇人數（2 或 3）及時間（30s / 60s / 90s / 120s，預設 60s），按「開始對戰」。設定會記住在該裝置。亦可按「⛶ 全螢幕」隱藏瀏覽器工具列。 · **Teacher setup**: pick the number of players (2 or 3) and the time limit (30s / 60s / 90s / 120s, default 60s), then press Start. The settings are remembered on that device. "⛶ Full screen" hides the browser toolbars.
- **隊伍**：2 人為 🔴 紅隊 對 🔵 藍隊；3 人為 🔴 紅隊、🔵 藍隊、🟡 黃隊（避免紅綠並列，照顧色弱的學生）。不用輸入名字。 · **Teams**: 2 players are 🔴 Red vs 🔵 Blue; 3 players are 🔴 Red, 🔵 Blue, 🟡 Yellow (red and green are avoided side by side for colour-blind students). No names needed.
- 屏幕平均分成 2 或 3 欄，每欄有該隊顏色的粗邊框和很淡的底色。上半部顯示隊名、分數和題目；**下半部是四個答案按鈕，只有這裏需要觸碰**。 · The screen splits into 2 or 3 columns, each with a thick team-colour border and a very pale background. The top half shows the team, score and question; **the bottom half holds the four answer buttons — the only place to touch**.
- 3‑2‑1 倒數後同時開始，頂部有全場共用的時鐘。 · A 3‑2‑1 countdown starts everyone together; one shared clock runs along the top.
- 每隊按自己的速度作答，等級按自己的分數升級（與單人模式相同）。 · Each team plays at its own pace, and levels up by its own score (same rules as solo).
- 答對：+10 分，另有 🔥 連續及 ⚡ 快手獎分；答錯：0 分、連續答對歸零。結果只在該隊的範圍內以圖示顯示約 1 秒（例如 `✓ +10` `🔥 +5` `⚡ +2`，答錯為 `✗` 並以綠色標示正確答案），然後出下一題。 · Right: +10, plus 🔥 streak and ⚡ fast bonuses. Wrong: 0 points and the streak resets. The result shows for about 1 second inside that team's column only, as icons (e.g. `✓ +10` `🔥 +5` `⚡ +2`; a wrong answer shows `✗` with the correct answer in green), then the next question appears.
- 沒有生命、沒有每題限時、沒有全屏彈出視窗、沒有證書。 · No lives, no per-question timer, no full-screen pop-up, no certificate.
- **時間到**：顯示勝出隊伍（同分則為「平手」）及每隊的分數、答對題數和最長連續答對。 · **Time's up**: the winner is shown (or a tie), with each team's score, correct answers and best streak.
- **多點觸控**：答案在手指按下的一刻即計算，每隻手指各自獨立；遊戲畫面亦關閉了縮放、捲動和長按選單，所以幾位學生同時按也不會互相抵消。需要支援多點觸控的屏幕（一般新款智能白板支援 10 點或以上）。 · **Multi-touch**: an answer counts the instant a finger touches the button, each finger on its own, and pinch-zoom, scrolling and the long-press menu are switched off on the game screen, so simultaneous taps don't cancel each other. Needs a multi-touch screen (most current interactive panels support 10+ points).

### 線上對戰 · Online versus

每位學生用自己的手機、平板或電腦，與其他裝置上的同學比賽。計分、升級及作答方式與同屏對戰相同；每部裝置只顯示自己的答題區，頂部則列出所有人的分數。 · Each student plays on their own phone, tablet or computer against players on other devices. Scoring, levels and answering work as in Same-screen versus; each device shows only its own answer area, with everyone's scores along the top.

- **🎲 隨機配對**：2 人、60 秒。有另一位玩家同時在等，便自動配對並開始。等了 30 秒仍未有對手，會建議先玩單人模式（亦可繼續等）。 · **🎲 Random opponent**: 2 players, 60 seconds. As soon as someone else is waiting, the two are paired and the game starts. After 30 seconds with nobody else, the game suggests Solo (or keep waiting).
- **🔑 用代碼和朋友玩**：一人按「建立房間」，選 2 或 3 人及時間，得到一個 4 位數代碼；其他人在「加入房間」輸入代碼。人齊便自動開始；3 人房間在 2 人到齊後，房主亦可按「現在開始」。 · **🔑 Play friends with a code**: one player creates a room (2 or 3 players, and a time limit) and gets a 4-digit code; the others enter it under "Join a room". The game starts when the room is full; in a 3-player room the host can also press "Start now" once 2 are in.
- 顏色按進入次序：房主／先到者為 🔴 紅色，其後為 🔵 藍色、🟡 黃色。 · Colours go by arrival: the host (or whoever was waiting first) is 🔴 red, then 🔵 blue and 🟡 yellow.
- **隨機名稱**：每位玩家獲派一個「形容詞＋動物」的名稱，例如 🐼 開心熊貓 Happy Panda，只用於該局，不能更換，亦不會儲存。名稱來自程式內兩個固定清單（各 12 個），裝置之間只傳送清單位置，不傳送文字，所以畫面上只會出現清單內的字詞。清單刻意不收錄在廣東話中常用作罵人的動物（豬、狗、雞、龜、牛等）。同一房間若抽到相同動物，由開局的裝置為較後加入者重抽，並把各人的名稱隨「開始」訊號一併發出，確保每部裝置顯示一致。 · **Random names**: each player gets an adjective + animal name such as 🐼 開心熊貓 Happy Panda, for that game only — it can't be changed and is never stored. Names come from two fixed lists of 12 in the code; devices exchange only list positions, never text, so only words from the lists can ever appear. Animals commonly used as insults in Cantonese (pig, dog, chicken, turtle, ox…) are left out on purpose. If two players in a room draw the same animal, the starting device redraws it for the later arrival and sends everyone's final name with the start signal, so every device shows the same names.
- 有人中途離開（關閉頁面、按 ✕ 或斷線），其他人繼續；只剩自己一人時立即結束。離開者的分數仍會顯示，但不能勝出。 · If someone leaves mid-game (closes the page, presses ✕ or loses connection) the others carry on; when only one player is left the round ends at once. A player who left still shows their score but cannot win.
- **沒有名字、沒有紀錄**：不用輸入名字；裝置之間只傳送「誰在房間」及分數，不會寫入任何資料庫，遊戲結束即離開房間。 · **No names, no records**: no name is asked for; the devices only exchange who is in the room and the scores, nothing is written to any database, and each device leaves the room when the game ends.

### 分級 · Levels
難度會隨分數升級，共 4 級。升級時會有提示，HUD 也會顯示目前等級與距離下一級的進度條。

Difficulty levels up with your score — 4 levels in all. A banner celebrates each level-up, and the HUD shows the current level with a progress bar toward the next one.

| 等級 Level | 內容 Focus | 加減 Operations | 結果 Sums |
|---|---|---|---|
| **1** 加法 Addition | 只有加法 · addition only | 只有加法 · addition | < 100 |
| **2** 加減混合 Add & Subtract | 加減混合 · mixed | 約 55% 加 / 45% 減 | < 100 |
| **3** 減法挑戰 Subtraction | 減法為主 · more subtraction | 約 40% 加 / 60% 減 | < 100 |
| **4** 破百挑戰 Over 100 | 加入大於 100 的加法 · adds over-100 sums | 混合 · mixed | 可 ≥ 100，比例隨分數增加 · ≥ 100 allowed, more with score |

升級的分數門檻預設為 **0 / 80 / 200 / 360**（可在設定中調整）。 · The level-up score thresholds default to **0 / 80 / 200 / 360** (adjustable in settings).

### 題目 · Questions
- 只有兩位數（10–99）的加法與減法，兩個數字。 · Two-digit (10–99) addition and subtraction, two numbers only.
- 減法不會出現負數。 · Subtraction never goes negative.
- 題目由程式即時隨機產生，每次遊戲都不同。 · Questions are generated randomly in real time, so every game is different.

### 遊戲結束 · Finishing
- 顯示一張證書：學生名字、完成時間（香港時間）、用時、分數、最長連續答對。 · A certificate shows the name, timestamp (Hong Kong time), time used, score, and best streak.
- **分享到 Google Classroom** — 手機／平板會直接開啟系統分享，選 Google Classroom 即可提交圖片作功課。桌面電腦會先下載證書圖片並開啟 Classroom 視窗，請自行附上剛下載的圖片。 · **Share to Google Classroom** — on phones/tablets the native share sheet opens (pick Classroom to submit the image as homework); on desktop the image downloads first and a Classroom window opens for you to attach it.
- **下載證書圖片**（檔名與證書上的編號一致）· **Download Certificate Image** (the filename matches the certificate number printed on it)
- **我想再玩一次**（不需重新輸入名字）· **I want to try again** (no need to re-enter the name)

### 最高分 · Personal best
- 每個名字的最高分記在**該裝置的瀏覽器**（localStorage），不會傳送到任何地方。輸入名字後會顯示「你的最高分」，遊戲時分數下方顯示「最高 BEST」。 · Each name's best score is kept **in that device's browser** (localStorage) and is never sent anywhere. The welcome screen shows "Your best" for the typed name, and the HUD shows "BEST" under the score.
- 分數一超越之前的最高分，便會有彩紙效果及「🏆 打破紀錄！」提示；證書頁頂亦會顯示新紀錄（證書圖片本身不變）。同一名字第一次玩不算打破紀錄。 · The moment the score passes the earlier best, confetti and a "🏆 NEW RECORD!" banner appear; the certificate screen also shows the new record above the certificate (the certificate image itself is unchanged). A name's first game does not count as a record.
- **本機最高分 Top 5**：同一部裝置有兩個或以上的名字玩過，選擇單人模式後的開始畫面及證書頁會列出最高分的 5 個名字（每個名字只列其最高分，目前玩家以顏色標示）。只在該裝置顯示，不同裝置之間沒有排行榜。 · **Top 5 on this device**: once two or more names have played on a device, the Solo start screen and the certificate screen list the 5 names with the highest best scores (one row per name, the current player highlighted). It is per device only — there is no ranking across devices.
- 只限單人模式；同屏及線上對戰不記錄分數。名字不同（例如換了寫法）會當作另一個人；清除瀏覽器資料便會清除紀錄。設定了「減少動態效果」的裝置不會顯示彩紙。 · Solo mode only — versus modes keep no scores. A differently-spelt name counts as another player, and clearing browser data clears the records. Devices set to reduce motion show the banner without confetti.

---

## 證書編號 · Certificate number

每張證書右上角都有一個編號（例如 `編號 No. 3F9A-2C71-8B04`），下載的圖片檔名亦與此編號一致。

Each certificate carries a number in the top-right corner (e.g. `No. 3F9A-2C71-8B04`), and the downloaded image's filename matches it.

編號的計算方法（完全在瀏覽器內）：對字串 **`yyyyMMddHHmmss,名字,分數`**（完成時的香港時間、學生名字、分數）做 **SHA-256** 雜湊，取前 12 個十六進位字元。

How it is computed (entirely in the browser): a **SHA-256** hash of the string **`yyyyMMddHHmmss,name,score`** (the Hong Kong completion time, the student's name, and the score), taking the first 12 hexadecimal characters.

### 好處 · Pros
- **同一張證書、同一個編號**：印在圖上的編號與檔名一致，老師可一眼核對兩者是否相符（不符即代表圖片被改過）。 · **One certificate, one number**: the printed number and the filename match, so a teacher can spot at a glance if they disagree (a mismatch means the image was edited).
- **提高作弊成本**：學生不能只把隨便一張圖改名交功課，也難以憑空亂作一個看似合理的編號。 · **Raises the cost of cheating**: a student can't just rename any image, nor easily invent a plausible-looking number by hand.
- **保留少量可追溯性**：編號綁定了完成時間、名字與分數。 · **Some traceability**: the number is bound to the completion time, name, and score.

### 限制 · Cons / limits
- **並非防偽**：本遊戲純前端，計算方法與程式碼都會傳送到瀏覽器。懂技術的人可用開發者工具改分數、重新計算編號，或直接用繪圖軟件偽造整張證書。 · **Not tamper-proof**: the game is client-only; the algorithm and code are all shipped to the browser. A technical user can change the score in DevTools and recompute the number, or forge the whole certificate in an image editor.
- **可重現、非隨機**：相同的秒數＋名字＋分數會得出相同編號，因此編號只證明「有人用這條公式算出這些數值」，而**不能**證明「學生真的取得該分數」。 · **Reproducible, not random**: the same second + name + score yields the same number, so it only proves "someone ran this formula on these values" — it does **not** prove "the student really earned that score".
- **沒有集中記錄／統計**：不會保存成績，也無法做班級的聚合統計。 · **No central records / statistics**: scores are not stored, and class-wide aggregate statistics are not possible.

> 想要真正可核實的成績與聚合統計，必須有伺服器端（例如以伺服器保管的密鑰做 HMAC 簽章，或由伺服器記錄成績）。本版本刻意維持純前端、零部署成本、零技術負擔，把證書編號定位為**提高作弊成本的阻嚇措施**，而非防偽保證。 · For genuinely verifiable scores and aggregate statistics you need a server side (e.g. HMAC-signing with a server-held secret, or recording results on a server). This version deliberately stays client-only — zero deployment cost, zero technical overhead — treating the certificate number as a **deterrent that raises the cost of cheating**, not a guarantee against forgery.

---

## 發佈到 GitHub Pages · Publish to GitHub Pages

1. 建立一個新的 GitHub repository（例如 `two-digits-addition-subtraction`）。 · Create a new GitHub repository (e.g. `two-digits-addition-subtraction`).
2. 上傳 `index.html` 和 `README.md`。 · Upload `index.html` and `README.md`.
3. 在 repo 的 **Settings → Pages**，把 **Source** 設為 `Deploy from a branch`，Branch 選 `main` / `(root)`，儲存。 · In **Settings → Pages**, set **Source** to `Deploy from a branch`, choose branch `main` / `(root)`, and save.
4. 等一兩分鐘，網址會是 `https://<你的用戶名>.github.io/<repo 名稱>/`。 · Wait a minute or two; the URL will be `https://<username>.github.io/<repo-name>/`.

---

## 發佈後必做一步 · One step to do after publishing

打開 `index.html`，把最上方的這一行改成你的實際網址（用於 Google Classroom 分享連結）：

Open `index.html` and change this line near the top of the `<script>` to your real URL (used for the Google Classroom share link):

```js
const GAME_URL = "https://charlotte-lau-hk.github.io/two-digits-addition-subtraction/";
```
（此連結已預先填好，如 repo 名稱不同才需修改。 · Already filled in; only change it if your repo name differs.）

### 可調校的設定 · Adjustable settings

同一段 `<script>` 頂部有幾個常數，老師可按需要修改（例如覺得限時太快或太慢）：

A few constants at the top of the same `<script>` can be changed to suit your class (e.g. if the time limit feels too fast or too slow):

```js
const QUESTION_MS   = 8000;  // 每題起始限時（毫秒）· starting time allowed per question (ms)
const FEEDBACK_MS   = 2000;  // 顯示對／錯的時間（毫秒）· how long the result is shown (ms)
const POINTS        = 10;    // 每答對一題的分數 · points per correct answer
const LEVEL_MIN_SCORE = [0, 80, 200, 360]; // 升到第 1/2/3/4 級所需的分數 · score needed to reach level 1/2/3/4
const FAST_BONUS_MAX = 5;    // 很快作答的獎分 · bonus for a very fast answer
const FAST_BONUS_MID = 2;    // 較快作答的獎分 · bonus for a fairly fast answer
const FAST_FULL_FRAC = 0.30; // 在此時間比例內答對得滿額快手獎分 · full fast bonus if answered within this fraction of the time
const FAST_MID_FRAC  = 0.60; // 在此時間比例內答對得部分快手獎分 · partial fast bonus within this fraction

// 分數愈高、限時愈短（可整組調校或直接停用）· timer shrinks as the score climbs (tune the group, or disable it)
const SPEEDUP_MIN_SCORE  = 500;  // 由此分數開始縮短限時 · score at which the timer starts shrinking
const SPEEDUP_STEP_SCORE = 50;   // 每多這麼多分縮短一次 · shorten once per this many points
const SPEEDUP_STEP_MS    = 500;  // 每次縮短的毫秒數 · milliseconds removed per step
const SPEEDUP_FLOOR_MS   = 3000; // 限時的下限（最快）· the fastest the timer can get (floor)
```
> 想關閉這個加速效果，把 `SPEEDUP_MIN_SCORE` 設成一個很大的數（例如 `999999`）即可。 · To turn the speed-up off, set `SPEEDUP_MIN_SCORE` to a very large number (e.g. `999999`).

對戰模式另有幾個常數 · Versus mode has a few of its own:

```js
const VS_DURATIONS   = [30, 60, 90, 120];  // 老師可選的時間（秒）· time limits the teacher can choose (s)
const VS_DEFAULT_SEC = 60;    // 預設時間 · default time limit
const VS_FEEDBACK_MS = 1000;  // 每隊顯示對／錯的時間（毫秒）· how long each team's result shows (ms)
const VS_COUNTDOWN   = 3;     // 開始前的倒數 · countdown before the round
```

---

## 備註 · Notes

- 單人及同屏對戰完全在瀏覽器內執行，沒有收集或上傳任何資料。名字只會暫存在該裝置的瀏覽器（`localStorage`），方便下次自動填入。 · Solo and Same-screen versus run entirely in the browser; nothing is collected or uploaded. The name is only kept in the device's browser (`localStorage`) to pre-fill it next time.
- **線上對戰使用 [Supabase](https://supabase.com) Realtime**（免費計劃，新加坡伺服器）。只用其 Broadcast 及 Presence 功能在裝置之間傳送訊息，不建立任何資料表。程式庫 `@supabase/supabase-js` 只在按下「線上對戰」時才從 jsDelivr 載入，並以版本號及 SRI 雜湊鎖定。設定在 `index.html` 的 `SB_URL` / `SB_KEY`；publishable key 本身是公開的。 · **Online versus uses [Supabase](https://supabase.com) Realtime** (free plan, Singapore region), only its Broadcast and Presence features — no tables are created. The `@supabase/supabase-js` library is loaded from jsDelivr only when Online versus is chosen, pinned by version and SRI hash. Settings are `SB_URL` / `SB_KEY` in `index.html`; the publishable key is public by design.
- **Supabase 免費項目閒置約一星期會暫停**。暫停後線上對戰會顯示「暫時未能連線」，其餘兩個模式不受影響；到 Supabase 控制台按 Restore 即可恢復。 · **Free Supabase projects pause after about a week without use.** While paused, Online versus shows "Can't connect right now" and the other two modes are unaffected; press Restore in the Supabase dashboard to bring it back.
- **防止暫停**：Supabase 以「資料庫有沒有被使用」判斷是否閒置，單純的 API 請求不算。因此資料庫內有一個只回答 1 的函數 `public.keepalive()`（不建立資料表，不儲存任何資料），`.github/workflows/keep-supabase-awake.yml` 每星期一、四香港時間 10:17 呼叫它一次，並重新啟用自己，以免 GitHub 在儲存庫 60 天沒有提交後停用排程。可在 Actions 頁手動執行。函數若被刪除，執行會失敗並發電郵通知；在 SQL Editor 執行以下兩句即可重建。（2026-12-05 起只檢查 auth 狀態，每次都「成功」，但 2026-12-27 仍收到暫停通知，所以改為真正查詢資料庫。） · **Keeping it awake**: Supabase judges idleness by database use; plain API requests don't count. So the database holds one function, `public.keepalive()`, that only returns 1 (no table, nothing stored), and `.github/workflows/keep-supabase-awake.yml` calls it every Monday and Thursday at 10:17 HKT, re-enabling itself so GitHub doesn't switch the schedule off after 60 days without a commit. It can also be run by hand from the Actions tab. If the function is ever deleted, the run fails and emails the owner; re-create it in the SQL Editor with the two statements below. (From 2026-12-05 the job only checked auth health and always "passed", yet a pause warning still arrived on 2026-12-27 — hence the real database query.)

  ```sql
  create or replace function public.keepalive() returns int
  language sql stable as $$ select 1 $$;
  grant execute on function public.keepalive() to anon;
  ```

### 線上對戰的設計要點 · Online versus: design notes

這幾點都是測試時實際遇到的問題，修改程式前請先讀。 · Each of these came from a real failure in testing — read before changing the code.

- **隨機配對由先到者邀請**：大廳內每部裝置以相同次序排列（先到在前），第 1 與第 2、第 3 與第 4 配對；只有較早的一方發出 `match` 訊息，另一方收到才進入房間。若讓後到者自行離開大廳，它可能在先到者「看見」它之前已經離開，配對便永遠不成功。 · **Random pairing is by invitation from the earlier player.** Every device sorts the lobby the same way (earliest first) and pairs 1st–2nd, 3rd–4th; only the earlier player sends a `match` message and the other moves on receiving it. If the newcomer left the lobby on its own, it could be gone before the waiting player ever saw it arrive, and the pair would never meet.
- **等到看見自己才判斷「房間已滿」**：加入房間後的第一次 presence 更新，可能未包括自己。 · **Check "room full" only once you can see yourself**: the first presence update after joining may not list your own device yet.
- **所有人以伺服器回傳的「開始」訊號同時開始**（`broadcast: { self: true }`）：開局者不是在發出訊號時開始，否則會領先其他人約 0.1–0.3 秒。實測各裝置開始時間相差 0–4 毫秒；分數更新一般少於 0.1 秒到達。 · **Everyone starts on the server's echo of the start message** (`broadcast: { self: true }`), not when the starter sends it — otherwise the starter is ~0.1–0.3 s ahead. Measured: devices start within 0–4 ms of each other; score updates usually arrive in under 0.1 s.
- **只有按「返回／再玩一次／✕」或關閉頁面才離開房間**；結果頁仍留在房間。時間到之後，或已送出 `done` 最後分數的玩家離開，都不算「已離開」。（曾經出現：開局者較早完成並自動離開，另一方便把分數較高的開局者標為「已離開」而判自己勝出。） · **A player leaves the room only by pressing Back / Play again / ✕ or closing the page**; the result screen stays in the room. Leaving after your own time is up, or after sending a final `done` score, never counts as quitting. (Bug found on a real phone: the starter finished first and left automatically, and the other device marked the higher-scoring starter "Left" and declared itself the winner.)
- 每部裝置以自己的時鐘計時及計分，網絡延遲只影響對手分數顯示得慢一點，不影響公平。 · Each device times and scores its own answers, so network delay only makes an opponent's score show up a little later; it never affects fairness.
- 學校網絡若封鎖 WebSocket（`wss://*.supabase.co`），線上對戰會無法連線；首次在學校使用前請先測試。 · A school network that blocks WebSockets to `wss://*.supabase.co` will stop Online versus from connecting; test it on the school network before first use.
- 建議使用較新的 Chrome、Safari 或 Edge。手機分享圖片功能需要支援 Web Share 的瀏覽器。 · Best on a recent Chrome, Safari, or Edge. Sharing the image directly on mobile needs a browser that supports the Web Share API.
