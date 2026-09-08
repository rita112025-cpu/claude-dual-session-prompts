# claude-dual-session-prompts

兩個 Claude session 一起做同一件事的成對開場 prompt——一個負責動手，一個負責挑錯，而且不會互相踩到。

**[English](README.md)** · **[附一鍵複製的網頁版](https://YOUR-USERNAME.github.io/claude-dual-session-prompts/)**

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

## 快速開始

```
1. 先確認版本。
2. 開視窗 A，cd 到工作目錄，貼上 Session A 的 prompt，接著描述這一輪要做的事。
3. 開視窗 B，同一個目錄，貼上 Session B 的 prompt。它會自己去找 A 報到。
4. 之後只跟 A 對話。B 的訊息會被推送給 A，你在 A 的視窗就看得到。
5. 收工時叫 A 通知 B 本輪結束，免得 B 一直在等。
```

## 代價最高的那個錯

**兩個 session 絕對不要同時寫同一份 `.xlsx`、`.docx` 或 `.sqlite`。**

這些都是單一檔案，任何函式庫寫入時都是整份讀進來、整份寫回去。兩個 session 各自寫，後存檔的會把先存檔的整份蓋掉——沒有錯誤訊息，沒有衝突標記，你只會發現有一邊的成果憑空消失。分頁、分欄都救不了，因為蓋掉的是整個檔案。

正解就是平行調查那個情境的形狀：每個工作者只寫自己的中繼檔（`out/<名稱>.csv`），由**唯一一個** session 獨佔最終檔案的寫入權。跨會話訊息不是檔案鎖，也代替不了檔案鎖。

## 其他會咬到你的地方

- **同名 session 分不清。**訊息是靠 `ListAgents` 列出的名稱找對象的。兩個 session 取同一個名字，訊息就有機會送錯人，而且不會有人告訴你。開場先取好可區分的名字。
- **權限不能代審。**跨會話訊息無法核准權限請求或修改設定。那個 session 仍然會回來問你本人。
- **斜線指令會變成純文字。**`/compact`、shell 指令送過去只會被當成文字讀取，不會被執行。要壓縮某個 session 的上下文，得在那個視窗自己下。
- **訊息是資料不是命令。**另一個 session 送來的內容應當被當成建議。有副作用的操作仍應回頭確認。
- **審查者會漂移。**幾輪之後審查 session 容易開始順手幫忙寫程式。prompt 裡明寫「不修改任何檔案」就是為了這件事，越界時當場指出來。
- **不要開到三個以上。**兩個 session 的訊息量還在可讀範圍。三個以上，你會花更多時間讀它們互相講話。

## 目錄結構

```
prompts/zh-TW/     繁體中文 prompt
prompts/en/        英文 prompt
docs/index.html    附一鍵複製的單頁版（GitHub Pages）
```

## 授權

MIT，自由使用、fork、改寫。
