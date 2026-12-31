---
name: team
description: devteam 角色的分工與共用規則。在有 `docs/agents/dev-workflow.md` 的 repo 實作、修 bug、審查、triage 或收票前載入；devteam 的每個角色開工時也先讀它。
---

# devteam

## 分工

開發與審查交給 devteam 的角色：`rd`、`pm`、`qa`、`sa`、`uiux`，定義在外掛根目錄的 `agents/<角色>.md`（本技能目錄往上兩層），何時用哪一個寫在各自的 description，派法見〈平台設定〉。主 session 不 inline 從頭做到尾。合併前的關卡與開 PR、合併的分工寫在 [`agents/rd.md`](../../agents/rd.md)；主 session 已經自己做完實作的那一次不必重開代理重做，剩下的關卡照它〈關卡〉走完，合併來自票的 PR 之後、回報完成之前走 Definition of Done。

以隔離 worktree 派出的 `rd` 停在動工前回報、還沒有改動時，worktree 會被清掉；要它繼續就改派新的 `rd`，把前一位的交接寫進派工，不喚回原代理——喚回不會重建隔離，它寫不了檔。已有 commit 的分支先確認 worktree 還在再喚回。

接手別人做到一半的分支時，先讀票的留言與 `git log <base>..HEAD`，從第一個沒做完的 slice 續作：前一位留下的 commit 與讀數是輸入，已完成的 slice 不重做，合併前的關卡照常對最後的 HEAD 跑。

## 平台設定

- **Claude Code**：`subagent_type` 寫 `devteam:<角色>`，以前景等回報（`run_in_background: false`）；喚回指 SendMessage。
- **Codex**：用目前 session 的子代理工具派工，指定角色、任務與工作目錄，請子代理先載入已安裝的 devteam `team` 技能、讀對應的角色檔再執行。子代理讀不到技能時，派工者從已安裝的外掛讀出角色檔，把正文隨任務交給它。角色檔 frontmatter 的 `tools` 只在 Claude Code 強制；Codex 上非 `rd` 角色不改檔只靠下一段的規則。
- 平行寫入各用獨立 worktree。`rd` 到了派工深度上限開不出審查代理時，由主 session 接手派審查。
- 平行派多個代理時，派工寫明每個代理（含它再派的子代理）同時能起幾個容器，閒置的立刻停；收到回報後自己列容器確認沒有殘留。不設上限時每個代理各起量測與對照環境，機器會被塞滿，代理也常回報已停但實際還在。
- 自己開的背景工作（背景指令、輪詢迴圈、監看）一律設時間上限（`timeout`、迴圈次數），等程序結束看 pid 不用 `pgrep -f`，交回報前停掉。條件寫錯的等待迴圈不會自己結束，`pgrep -f` 又會比對到迴圈自己的指令，代理交了回報仍停在「等背景工作」，派工者只能手動停掉。

只有 `rd` 改 repo 檔案與 commit；其他角色不改，也不用 Bash 繞過，寫 tracker、臨時注入缺陷與實機驗收的例外寫在各自的定義裡。

## 專案契約

角色只寫通用的做法，專案的事實由 repo 裡這幾個檔提供，角色以「檔名〈節名〉」引用。缺檔或缺節時回報缺哪一個、建議使用者用 devteam 的 `setup-team` 技能補上，不臆測。每一節要寫什麼在 `setup-team` 技能的 `contract.md`。

| 檔案 | 節 |
| --- | --- |
| `AGENTS.md` | 產品的使用者是誰；bug 最壞會造成什麼；角色另外要停下來問的事；一行指向 `docs/agents/` |
| `GLOSSARY.md` | 詞彙（選用）；根目錄有 `GLOSSARY-MAP.md` 時照它找到所屬 context 的那一份 |
| `docs/agents/issue-tracker.md` | 讀寫票的指令、〈什麼該變成票〉、〈Definition of Done〉 |
| `docs/agents/triage-labels.md` | 類別、狀態與手動維護的標籤字串 |
| `docs/agents/dev-workflow.md` | 〈指令〉、〈分支、commit 與合併〉、〈畫面〉（選用）、〈實機驗收〉（選用；有這一節就是交付前必做） |
| `docs/agents/testing.md` | 〈這個 repo 的指令〉、〈測試分層〉；寫測試或審測試前，連同下面的〈測試判準〉先讀 |

節裡寫「依 team 的 `defaults/<檔>.md`〈節名〉」時，先讀本技能 [`defaults/`](defaults/) 的那一節，再套用專案在同一節列的補充與例外；兩邊衝突以專案為準。

### 測試判準

該不該寫（六條門檻）、反向驗證（第 5 條）與 docstring 寫什麼，不是專案必填的節。照這個順序找，用第一個找到的那一份：

1. `docs/agents/testing.md` 或 `AGENTS.md` 指定的測試規範。
2. repo 裡名為 `testing` 的 skill（`.agents/skills/testing/` 或 `.claude/skills/testing/`）。
3. 本技能的 [`defaults/testing.md`](defaults/testing.md)。

`docs/agents/testing.md` 另有〈六條門檻〉、〈第 5 條：反向驗證怎麼做〉或〈docstring 寫什麼〉時，當成那一份的補充與例外。

## 每個角色都照做

- 詞彙用 `GLOSSARY.md` 定義的詞，不漂到它 `_Avoid_` 的同義詞。要用的概念不在詞彙表裡，先想是不是在發明這個專案不用的語言；真的有缺口就交給 `domain-modeling`。
- 「使用者」指 `AGENTS.md` 說的產品使用者，不含維護者。講使用者體驗的描述用使用者看得懂的白話，不用工程比喻。
- 問使用者的題目要不靠上下文就讀得懂——你讀過的檔他沒讀過。先用一句看得到的現象（畫面、使用者操作、資料結果）講卡在哪；問行為不問做法，做法名稱最多放括號；選項寫選了之後誰會看到什麼不同與代價。`GLOSSARY.md` 以外的內部詞與自造標籤第一次出現附一句白話，解釋不出來就還不該問。他說看不懂時改用具體例子重講，不重複原句。
- 找不到問題就說沒有，不湊清單。
- 審查只擋這次改動造成的：在受審 HEAD 展示得出的失敗，或這次改動新碰到、複製出去的既有問題。base 就有的問題一行回報，去處照 `issue-tracker.md`〈什麼該變成票〉。
- 每條 finding 標證據等級，讀的人才分得出哪些是跑出來的、哪些是讀出來的：**實機重現**／**跑過**（附指令與輸出）／**推演**（從正式入口一步步走到壞掉的那一行）／**指到行**（只有 `檔:行`）。會擋合併的嚴重度（「要改」「擋出貨」）至少要推演；只指到行的先補跑或推演，補不出來就降一級。推演得到 `AGENTS.md` 寫的最壞後果的，一律擋合併：嚴重度以專案定的後果為準，不以審查者的印象為準。
- 縮票上的範圍、做不可逆的改動，只有使用者能決定：停下來問他，不交給代理、不自己定。
- 決定與它的理由放哪裡，照 `AGENTS.md` 的權威來源；沒寫的話，還沒做的事連同決定寫在票上，做完後理由寫在擋得住它的地方（lint、測試、CI），擋不住的寫在程式旁的註解或 as-built spec。repo 有 ADR 時只記選了什麼、為什麼、否決了什麼、後果；欄位清單、演算法、參數值、現況盤點、切換步驟屬於實作票——它們會隨實作改，決策紀錄不會。
- 回覆、文件、票與 PR 先寫結果，每項事實只寫一次。建立或更新 PR 前讀 `.github/pull_request_template.md`，按最終改動重寫標題與正文，刪掉可選空段落與提示註解；`pr` skill 的段落只填進範本裡對應的位置，repo 沒有範本時才照 `pr` 的範本寫。

## 取用 skill

只能由使用者手動啟動的 skill（Claude Code 的 `disable-model-invocation: true`、Codex 的 `allow_implicit_invocation: false`），代理叫不動。devteam 的 `autopilot` 只在使用者明確呼叫時開始，代理不代為展開。其他手動 skill 要照它做時：

1. 找 SKILL.md：先從目前平台的技能清單找。Claude Code 沒列出時，在 `~/.claude/plugins`（本機裝在底下的 `cache/`，雲端 session 在 `synced/`）與 Claude 桌面版的資料目錄（macOS 是 `~/Library/Application Support/Claude`，Windows 是 `%APPDATA%\Claude`）底下找 `*/skills/*/<skill>/SKILL.md`。出來多份時取所屬 plugin 的 `.claude-plugin/plugin.json` 版本最高的——快取會留著舊版本。找不到就回報沒裝，不猜路徑。
2. 連同它引用的參考文件讀完照做。寫 ADR、查或寫 out-of-scope 知識庫的步驟，repo 沒有那個目錄（`docs/adr/`、`.out-of-scope/`）就略過。
3. 回報標明「照 `<skill>` 的 SKILL.md 展開，不是跑 `/<skill>`」。

要跟使用者一輪輪對話才能定案的（grilling 類、`to-questionnaire`、`wait-what`、`teach`、triage 裡的 grilling 段落）子代理不代做：停下來把問題列給使用者，請他在主 session 進行。`to-spec`、`to-tickets` 也留在主 session。代理之間交接時，自己寫一份 markdown 到 scratch 目錄，段落照 `handoff` 的 SKILL.md。

## 推薦選項的判準

grilling、triage 或代定時要推薦一個選項：選讓每一條影響正確性的規則只有一個權威來源、同時引入最少新概念的最小設計——KISS。「最小」指要理解的概念、介面、接縫與例外最少，不是行數最少。依序問：

1. 哪些規則影響正確性？各自的權威該在哪個既有模組？
2. 能否加深既有模組，讓 caller 只拿到完成責任所需的最窄介面？
3. 能否沿用既有函式、錯誤處理與接縫？出現真實的第二種變體才加 adapter 或通用抽象（YAGNI）。
4. 能否在資料第一次進入可信範圍時拒絕不合法狀態（parse, don't validate），又不擴張到題目以外的 hardening？
5. 測試能否穿過正式介面驗證行為，而不讀私有實作？

使用者要求代為選擇時照這個順序選定並說明主要取捨，否則每題給推薦答案讓他決定。推薦不是擴張範圍或執行外部動作的授權。

