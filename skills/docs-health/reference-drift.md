# 引用漂移

文件與註解引用程式的檔名、路徑或識別字，程式搬家、改名時沒有東西逼它們跟著改，就會悄悄指向不存在的東西。第 5 步每次都照下面四項查，選中的區塊與版控裡的程式註解都算；查到的項目在報告裡照〈修法〉建議。

## 檢測

先列出這個 repo 的**程式樹**（放原始碼與測試的目錄，如 `src/`、`tests/`、`backend/src/`）與註解語法，下面四項都以它為準。每一項附出處 `檔:行` 與驗證用的指令。

1. **文件寫了程式樹裡的檔案路徑**：AGENTS.md、CLAUDE.md、README、`docs/`、規格裡指到程式樹底下單一檔案的路徑（如 `backend/src/tenant/merge.ts`），列為容易漂移，建議改寫成模組與函式名。
   - 不帶目錄的檔名（`mapping.ts`、`tenant.test.ts`）也算：它一樣會在改名時失效。
   - 不帶目錄、含萬用字元的檔名 pattern（`support-*.test.ts`）也算：它綁著檔案的命名方式，改名時一樣失效。
   - 只寫到模組資料夾的不算；帶目錄的萬用字元 pattern（`src/**/*.graphql`）描述的是整棵樹的一類檔，也不算。
   - 讀者要照著動手的檔不算：生成檔、設定檔、環境檔、migration 目錄、指令要指定的入口檔，以及指令或工具拿來當輸入的原始碼（如 codegen 讀的 schema 模組）——它們的路徑本身就是操作的一部分。
2. **路徑與連結已經不存在**：文件裡反引號中的路徑與 Markdown 相對連結，逐一用 `test -e` 對基準 commit 驗證；不帶目錄的檔名用 `git ls-files '*/<檔名>' '<檔名>'` 在整棵樹找。不進版控、照 README 在本機建的檔（`.env`）標明後略過。
3. **文件引用的識別字已經不存在**：反引號裡看得出是程式名稱的寫法——camelCase、PascalCase、含底線的 CONSTANT_CASE，可帶呼叫的括號如 `teamMembers(today)`——在程式裡要找得到。比對對象是去掉註解的程式：`git grep -nw <名稱> -- ':!*.md'` 的命中全在註解裡，就算不存在，因為只剩舊註解提到的名稱正是漂移的結果。
   - 沒有底線的全大寫單字（`TODO`、`FORBIDDEN`）不算名稱，碰巧像 PascalCase 的檔名（`Dockerfile`、`AGENTS.md`）也不算：查它們只會誤報。
   - 別的系統、套件的名稱（cs-inbox 的 `checkClaimRelease`、HRM 的 `AccountLimit`）列成「外部名稱」並寫明出處，與第 4 項同一份清單：它們本來就不在這個 repo。
   - 外部物件上的成員（`GraphQLError.toJSON`、`.toJSON()`）不查：成員屬於別人的型別，這個 repo 的程式不必出現它。
4. **註解寫了檔名或已不存在的名稱**：範圍是版控裡每一種有註解語法的文字檔，不只主要語言——Dockerfile、yml、conf 的 `#`，SQL 的 `--`，Vue 的 `<!-- -->`。
   - 註解裡的程式檔名（`*.ts`、`*.vue`、`*.py`……，可帶目錄），列為容易漂移；工具認的固定檔名（`*.config.ts`、`codegen.ts`）搬不動，不算。
   - 註解裡的 camelCase 名稱用第 3 項的方法查存在。別的系統、套件的 API 名稱、別的 repo 的檔名、套件名與產品用語（`loadPolicy`、`postgres.js`、`iPhone`）不是漂移，列成「外部名稱」並寫明出處，給〈修法〉的允許清單當初稿。
   - 生成檔（工具產出的 migration SQL、codegen 的輸出）不列入這一項，裡面的漂移只在報告附註：它們不能手改，要改的是產生它們的來源。

全小寫的單字與 PascalCase 不在第 4 項查：前者與表名、欄名、設定鍵分不開，後者與產品名（PostgreSQL、GraphQL）分不開，誤報會淹掉真的漂移。

## 修法

報告照這個順序建議，前一步做完才有下一步：

1. **改寫成模組與函式名**：文件與註解寫「`tenant` 模組的 `ownedBy`」而不寫檔案路徑；檔案搬了、改名了，名稱還在，讀的人用 grep 找得到。路徑只留給讀者要照著動手的檔。
2. **用機械檢查擋回歸**，三道各擋一種漂移，寫進 repo 的 lint 與測試，CI 會跑到：
   - **lint 規則禁止註解寫檔名**：在專案用的 linter 寫自訂規則（ESLint 或 oxlint 的 JS plugin），走訪 `sourceCode.getAllComments()`，用正規式找程式檔名並回報；豁免工具設定檔。
   - **單元測試掃版控裡的 Markdown**：用 `git ls-files '*.md'` 列檔，免得掃到相依套件與 worktree；程式樹底下只准寫到模組資料夾，讀者要動手的檔列入例外清單；其餘路徑與相對連結要存在；反引號裡的識別字要在去掉註解的程式裡找得到。
   - **同一支測試查註解裡的 camelCase 名稱**：同樣比對去掉註解的程式；外部名稱放進一份寫明出處的允許清單，新增外部名稱時一併寫出處，審查的人才看得出它不是漂移。
3. 每道檢查附一句**反向驗證**：故意在文件寫回一個檔名、把一個函式改名只留舊註解，確認它會紅；沒紅過的檢查不算有在擋。

**取捨**寫進建議：全小寫單字與 PascalCase 不查（理由同〈檢測〉），這兩類的漂移仍要靠人；去掉註解需要語言的 parser 或轉譯器，沒有現成 API 時要自己寫能跳過字串與正規式的斷詞，並附測試。

**不建議的做法**，使用者提起時附理由：

- **TypeDoc 的 `{@link}` 驗證**：截至 2026-12 TypeDoc 不支援 TypeScript 7（[TypeStrong/typedoc#3098](https://github.com/TypeStrong/typedoc/issues/3098)），而且跨模組的連結仍要寫模組路徑（`tenant/access!ownedBy`），搬家時一樣要改。
- **「改程式就要改文件」的 PR 檢查**：多數改動不影響文件，每支 PR 都要解釋或豁免，很快被當成雜訊略過。

## 範例

nueip/esm PR #93（Bun + TypeScript，oxlint）是這套修法的完整實作，建議時引用給使用者參考，照目標 repo 的語言與工具改寫，不照抄：

| 檔 | 做什麼 |
| --- | --- |
| `backend/lint/file-paths.ts` | oxlint 規則 `esm/file-names-in-comments`：註解裡的 `.ts`、`.vue` 檔名，豁免 `*.config.ts` 與 `codegen.ts` |
| `backend/lint/plugin.ts`、`oxlint.config.ts` | 註冊 JS plugin 並把規則設為 error |
| `backend/tests/unit/doc-references.test.ts` | `doc-references` 測試：Markdown 的路徑只到模組資料夾、路徑與連結存在、識別字存在；註解的 camelCase 存在；外部名稱允許清單；用 Bun 的 transpiler 去掉註解、自寫斷詞取出註解內容 |
| `AGENTS.md`〈權威來源〉 | 一句規則：文件與註解寫模組與函式名，並指向上面兩道檢查 |

讀法：`gh pr diff 93 --repo nueip/esm`；沒有權限時只引用上表的做法。
