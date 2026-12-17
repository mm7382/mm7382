# Michael Chuang · Future Lab / 未來實驗室

I’m Michael Chuang, the independent creator of [Future Lab](https://mm7382.github.io/pec-ai-agent-training/) and a hardware and systems integration engineer. I build browser tools and hands-on guides for testing engineering ideas before they reach the bench.

我是 Michael，做硬體與系統整合。我把工作裡常遇到的工程問題，做成打開瀏覽器就能試的工具與教材。

## Start here: Why does the plug still catch? / 開孔夠大，插頭為什麼還會卡住？

The opening is 1 mm taller than the plug, but the top edge still overlaps by 0.10 mm. Try **Centre** and watch the clearance change to **0.50 mm**.

開孔比插頭高 1 mm，上緣卻還是卡住 0.10 mm。按一下 **置中**，看看間隙怎麼變成 **0.50 mm**。

[Try the 3D Connector Lab](https://mm7382.github.io/pec-ai-agent-training/connector-offset-clearance-calculator.html?lang=en&utm_source=github&utm_medium=referral&utm_campaign=profile_connector_lab#fit=0,16.55,14.55,15.55,13.55,0,0.6) · [試玩 3D 接頭試裝台](https://mm7382.github.io/pec-ai-agent-training/connector-offset-clearance-calculator.html?lang=zh-Hant&utm_source=github&utm_medium=referral&utm_campaign=profile_connector_lab#fit=0,16.55,14.55,15.55,13.55,0,0.6)

*Illustrative geometry, not a production tolerance check. / 示範尺寸，不能代替量產公差驗證。*

[Future Lab in English](https://mm7382.github.io/pec-ai-agent-training/index.html?lang=en&utm_source=github&utm_medium=referral&utm_campaign=profile_readme) · [未來實驗室首頁](https://mm7382.github.io/pec-ai-agent-training/index.html?lang=zh-Hant&utm_source=github&utm_medium=referral&utm_campaign=profile_readme)

## Where would you put the Wi-Fi router? / 路由器該放哪裡？

**[Can a 1 dB change flip the winner?](https://mm7382.github.io/pec-ai-agent-training/teaching/wifi-course.html) · [差 1 dB，冠軍會換人嗎？](https://mm7382.github.io/pec-ai-agent-training/teaching/wifi-course.html#zh)**  
Try the two seating plans in your browser or download the 12-minute lesson in English or Traditional Chinese. Common Cartridge 1.1 and Open edX Studio packages are available for empty test courses only. 先試兩種座位配置，再決定是否下載雙語教材。匯入請用空白測試課程，Studio 會覆寫整門課。

Does the best spot for one laptop also give the strongest signal in the room’s weakest spot? [Try the 5 GHz simulation](https://mm7382.github.io/pec-ai-agent-training/wifi-lab/?lang=en). Choose **Best router spot → Apply suggestion**, switch to **Room**, then run the search again.

筆電收訊最強的位置，也能讓房間裡收訊最差的角落變好嗎？[打開 5 GHz 模擬客廳](https://mm7382.github.io/pec-ai-agent-training/wifi-lab/?lang=zh-Hant)，按「找路由器最佳位置」並套用建議，切到「全室取樣」再找一次。

<details>
<summary>Compare the two results / 展開看兩次結果</summary>

| Router / 路由器位置 | Laptop / 筆電 | Weakest of six / 六點中最弱 |
| --- | ---: | ---: |
| Right desk / 書桌右 | −23.7 dBm | −49.7 dBm |
| Right console / 電視櫃右 | −46.1 dBm | −46.1 dBm |

Moving to the TV console improves the weakest reading by 3.6 dB, but the laptop loses signal. These estimates cover five candidate positions in the default room. Check your own space with measurements.

移到電視櫃右側，六點中最弱的訊號提高了 3.6 dB，筆電收訊卻變弱了。這是預設客廳五個候選位置的模擬結果，家裡的情況仍要實測。

[Class worksheet](https://mm7382.github.io/pec-ai-agent-training/wifi-lab/guide-en.html#classroom) · [課堂實驗單](https://mm7382.github.io/pec-ai-agent-training/wifi-lab/guide.html#classroom)

</details>

<!-- futurelab-pick -->
## 你能預測 AI 的下一步嗎？ / Can you predict the next move?

夏娃試了四次，為什麼還是喝不到水？先猜她下一步會做什麼，再對照伊甸園裡兩位 AI 居民的行動紀錄。

Eve tried to drink four times. What got in her way? Make three predictions, then compare them with a saved run of two AI agents in Eden.

[猜三題](https://mm7382.github.io/pec-ai-agent-training/eden-decision-replay.html?utm_source=github&utm_medium=referral&utm_campaign=eden_profile) · [Try the replay in English](https://mm7382.github.io/pec-ai-agent-training/eden-decision-replay-en.html?utm_source=github&utm_medium=referral&utm_campaign=eden_profile)
<!-- /futurelab-pick -->

## 互動新作 / Try the latest projects

| 繁體中文 | English |
| --- | --- |
| [波形製造所](https://mm7382.github.io/pec-ai-agent-training/uwb-lab/) · 五道脈波，能把頻譜利用率調到 30% 嗎？ | [Pulse Studio](https://mm7382.github.io/pec-ai-agent-training/uwb-lab/?lang=en) · Tune five pulses by hand, then see how a genetic algorithm does. |
| [你是哪一種未來人？](https://mm7382.github.io/pec-ai-agent-training/journal-one-message.html) · 做七個選擇，拆開一封來自 2150 年的信。 | [What kind of future human are you?](https://mm7382.github.io/pec-ai-agent-training/journal-one-message-en.html) · Make seven choices and open a letter from 2150. |
| [回來以後](https://mm7382.github.io/future-world/) · 初次見面，她為什麼問我還記不記得她？從三個視角讀完整故事。 | [Upon Returning](https://mm7382.github.io/future-world/en/) · Read the first two scenes through Michael’s and Lucy’s eyes. |

## 正在做的作品 / What I’m building

- **AI 自主世界 / Autonomous AI Worlds** — 在雅特蘭提斯、古埃及與伊甸園觀察 AI 居民如何找資源、分工與建造。可以查看各世界的地圖、聚落與決策紀錄。[繁中](https://mm7382.github.io/pec-ai-agent-training/worlds.html?lang=zh-Hant&utm_source=github&utm_medium=referral&utm_campaign=profile_worlds) · [English](https://mm7382.github.io/pec-ai-agent-training/worlds.html?lang=en&utm_source=github&utm_medium=referral&utm_campaign=profile_worlds)
- **AI Agent 實作 / AI agent workflows** — 從資料整理、文件比對到事項追蹤，把任務做成可重複使用、可驗收的工作流程。[公開教材 / Learning resources](https://mm7382.github.io/pec-ai-agent-training/learning.html?lang=zh-Hant&utm_source=github&utm_medium=referral&utm_campaign=profile_readme)

## 最近文章 / Recent writing

- [One Brain, Many Agents: A reviewed memory shared by Claude Code and Codex](https://mm7382.github.io/pec-ai-agent-training/journal-one-brain-many-agents-deep-dive.html?utm_source=github&utm_medium=referral&utm_campaign=profile_writing) — 一個大腦給多個 AI 共用：MCP、審核閘門與四個月真實數字
- ["Too many open files" on macOS: when an MCP server ate the file table](https://mm7382.github.io/pec-ai-agent-training/journal-mcp-server-file-descriptor-leak.html?utm_source=github&utm_medium=referral&utm_campaign=profile_writing) — 背景 AI 小工具把系統檔案上限吃光
- [Why Claude Code felt dumber than Codex (it wasn't the model)](https://mm7382.github.io/pec-ai-agent-training/journal-why-claude-code-felt-dumber.html?utm_source=github&utm_medium=referral&utm_campaign=profile_writing) — 兩個 AI 表現差，原因在自己寫的規則檔
- [Claude Code Writes, Codex Reviews: a two-agent workflow that doesn't fight](https://mm7382.github.io/pec-ai-agent-training/journal-claude-code-writes-codex-reviews.html?utm_source=github&utm_medium=referral&utm_campaign=profile_writing) — 一個 AI 寫程式、另一個只負責驗收
- [Where the Tokens Actually Go: Measuring a Claude Code session](https://mm7382.github.io/pec-ai-agent-training/journal-where-the-tokens-go.html?utm_source=github&utm_medium=referral&utm_campaign=profile_writing) — 實測 AI 額度真正花在哪裡

也在 dev.to 以系列連載 / Also on dev.to as a series: [Running Claude Code and Codex on One Mac](https://dev.to/michael_chuang_f9e5809d21/where-the-tokens-actually-go-measuring-a-claude-code-session-4kld)

## App 與作品 / Apps and projects

- [易見](https://mm7382.github.io/work/yijian.html) · [2027 年度易經指南](https://mm7382.github.io/pec-ai-agent-training/yijian-app.html)
- [時來－紫微](https://mm7382.github.io/pec-ai-agent-training/ziwei-app.html) · [排得好](https://mm7382.github.io/work/shiftok.html)
- [古裝照片 AI 遊戲（Mac 本機測試版）](https://mm7382.github.io/work/costume-photo.html) · [完整作品集 / Portfolio](https://mm7382.github.io/)

[開發日誌 / Dev journal](https://mm7382.github.io/pec-ai-agent-training/journal.html) · [技術合作 / Get in touch](https://mm7382.github.io/pec-ai-agent-training/services.html)
