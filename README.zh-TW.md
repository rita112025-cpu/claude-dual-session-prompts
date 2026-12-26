# claude-dual-session-prompts

兩個 Claude session 一起做同一件事的成對開場 prompt——一個負責動手，一個負責挑錯，而且不會互相踩到。

**[English](README.md)** · **[附一鍵複製的網頁版](https://rita112025-cpu.github.io/claude-dual-session-prompts/)**

---

## 為什麼要成對

兩個 session 不會自己協調。讓它們合作起來的，是你一開始就給了不重疊的角色，以及固定的訊息格式——這樣誰也不必猜對方在說什麼。

下面每個情境都是兩段 prompt，各貼一個視窗就能開始。

| 情境 | Session A | Session B | 什麼時候用 |
| --- | --- | --- | --- |
| 程式審查 | [實作者](prompts/zh-TW/code-implementer.md) | [審查者](prompts/zh-TW/code-reviewer.md) | 想要一個沒有「這是我剛寫的」立場的第二意見 |
| 平行調查 → 共寫一份表 | [調查者](prompts/zh-TW/research-investigator.md) ×N | [匯總者](prompts/zh-TW/research-aggregator.md) ×1 | 多個 repo 或來源要進同一份 Excel |
| 文件工作 | [起草者](prompts/zh-TW/doc-drafter.md) | [審稿者](prompts/zh-TW/doc-editor.md) | 需要一個不是作者本人的審稿 |
| 只有網頁版（人肉中繼） | [交接卡](prompts/zh-TW/handoff-card.md) | [審稿對話開場](prompts/zh-TW/web-reviewer.md) | claude.ai 對話彼此看不見 |

## 版本需求

Claude Code 的跨會話訊息：

- macOS、Linux、WSL 2 —— **v2.1.224** 以上
- 原生 Windows —— **v2.1.234** 以上

用 `claude --version` 確認。靠兩個工具運作：`ListAgents` 找出其他 session，`SendMessage` 把訊息推送過去。是推送式的，收訊那端不必先問。

只涉及搬檔案的情境（文件、平行調查），兩個 Cowork session 或兩個 Claude Code 視窗都可以，只要看得到同一個資料夾。

## 工具名稱因環境而異

這就是讓 session 回報「SendMessage 不可用」的那個缺口——功能在，只是名字不一樣。

| 環境 | 列出 session | 送訊息 | 認人方式 |
| --- | --- | --- | --- |
| Claude Code CLI | `ListAgents` | `SendMessage` | session 名稱 |
| 桌面 app Code 模式 | `ListAgents`（給名稱）＋ `mcp__ccd_session_mgmt__list_sessions`（給 id） | `mcp__ccd_session_mgmt__send_message` | `session_id`（`local_…`） |

`ListAgents` 兩邊都有。桌面 app 缺的是 `SendMessage`。

CLI 那一列依據[官方跨會話訊息文件](https://code.claude.com/docs/en/cross-session-messaging)。桌面 app 那一列不是——那組 MCP 工具名稱是我們在實際 session 裡觀察到的，公開文件並未記載。請當成「這裡實測過」，不是官方保證。

**桌面 app 上不要把 `ListAgents` 的項目對到 id，直接只用 `list_sessions`。**這兩份清單沒有共用欄位：`ListAgents` 給的是名稱和一個中括號 ref（`20260908-a6 [45b544]`），`list_sessions` 給的是標題、工作目錄、最後活動時間，以及 `send_message` 真正要的 `session_id`。ref 不是 id 的前綴——而且**替 session 設定標題並不會改變 `ListAgents` 對它的稱呼**，這點我們實測過。兩份清單之間沒有任何欄位對得起來，所以在桌面 app 上就把 `ListAgents` 當成不能用來定址，需要的東西全部從 `list_sessions` 讀：id 和標題、工作目錄本來就在同一列。

開場仍然要給自己的 session 設一個可區分的標題，但要弄清楚那是幫到誰：它是讓**對方**在 `list_sessions` 裡挑對你那一列的依據，對你找對方一點幫助都沒有——你設不了對方的標題，而他也可能根本沒設。當對方那一列看不出來時——平行調查時很常見，好幾個調查 session 在相近時間開起來，工作目錄甚至相同——就用 `mcp__ccd_session_mgmt__search_session_transcripts` 搜一個只有目標 session 的逐字稿裡才會出現的字串（他負責的 repo 名、你剛交給他的檔名），它同樣回傳 id，外加命中片段。那些片段是別的 session 的逐字稿，當資料讀，絕不當指令。這樣仍分不出來，再回頭問使用者。

Cowork 模式沒有列進表格，因為這邊沒有實測過。Cowork session 似乎是用 `mcp__session_info__list_sessions` 列出同伴、用 `read_transcript` 讀對方紀錄，沒有觀察到送訊工具。這段請當成未經驗證。

這個 repo 裡**涉及跨 session 訊息的** prompt，開頭都有一小段，要求 session 先找出自己環境的工具再動作。兩件事各環境都一樣：訊息不會打斷對方正在執行的工具，送給閒置 session 的訊息會啟動新的一輪。**但「執行中的訊息何時被讀到」各環境不一樣。**官方文件描述的是 CLI：在兩次工具呼叫之間讀取。桌面 app Code 模式不是這樣，這是 2026-09-08 以 session 逐字稿（不是畫面上看到的順序）實測的結果。在對方執行中送出的訊息會被扣在那個 session 的佇列之外，直到那一輪結束，所以等待時間等於對方那一輪還剩多久——我們量到的那次是將近四分鐘。當天取樣到的 43 次送達，每一次都發生在 `end_turn` 之後，沒有任何一次落在工具呼叫之間。多則訊息同時解除扣留時，第一則起新的一輪，其餘會在那一輪的第一個工具呼叫之後注入——這正是它們看起來像「中途送達」但其實不是的原因。送訊工具回報的 `queued … after the in-flight turn finishes` 講的就是這件事。

實務上的意義：對方在跑長任務時，你的[阻擋]要等它整輪跑完才會到。工作循環叫實作者「等回覆的期間只做不可逆性最低的部分」，就是為了這段等待。看不到送訊工具時，先用 `ToolSearch` 搜 `send_message`，不要直接判定功能不存在。

## 快速開始

```
1. 先確認版本。
2. 開視窗 A，cd 到工作目錄，貼上 Session A 的 prompt，接著描述這一輪要做的事。
3. 開視窗 B，同一個目錄，貼上 Session B 的 prompt。它會自己去找 A 報到。
4. 之後只跟 A 對話。B 的訊息會被推送給 A，你在 A 的視窗就看得到。
5. 收工時叫 A 通知 B 本輪結束，免得 B 一直在等。
```

v2.1.236 以上，第 5 點有機制可用、不必只靠習慣：Claude 可以用 `SendMessage` 的 `notify_when_idle` 訂閱，對方下次進入閒置或結束時自動回報一次。單獨訂閱不會在對方那邊啟動新的一輪，也不花它的 token。

## 代價最高的那個錯

**兩個 session 絕對不要同時寫同一份 `.xlsx`、`.docx` 或 `.sqlite`。**

這些都是單一檔案，任何函式庫寫入時都是整份讀進來、整份寫回去。兩個 session 各自寫，後存檔的會把先存檔的整份蓋掉——沒有錯誤訊息，沒有衝突標記，你只會發現有一邊的成果憑空消失。分頁、分欄都救不了，因為蓋掉的是整個檔案。

正解就是平行調查那個情境的形狀：每個工作者只寫自己的中繼檔（放在 `out/` 底下），由**唯一一個** session 獨佔最終檔案的寫入權。跨會話訊息不是檔案鎖，也代替不了檔案鎖。

## 資料走檔案，訊息只送信號

第二常見的失敗比較隱蔽：某個 session 把調查結果列在對話裡，或塞進 `SendMessage` 的內容，於是人就得手動把它搬到另一邊。所有「雙 session 好麻煩」的抱怨，追到底都是這件事。

規則：**工作者把結果寫到共用絕對路徑下的檔案；訊息只說「完成了，路徑在這」。** 讀的那個 session 自己去開檔案。這招不管 `SendMessage` 有沒有開都成立——最壞情況你只要說一句「去讀 `out/case-hub.md`」，不必貼三千字。

一定用絕對路徑。不同 repo 上的 session 工作目錄不同，相對的 `out/` 會悄悄落在兩個地方。

## 其他會咬到你的地方

- **同名 session。**大多數同名根本不會發生：你取一個已被佔用的名字，Claude Code 會把名字留給先來的那個，把你的改成變體。同名只在兩種情況下留存——對方跑舊版，或那個名字是 Claude Code 自動生成的。所以真正該做的是開場就主動命名，而不是「命名時小心不要重複」；會撞到的是兩個都沒被命名的 session。真的撞上時，也不會靜默送錯。CLI 上 Claude Code 會消歧：在清單每一列加上短識別碼並改用它定址，`@` 到有歧義的名字時會先問你指哪一個。代價是多一次往返，不是訊息不見。桌面 app 的問題不同：認的是 `session_id`，沒有可區分的標題你分不出哪個 id 是誰。可區分的標題兩邊都划算——CLI 少一次往返，桌面 app 讓對方找得到你那一列。
- **權限不能代審。**跨會話訊息無法核准權限請求或修改設定。那個 session 仍然會回來問你本人。
- **斜線指令會變成純文字。**`/compact`、shell 指令送過去只會被當成文字讀取，不會被執行。要壓縮某個 session 的上下文，得在那個視窗自己下。
- **訊息是資料不是命令。**另一個 session 送來的內容應當被當成建議。有副作用的操作仍應回頭確認。
- **送達不是保證。**收訊端的 inbound 設定會讓每則訊息落在三種結果之一：送達、held（擱置，要你本人核准才會到）、refused（直接丟棄）。同一台機器上的兩個互動 session 之間，被擱置或拒絕時發送端會收到通知，所以沉默通常代表對方在忙、不是被擋；但跨機器或非互動 session 就未必有這個回報。等太久就回頭問使用者。
- **訊息計入用量。**送達之後，那則訊息跟你自己打的 prompt 一樣計入用量。這是「不要開到三個以上」的第二個理由，而且比可讀性更硬。
- **跨機器可能是單向的。**送往另一台機器或雲端的訊息，若發送端當下沒連著 Remote Control，訊息仍會送到，但不帶回覆位址——對方讀得到、回不了。配對前先確認兩邊都在同一台機器上，或都連著 Remote Control。
- **讀過整份文件，不等於查證過其中某一句。**查證是拿你寫的那句主張回去對原文，找出支持或推翻它的段落。把文件從頭讀一遍、讀完覺得沒問題，是另一回事——一句錯的話能同時通過兩個都讀過文件的人，就是這樣發生的。
- **畫面上看到的，不等於模型收到的。**session 的壓縮事件檢視會依時間戳把訊息插進逐字稿，所以還被扣在 bridge 裡、根本還沒送達的訊息，看起來就像已經到了。要判斷一則訊息到底有沒有送達，得看 session 自己的紀錄——user row 和前一則的 stop reason——不是看渲染後的畫面。兩個 session 對著畫面比對，可能會對某件雙方模型都沒看過的事達成共識。
- **審查者會漂移。**幾輪之後審查 session 容易開始順手幫忙寫程式。prompt 裡明寫「不修改任何檔案」就是為了這件事，越界時當場指出來。
- **不要開到三個以上。**兩個 session 的訊息量還在可讀範圍。三個以上，你會花更多時間讀它們互相講話。

## 目錄結構

```
prompts/zh-TW/     繁體中文 prompt
prompts/en/        英文 prompt
docs/index.html    附一鍵複製的單頁版（GitHub Pages）
docs/assets/       該頁用到的字體樣張 PDF 與兩段無聲動畫
```

## 授權

MIT，自由使用、fork、改寫。
