# 開 PR 前的檢查 hook

`rd` 開 PR 前要跑〈指令〉的全套，但那是指示：長 session 經過 compaction 會忘，代理也可能判斷「應該沒事」。這個 hook 讓 Claude Code 在任何 session 要執行 `gh pr create` 或 `gh pr ready` 時先跑全套，沒過就擋下那個指令、把失敗輸出交給代理。使用者選了要裝才照這份做。

## 前提

- 只有 Claude Code。plugin 的代理不支援 frontmatter 的 `hooks`，所以裝在目標 repo 的 `.claude/settings.json`，對進這個 repo 的每個 session 都生效。擋在開 PR 這個對外動作上，而不是代理結束時：子代理結束時的 `SubagentStop` 擋不回已經交出回報的代理。Codex 沒驗證過，不裝。
- 〈指令〉的全套是一支指令或腳本，CI 也跑同一支：hook 與 CI 檢查的是同一件事。
- 全套在十分鐘內跑完（hook 預設 600 秒逾時）。跑不完的部分留給 CI，在 `dev-workflow.md`〈指令〉寫明哪些只在 CI 跑。
- 它只比對指令文字，`sh -c`、別名或直接呼叫 GitHub API 都繞得過。真正擋合併的仍是主線以名稱要求的 CI（`dev-workflow.md`〈分支、commit 與合併〉）；這個 hook 讓代理在開 PR 前就看到紅燈，不必等 CI。

## 1. 腳本

`.claude/hooks/pr-gate.sh`，`<全套>` 換成這個 repo 的指令：

```bash
#!/bin/bash
# 開 PR 或轉成可審之前跑全套檢查；沒過就擋下這個指令，把失敗輸出交給代理。
input=$(cat)
cmd=$(jq -r '.tool_input.command // ""' <<<"$input")
grep -Eq '(^|[;&|[:space:]])gh[[:space:]]+pr[[:space:]]+(create|ready)([[:space:]]|$)' <<<"$cmd" || exit 0
grep -Eq -- '--undo' <<<"$cmd" && exit 0
cd "$(jq -r '.cwd' <<<"$input")" || exit 2

log=$(mktemp)
if <全套> > "$log" 2>&1 < /dev/null; then rm -f "$log"; exit 0; fi

echo "全套檢查沒過，不能開 PR 或轉成可審：" >&2
tail -n 80 "$log" | tail -c 8000 >&2
rm -f "$log"
echo "修掉再開；檢查本身有錯或缺環境時，不要繞過，在回報寫明卡在哪。" >&2
exit 2
```

- 結束碼：0 放行；2 擋下指令，stderr 交給代理；其他值被當成 hook 自己壞了，指令照樣執行。測試失敗常見的 1 因此要轉成 2。
- `gh pr ready --undo` 放行：轉回 draft 不需要檢查。
- `cwd` 是代理所在的目錄，在 worktree 裡開 PR 時檢查的是那個 worktree。

## 2. 設定

併進 `.claude/settings.json`（`chmod +x` 腳本）：

```json
{
  "hooks": {
    "PreToolUse": [{
      "matcher": "Bash",
      "hooks": [{ "type": "command", "command": "\"$CLAUDE_PROJECT_DIR\"/.claude/hooks/pr-gate.sh" }]
    }]
  }
}
```

要問使用者：要不要同時在 `permissions.deny` 加 `Edit(/.claude/hooks/**)` 與 `Edit(/.claude/settings.json)`，讓代理改不了自己的關卡。這兩條對每個 session 都生效，之後維護者要改 hook 得自己在編輯器改；加的話放在這一步最後，它一加上就會擋住接下來的編輯。

## 3. 驗

在全新 clone 裡（不帶本機被忽略的檔）各跑一次，看結束碼：

```bash
jq -nc --arg c "gh pr create --draft" --arg d "$PWD" '{tool_input:{command:$c},cwd:$d}' | .claude/hooks/pr-gate.sh; echo "exit=$?"
```

- 全套綠：0。
- 改壞一支測試：2，stderr 有失敗的測試名。還原那支測試。
- 指令換成 `gh pr view`、`gh pr ready --undo`：0，而且沒有跑全套。

`dev-workflow.md`〈指令〉加一句：開 PR 前由這個 hook 跑全套。
