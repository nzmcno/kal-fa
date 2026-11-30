# Lightweight Workspace Editor — Product & Engineering Plan

**Status:** Proposed architecture, not implemented or benchmarked  
**Research date:** 30 November 2026  
**Working title:** FolioPath Editor (temporary; brand not cleared)  
**Audience:** Product owner, Codex and implementation engineers

## 1. Product vision

Build a fast, offline-first desktop workspace for reading, searching and editing files in local software repositories. Combine the lightweight feel of Notepad++, the navigation of Sublime Text, the search experience of IntelliJ and the useful subset of VS Code's workspace and Git UI. Do not build an IDE. The application must be valuable even with Git absent or no folder opened.

Primary workflows:

- Open a project, browse its tree, inspect and edit source files, configs, logs and documentation.
- Search file names, directory names, paths, file contents, Markdown headings and supported code declarations without opening files individually.
- Read a rendered README, AGENTS.md, architecture plan or technical document; switch between reading, source and split views instantly.
- Review changes made by a developer or external coding agent; navigate diffs, branches and separate Git worktrees without confusing their files.
- Make small changes with reliable saves, undo, search/replace and clear warnings when another process changes a file.

Target users: engineers, technical writers and people reviewing agent-generated code; users of low-spec machines. Local files are the source of truth. No signup or internet required. English-first UI with translation-ready strings. Desktop, not mobile or web.

### Non-goals (v1)

No language servers, IntelliSense, AI/chat agents, terminal emulator, debugger, compiler/test runner, extension marketplace, cloud sync, database browser, remote SSH workspace, semantic embeddings, collaboration, web server or required account. No project-wide refactoring or cross-file semantic resolution. No default background network access, telemetry, automatic Git fetch or package installation. Do not add features merely because competitors have them.

## 2. Competitor research and reuse decisions

| Product | Learn from | Gap / trade-off for this product |
|---|---|---|
| Notepad++ | Scintilla editing, folder workspace, find-in-files, keyboard commands | Windows-first; integrated modern Git/worktree and document reading not its core |
| Sublime Text | Goto Anything, multi-root projects, quick navigation, Git decorations | Proprietary; Markdown reading and first-class worktree workflow not core |
| IntelliJ | Search Everywhere, scoped navigation, symbols, result preview | Full IDE and semantic indices outside scope |
| VS Code | Explorer, tabs, multi-root, search panel, Git diff | Electron and wide feature/plugin surface |
| Zed | Native rendering, worktree picker, diff UX | GPU/platform requirements need checking; full editor/AI feature surface |
| Kate | Project tree, folder search, Git, preview | Larger KDE ecosystem; useful baseline for functional testing |
| Lite XL | C/Lua, minimal editor and extensibility | Integrated Git/worktree and Markdown polish requires work |
| CudaText | Lightweight cross-platform editor, project manager | Object Pascal ecosystem; evaluate modern interaction quality |
| Lapce | Rust/native editor architecture | IDE-oriented; do not import LSP machinery |
| OpenEdit | Rust, regex, Markdown split, familiar keybindings | Verify exact worktree coverage, maturity and licensing |
| OrPAD | Local workspace, structured files, Git badges, Markdown | Similar workflow; benchmark and inspect scope/licence before reuse |
| Kestrel | Workspace tabs, Markdown preview, diff/review workflow | Tauri and broader data tooling; closest product UX reference |

Research spike must install representative competitors (Notepad++, Sublime, Kate, Lite XL, Zed, VS Code and optionally close new entrants) where supported, record versions and common workload metrics. No claimed measured RAM/CPU figures until this is done. For each open-source reference read LICENSE at pinned commit, record dependencies and only reuse compatible code with notices. Do not copy proprietary code or branding.

**Build vs fork:** first evaluate a thin Lite XL prototype (MIT upstream) and a new wxWidgets shell; check accessibility, IME, Markdown preview, file safety, maintainability and native integration. Prefer a new shell if modifying the fork would require replacing fundamental components. Avoid forking a full IDE just to delete features. OrPAD/OpenEdit/Kestrel are evaluation targets, not automatic dependencies.

## 3. Technology decision (ADR-001, provisional)

Priority weights: RAM/CPU/low-spec suitability 35%, editing correctness 25%, cross-platform 20%, development and maintenance 15%, packaging/licensing 5%. Scores below are engineering judgments, not measurements. All candidates must be compared on the same fixture and release build.

| Architecture | Idle aggregate RAM planning band (MiB) | Pros | Risks | Fit |
|---|---:|---|---|---:|
| C++20 + wxWidgets + wxStyledTextCtrl/Scintilla | 25–70 | Native controls, mature editor, no browser, modest dependencies | C++ safety, platform differences, preview polish | 9.3/10 |
| C++20 + Qt Widgets + Scintilla/Lexilla | 35–100 | Mature UI, accessibility, rich layout, good tools | LGPL obligations, packaging, binding integration | 9.0/10 |
| C/Lua + Lite XL fork | 15–60 | Small existing core, fastest route to a light base if compatible | Custom UI, accessibility/IME, fork maintenance | 8.7/10 |
| Rust + GPUI / GPUI Component | 40–140 | Memory safety, native editor components, rope and incremental parsing | GPU/driver compatibility, evolving API, licensing audit | 8.3/10 |
| Rust + egui/iced/Slint | 35–120 | Rust safety, native build | Full-featured text editing, IME/accessibility and rendering work | 7.3/10 |
| Rust + Tauri + TypeScript + CodeMirror 6 | 80–220 | Fast development, mature web editor, system WebView | Aggregate WebView RAM, OS variation | 7.8/10 |
| Go + Wails + CodeMirror | 85–240 | Familiar Go/TS, quick implementation | WebView overhead; Go runtime and IPC | 7.2/10 |
| Electron + CodeMirror/Monaco | 180–450 | Mature web ecosystem | Bundled runtime, multi-process footprint | 5.5/10 |

Bands are deliberately broad, hypothetical steady-state planning estimates for a small idle workspace, not vendor figures or actual comparisons. GPU allocations and platform libraries may alter them substantially. No idle CPU estimate from toolkit alone is reliable. Ranking prioritizes the user's low-resource requirement over familiar TS/Go tooling.

### Proposed stack

- C++20 (RAII, standard library, `std::jthread`/`stop_token` for worker cancellation), CMake + Ninja, pinned dependency versions.
- wxWidgets native desktop widgets, wxStyledTextCtrl (Scintilla-based) for editing; verify bundled lexer support and versions; add Lexilla integration only if needed and compatible. Avoid duplicating text buffers or implementing caret/undo/IME from scratch.
- ripgrep (`rg`) as a bundled, pinned native subprocess for project content search and file enumeration. Use structured JSON output; no permanent search daemon. Platform process abstraction owns pipes, cancellation and timeouts.
- Custom in-memory path index, bounded fuzzy scoring; no DB needed for MVP. Add SQLite persistent cache only if benchmarks demonstrate a meaningful need. Never persist repository contents by default.
- cmark-gfm for Markdown parsing; renderer adapter. First prototype a native sanitized wxHtmlWindow or native rich text renderer for the required subset. Check headings, tables, selectable code blocks, images and scroll sync; wxHtmlWindow is not a modern browser. If it fails, prototype a lazy isolated system WebView for Markdown only as an explicit opt-in/feature gate, or implement missing native blocks; never load a browser at startup by default. Measure preview separately.
- System Git executable (user-configurable absolute path), machine-readable outputs, no shell. Git optional; basic editor/search continues without it. Bundle Git only if justified after platform and licensing review.
- Tree-sitter C API and pinned grammars for **optional** document/project declaration search. Do not use both Lexilla and Tree-sitter for highlighting in MVP; Scintilla owns highlighting. Tree-sitter runs lazily for supported languages with bounded caches, not an all-project parser at launch.
- Native file watching abstraction (wxFileSystemWatcher or OS adapters after testing); platform-specific safe file write adapter; JSON settings + recovery journal under OS app data directory. JSON parser library and unit test library must be justified and pinned.

**Fallback:** If native shell and preview fail acceptance gates, compare Qt Widgets + Scintilla. If C++ maintenance proves unmanageable, compare Rust GPUI only after GPU and accessibility checks, or Tauri + CodeMirror as delivery fallback with revised memory budget explicitly approved. Do not silently switch to Electron. Qt licensing (LGPL/GPL/commercial depending on module) needs compliance review; wxWidgets' exception and Scintilla's permissive license are attractive but still require third-party notices.

### Phase 0 architecture experiments

Build throwaway equivalent release prototypes on Windows x64, macOS ARM64/Intel and Linux x64 (actual Linux package baseline to be recorded). Each opens a 20k-path tree, 10 tabs, 1 MB code and GFM README, launches ripgrep, monitors idle CPU, performs external change detection and exposes a basic diff. Test CJK/Turkish/RTL input, keyboard-only navigation, high DPI, no accelerated graphics where possible, low-memory behavior. Choose actual stack via ADR; record failures. Desktop support means named OS versions and architecture targets, not literally every computer.

## 4. Product requirements and priorities

P0 = initial release must-have; P1 = v1 follow-up; P2 = optional only if validated.

| ID | Priority | Requirement |
|---|---|---|
| W01 | P0 | Open file, folder or drag/drop; multiple open workspace roots; recent projects; workspace switching |
| W02 | P0 | Lazy expandable folder tree, breadcrumbs, file type icons, Git/dirty state, sort and filter |
| W03 | P0 | Create file/folder, rename, copy path, reveal in system explorer, move to Trash where supported |
| W04 | P0 | Tabs, preview tab, pin, dirty indicator, recent files, restore session, split editing |
| E01 | P0 | Syntax highlighting, line numbers, indentation, bracket matching, folding, line wrapping, zoom |
| E02 | P0 | Undo/redo, copy/paste, select lines, indent/unindent, duplicate lines, comment toggle, go to line |
| E03 | P0 | UTF-8/BOM, LF/CRLF preservation, encoding and EOL status, safe save, external change detection |
| E04 | P0 | Multi-cursor/basic rectangular selection where editor widget supports it |
| E05 | P1 | Explicit legacy encodings, optional read-only large-file viewer with streaming offsets |
| M01 | P0 | Markdown read/source/split; headings, lists, tasks, tables, fenced code, links, local images |
| M02 | P0 | Outline navigation, copy code, zoom, current heading, relative document links |
| M03 | P1 | Source/preview scroll sync, Markdown heading search across workspace, search within rendered text |
| M04 | P2 | Mermaid/math via local lazy renderer, optional; not required to boot or read Markdown |
| S01 | P0 | Search Everywhere: file names, folders, relative paths, fuzzy search and instant open |
| S02 | P0 | Global content search with regex, case, whole word, filters, scopes, live results and cancellation |
| S03 | P0 | Find/replace in file or selection; project replace preview and explicit confirm |
| S04 | P0 | Navigate to match, surrounding context, grouping, result count/truncation, next/previous result |
| S05 | P1 | Markdown headings + code declaration symbols, exact/fuzzy, supported language indicator |
| S06 | P1 | Saved search presets, changed-files-only, worktree/all-open-roots search |
| G01 | P0 | Detect Git root, active branch, staged/unstaged/untracked/conflict markers |
| G02 | P0 | View staged/unstaged diff (unified; side-by-side for regular text), select changed file |
| G03 | P0 | List/switch branches safely, list/open/create/remove linked worktrees with safeguards |
| G04 | P1 | Stage/unstage file, commit, create branch, manual fetch/pull/push with confirmation and credential UX |
| G05 | P1 | File history/blame, compare refs, hunk navigation, changed-files review mode |
| G06 | P2 | Stage individual hunks, advanced comparison; no custom merge engine |
| P01 | P0 | Light/dark/system themes, keyboard shortcuts, settings, accessibility, HiDPI |
| P02 | P0 | No network by default, local logs without file contents, crash recovery, performance mode |
| P03 | P1 | Signed installers and manual update path; no auto-download by default |

Language set v1: plain text, Markdown, Go, Python, JavaScript/TypeScript/JSX/TSX (check lexer quality), HTML/CSS, JSON/JSONC, YAML, TOML, INI, SQL, Rust, C/C++, C#, Java, PHP, Bash/PowerShell, XML, Dockerfile, Makefile, diff, `.env`, `.gitignore`, logs. Resolve exact names/extensions/shebang conservatively; unknown file = plain text. No execution. Show binaries as metadata/read-only with optional bounded hex preview later. Lightweight image view for PNG/JPEG/SVG only after size/security limits; no PDF office editor.

## 5. UI/UX design

```text
┌─────────────────────────────────────────────────────────────────────────┐
│ Open Folder    Workspace: backend       Worktree: main   Search...     │
├─────────────────┬───────────────────────────────────────────────────────┤
│ EXPLORER  GIT   │ README.md    main.go    config.yaml ●                 │
│ ▼ backend       ├───────────────────────────────────────────────────────┤
│   ▼ src         │ README.md                   [Source | Split | Read]  │
│     main.go  M  │ # Project overview                                   │
│   ▸ docs        │                                                       │
│   README.md     │ Document content or code editor                       │
│   AGENTS.md     │                                                       │
│   config.yaml   │                                                       │
├─────────────────┴───────────────────────────────────────────────────────┤
│ SEARCH RESULTS (collapsible, lazy) | 24 matches / 7 files               │
├─────────────────────────────────────────────────────────────────────────┤
│ main | UTF-8 | LF | Go | Ln 28, Col 4 | 2 changed | Ready               │
└─────────────────────────────────────────────────────────────────────────┘
```

Default: one window, resizable left sidebar, tabs, center editor, status bar. Outline/right preview and bottom results are on demand, never permanent if hidden. Git panel contains Changes/Branches/Worktrees. Show branch and worktree label even when multiple roots are open. Use a single compact app command palette; no excessive animations, minimap off, icons not color-only. Keyboard focus must stay predictable; support screen readers, visible focus, font scaling, platform shortcuts and context menus. Restore layout without restoring every buffer into memory immediately. File tree rows virtualized or populated lazily; search result rows virtualized.

| Action | Windows/Linux | macOS |
|---|---|---|
| Search Everywhere | Double Shift (configurable), Ctrl+P for files | Double Shift, Cmd+P |
| Find in file | Ctrl+F | Cmd+F |
| Search in workspace | Ctrl+Shift+F | Cmd+Shift+F |
| Replace in file | Ctrl+H | Cmd+Option+F |
| Find folder | via Search Everywhere Folders tab | same |
| Go to symbol | Ctrl+Shift+O | Cmd+Shift+O |
| Go to line | Ctrl+G | Cmd+L (configurable) |
| Command palette | Ctrl+Shift+P | Cmd+Shift+P |
| Open folder | Ctrl+Shift+O alternative configurable (avoid symbol collision: use menu or Ctrl+K, Ctrl+O) | Cmd+K, Cmd+O |
| Save / Save all | Ctrl+S / Ctrl+K,S | Cmd+S / Cmd+Option+S |
| Markdown mode | Ctrl+Shift+M | Cmd+Shift+M |
| Switch workspace/worktree | palette action | palette action |

Resolve conflicts in keymap tests: use Ctrl+K, Ctrl+O as actual default folder shortcut, not Ctrl+Shift+O. Do not intercept OS-reserved shortcuts. Double Shift optional for accessibility/IME reasons.

## 6. Search design (core differentiator)

### Modes

- Files: filename, full path, partial/fuzzy, extension, recent and open files.
- Folders: name and relative path, expand tree and optionally set search scope.
- Text: literal by default, regex opt-in; context lines, match case, whole word, multiline (opt-in and bounded).
- Symbols: Markdown headings, declarations in supported files (function/class/interface/type/method, not semantic definitions or references).
- All: group results by type, with explicit scope and stable rank. No unbounded eager content scanning for every keystroke: debounce and cap the Text group; give user a dedicated text mode for comprehensive results.
- In-file: incremental highlight, selection only, count and replacement.

Optional quick syntax (document escape/quoting): `file:auth`, `dir:src`, `text:validateToken`, `symbol:PaymentService`, `ext:go`, `path:src/**`, `-path:**/vendor/**`, `main.go:42`. Natural path and Windows drive letters must not be mistaken for commands; add parser tests. UI filters are the canonical interface, syntax is shorthand.

### Path catalog

Initial incremental file enumeration via `rg --files --null` with explicit scope/config flags. Folder discovery also uses native directory enumeration so empty directories are visible/searchable; align ignore policy across modes and label differences. Respect `.gitignore`, `.ignore`, configured exclusion and hidden-file policy by default; `.git` and application recovery directories always excluded. User may toggle ignored/hidden files deliberately. Do not follow symlinks by default; do not traverse outside roots. Path identity = workspace root ID + relative path, with filesystem-aware case and canonicalization checks; do not blindly lowercase paths on Linux. Index stores paths, type, lightweight metadata only. No source text cache on disk. Rank exact basename > prefix > segment > subsequence, bonus recent/open, penalize long/deep paths; stable tie-break. Unicode normalization for scoring only, original names for filesystem access. Catalog published progressively; search works while indexing. Large repositories use bounded batches and top-K heap, not full sorting per keypress. Optional index cache after benchmark.

### Content search pipeline

```text
UI query -> validate + debounce -> generation ID / cancellation token
         -> root scope and filter resolver -> bounded worker pool
         -> rg process per root (limited concurrency), JSON output
         -> parse bytes / ranges -> merge dirty-buffer results
         -> deduplicate / limit -> batched UI results -> open at exact match
```

Example argv (not a shell string): `rg --json --no-config --color never --line-number --column --threads 2 --max-filesize 10M -F -e <query> -- .`. For regex omit `-F`; choose `--ignore-case`, `--word-regexp`, `--glob` options as needed before `--`. Set cwd to root and sanitize external rg config environment. Never concatenate user input into a shell; preserve query beginning with `-`. Read stderr separately; exit 0 matches, 1 none, 2 error; partial results visibly marked. Use binary/UTF encoding fallback only when explicitly requested. Search cancellation terminates subprocess including children where applicable, drains/closes pipes and rejects stale generation batches. Limit output line size, cap results (default 10k matches, 2k files; show partial flag), batch every ~30–60 ms, virtualize UI. Default 2 rg threads and max 2 concurrent roots subject to global worker budget; low-power mode 1. Stop on limits rather than silently accumulating. No continuous rescan when panel hidden.

Dirty documents: search authoritative open buffer snapshots rather than stale disk content. Suppress disk hits for dirty files; merge buffer matches using same search semantics (prototype matching engine, compare parity with rg; alternatively invoke rg stdin on snapshots in bounded jobs). If regex/encoding parity is unsupported, explicitly indicate it, do not silently give inconsistent results. Match ranges must map rg byte offsets to widget positions correctly; test Unicode combining characters, emoji, Turkish and CRLF. Result stores document revision or disk fingerprint; on click verify and relocate or mark stale. Scope = selection/current file/open files/current root/selected folder/all roots/changed files (P1). Search results show relative path + root label, line, snippet, highlight, truncation/errors. For Markdown rendered view, jump to source location reliably.

### Replace safety

Search and replace preview shows affected files, count and before/after diff. Never blindly run replace across repository. Capture file revision/hash, check again before writing, refuse symlink/out-of-scope/read-only or changed files, preserve encoding/newlines/permissions. Dirty open files updated as undoable edit transactions. Closed files use safe atomic saves and a bounded rollback journal for this operation; show partial success and conflict list; no promise of all-files atomic transaction. No silent partial edits. Multi-root operations explicit. Regex replacement semantics and capture group syntax documented and tested.

### Symbol indexing (P1)

Use Tree-sitter language queries for declarations only, lazy parse active documents and bounded background indexing on explicit Symbols search. Store symbol name, kind, path, range, parent, revision; discard ASTs from inactive files, cap memory. Cache invalidation per file fingerprint. Initial supported languages Go, JS/TS/TSX, Python, Rust, C/C++ and Markdown headings (cmark AST or tested heading parser). Unsupported languages remain searchable as text; show badge. No dependency resolution or project build. No claim of IntelliJ-level semantic resolution.

## 7. Document/editor and filesystem integrity

- One document identity shared by tabs/splits of same file; use Scintilla shared document APIs where supported, with RAII ownership. Separate view cursor/scroll state from document state. Do not create full copies per tab; only active/budgeted buffers loaded, never evict unsaved document. Bound undo memory, offer explicit large-file mode rather than silently discarding undo.
- Encoding detect BOM, strict UTF-8, binary heuristics; unknown encoding prompt/read-only, never substitute invalid bytes silently. Store original encoding and BOM; preserve exact LF/CRLF (including mixed EOL by default, explicit conversion). Show nonrepresentable character error. Save As supports explicit conversion.
- Save: capture expected on-disk version, write unique temp in same directory with appropriate access permissions, flush, use platform replace/rename API, verify, handle failure without losing original. Preserve metadata where supported; detect hardlinks/symlinks and warn or use explicit policy. Atomic replacement differs per filesystem and may break hardlinks; do not claim universal guarantee. Windows sharing violations and network drives must yield recoverable error. Avoid check-then-write races where platform primitives allow; no claim to prevent arbitrary hostile concurrent file writers. Unsaved recovery in local app-data, bounded and permission-protected, never placed in repo by default.
- External change: watcher + reconciliation on focus. Clean buffer reload preserving cursor; dirty buffer shows compare/reload/discard/keep/save-as choices. Never auto-overwrite dirty work. Detect deletes/renames; file replaced at same path; coalesce bursts and suppress own save events by fingerprint, not just time. Watch selected roots, not dependencies recursively without budget; fallback reconciliation when watcher limits/overflow hit.
- File operations: explicit path validation, avoid root removal, confirm destructive actions, platform Trash when possible; never use permanent deletion silently. Case-only rename, case-insensitive collisions, reserved names, non-UTF8 Unix paths, long Windows paths, UNC and permission errors covered by tests. Never traverse linked dirs by default. File types determined without executing content.
- Large files initial guardrails: >10 MiB disable expensive parsing/highlighting/preview or ask; >50 MiB default read-only warning, no full edit unless explicit support and benchmark; P1 streaming viewer for 100MB–1GB logs. Thresholds configurable within safe limits. Large lines and minified JSON require separate stress tests. Do not load entire project or all restored tabs.

## 8. Markdown rendering

Source/Read/Split modes. Remember per-document view preference. Parse on worker with 200–350 ms debounce and revision token. Render only current preview; release hidden renderers. Use cmark-gfm AST for headings, source positions, GFM tables/task lists/strikethrough and code block language mapping. Support selectable text, copy code, internal anchors and relative links, bounded local image loading. Render links/images only after resolving paths and checking authorized roots; external links user-click only with explicit system-browser handoff, no auto network. Disable raw HTML, JS, scripts, iframes, external image fetching, `javascript:`/`file:` URLs from untrusted content, custom protocol execution and native bridge. SVG rendering sanitized or disabled. Cap image dimensions/decoded bytes, parse input and rendered node count. Test Markdown with malicious HTML, huge tables and nested lists. Rich native renderer is an architecture spike, not an assumed CSS-capable browser. Mermaid and math not required for MVP; if enabled later use local assets, sandboxing and separate performance budget.

## 9. Git and worktree design

Git adapter uses explicit executable and argv, root-scoped `git -C <root> ...`. Do not run shell, auto-fetch, user hooks or custom diff tools merely by opening repo. Inspect Git trust/ownership errors; never globally set safe.directory or disable security. Respect explicit user Git configuration for mutation workflows; potentially executable hooks/filters/credential helpers require trusted repo and user consent; read-only commands disable external diff/textconv and fsmonitor where applicable. Git status itself can have config side effects, so gate repository access by workspace trust for untrusted roots; plain reading/search available independently. Use no optional locks for read-only status where appropriate. Read-only is default in untrusted workspaces; Git network and mutation actions are explicit. No storing passwords/tokens; use system Git credentials later.

Core commands (illustrative, all parsed defensively):

```text
git rev-parse --show-toplevel
git rev-parse --git-common-dir
git status --porcelain=v2 --branch -z
git worktree list --porcelain -z
git for-each-ref --format=... refs/heads refs/remotes
git --no-pager diff --no-ext-diff --no-textconv -- <path>
git --no-pager diff --cached --no-ext-diff --no-textconv -- <path>
git switch <validated-local-branch>
git worktree add <validated-new-path> <validated-local-branch>
git worktree add -b <validated-new-branch> <validated-new-path> <validated-base>
git worktree remove <validated-worktree-path>
```

Use `--` for pathspec separation when command supports it; use literal pathspec semantics for individual file operations; branch/ref arguments validated (`git check-ref-format` and existence checks) and reject leading options. Prefer NUL-delimited stable output; parse status rename entries, unmerged, detached/unborn, Unicode and paths with spaces/newlines. Diff exit codes handled per command, bounded output, binary and submodule summary. Detect `.git` as directory or gitfile; group common repository, retain distinct worktree root and working branch. Use actual Git root for file operations and status. Nested repositories/submodules have explicit scope; no accidental parent staging.

Data model: `RepositoryId` (canonical common git dir), `WorktreeId` (canonical worktree root), `WorkspaceId` (local session), `RootId`, `DocumentId`, `BranchRef`, `FileStatus`, `DiffSnapshot`. Never key file by repo-relative path alone; `main/src/a.go` and `feature/src/a.go` are separate docs. Branch switch changes current root contents; opening a linked worktree opens a different filesystem root, potentially new workspace tab/window. Keep active worktree visually obvious.

Worktree workflow: show path, branch, dirty/locked/prunable/detached state and missing location. Open existing worktree, optionally create for existing or new branch (suggest sibling directory, ask path), open in new workspace. Git may disallow a branch checked out elsewhere; offer to open existing worktree rather than forcing. Branch switch blocked with dirty editor buffers until saved/discarded/cancelled; show Git dirty changes, require clean worktree by default; never automatically stash/reset. Worktree removal explicit confirmation; refuse current/main, locked, dirty or open unsaved worktrees; no `--force` in MVP. Treat external Git checkout/rebase changes as filesystem updates; refresh state and warn. No automatic merge/rebase/cherry-pick. Git actions serialized per repo/common dir; status requests coalesced, trigger on relevant events/focus/manual refresh, not polling every second. Show busy/errors and allow cancellable reads; mutation interruption policy explicit.

P1 staging and commit: stage selected paths only, unstage with safe index operation, preview diff and commit scope, Git identity/signature errors surfaced; credentials through Git, manual fetch/pull/push only, no force push. Worktree trust and commands integration tests with temporary local repos, no internet.

## 10. Architecture and repository layout

Modular monolith, no microservices/server/IPC unless subprocess needed. UI main thread owns widgets. Services expose typed data, events and cancellable jobs; adapters isolate OS APIs. Core has no dependency on wx widgets except adapter layer. Bounded queue and worker count, weak/revision-safe callbacks, lifecycle-managed tasks. No callbacks into destroyed widgets. No blocking filesystem/Git/Markdown parsing on UI thread for nontrivial workloads. Immutable snapshots where cheap; avoid copying entire buffers per keystroke. Per-workspace cancellation when closed. Prioritize active editor over indexing.

```text
app/                   # entry point, bootstrap, composition root
src/
  ui/                  # main window, tabs, sidebar, status, palette
  editor/              # Scintilla adapter, docs, views, editing commands
  workspace/           # roots, session, catalog, file tree
  search/              # query, fuzzy ranking, rg parser, result merge
  markdown/            # cmark parser, render adapter, outline
  git/                 # git process, status, worktree, diff, trust
  fs/                  # paths, safe saves, encodings, watcher, recovery
  platform/            # subprocess, paths, trash, secure OS integration
  core/                # ids, errors, jobs, settings, resource budgets
resources/             # themes, icons, localisation
third_party/           # pinned dependencies/notices as needed
cmake/                 # presets/toolchains
benchmarks/            # fixtures, workload runner, reports
 tests/                # unit, integration, UI smoke, fixture repos
 docs/adr/             # decisions and spike reports
 docs/                 # architecture, user guides, threat model
 AGENTS.md              # implementation constraints
 CMakeLists.txt
 CMakePresets.json
 LICENSE
 THIRD_PARTY_NOTICES.md
```

Logical interface sketch (not final API):

```cpp
struct SearchRequest { Query query; Scope scope; Limits limits; Generation generation; };
struct SearchMatch { RootId root; Path relativePath; Range range; Revision revision; };
// SearchService::start(request, onBatch) -> cancellable JobHandle
// FileService::save(documentId, expectedRevision, snapshot) -> SaveResult
// GitService::status(worktreeId) -> asynchronous Result<StatusSnapshot>
// MarkdownService::render(documentId, revision) -> asynchronous Result<PreviewModel>
```

No global mutable singleton for document or workspace. Structured errors distinguish cancelled, not found, permission, conflict, unsupported encoding, missing dependency and process error. Persist settings version and migrations; never write to repo automatically. Suggested config keys: theme, editor font/size, tab width, word wrap, excluded globs, hidden/ignore toggles, search threads, result limits, preview limits, trusted roots, session restore, low-power mode. Store credentials nowhere. Avoid log content and absolute paths unless user opts in to diagnostics.

## 11. Performance budgets and methodology

The numbers below are proposed acceptance targets, not existing results. Validate in Phase 0; changes require an ADR with evidence. Baseline: 4-core/4-thread older x64 CPU, 4 GB RAM, SSD, default settings; representative macOS and Linux machines separately. Measure whole application process tree (including rg and preview renderer), not only main process. Report private working set/commit on Windows, physical footprint on macOS, PSS on Linux; RSS supplementary. Report units and sampling protocol; do not pretend metrics across OS are identical. CPU % defined as fraction of one logical core (100% = one fully busy core). Record GPU allocations separately where applicable.

| Workload | Target |
|---|---|
| Empty startup steady memory | <= 50 MiB |
| 20k indexed paths + 5 small tabs idle | <= 85 MiB |
| 20k paths + Markdown preview + 10 tabs | <= 120 MiB |
| Global search transient process-tree peak on fixture | <= 180 MiB |
| Idle CPU after settle | median <= 0.5% of one core, p95 <= 2% |
| Cold launch to interactive empty window | p95 <= 800 ms |
| Warm launch | p95 <= 350 ms |
| Open 100 KiB source after tree ready | p95 <= 100 ms |
| Fuzzy search first results from 20k catalog | p95 <= 50 ms after debounce |
| Global text search first batch, common query, warm 100 MB fixture | p95 <= 250 ms after debounce |
| Full literal scan 100 MB warm local fixture, rare query | p95 <= 2 s, record cold separately |
| UI typing / scrolling on normal files | p95 frame <= 16.7 ms at 60 Hz where measured |
| Search cancellation | p95 <= 200 ms to stop old process and results |
| Installer compressed (excluding externally installed Git) | target <= 35 MiB, platform-specific |

Memory targets may be challenging on certain platforms. Gate release on measured budget or document exception and get approval. Benchmark release builds, same machine/dataset, same open files; cold/warm label, 20+ runs for p95 where feasible; record OS, filesystem, hardware, tool version, antivirus, window size, plugins and flags. Compare VS Code clean profile and other editors with equivalent features; don't disable required competing features to bias results. Fixtures: 20k and 100k paths, ignored dependency tree, 100 MB searchable source, 1 MB/10 MB code, 100 MB log, giant single line, UTF-8 mixed languages, GFM doc, 10 tabs, 3 worktrees. Generate reproducible fixtures with seed, no customer data. Measure search results correctness as well as time. Track startup, time to first result, p95 typing, peak memory, idle CPU, file save latency, cancellation and 30-minute leak/handle trend. Power mode: fewer search threads, no animation, no automatic indexing beyond catalog; suspend hidden work. Resource limits configurable, no permanent daemon.

## 12. Test strategy, security and packaging

Unit: path normalization and collision behavior, ignore filtering, fuzzy ranking, query parser, rg JSON (base64 bytes, malformed/huge lines), byte offsets and Unicode, encodings/EOL, Git NUL parser, Markdown AST sanitization, revision/cancellation and state migration. Property/fuzz tests for external structured output and path inputs. Sanitizers in C++ CI (ASan/UBSan, TSan where practical), compiler warnings, static analysis. Use RAII, no unsafe raw owning pointers, minimize untrusted parsers and pin dependencies.

Integration: temp workspace create/edit/save/reopen, failed save preserving original, external update dirty/clean, replace preview and conflict skip, ignored directories, symlink loop, missing Git/rg, offline usage, repo branches/worktrees with same relative filenames, detached/unborn, conflict, rename, locked/dirty removal, no-force behavior, stale results, Git status bursts. Simulate disk full/read-only/permission/long path/watch overflow where feasible. Test Windows sharing/rename, macOS and Linux case/Unicode paths, IME/CJK/RTL and keyboard navigation. UI smoke: folder tree, open tab, search-to-line, Markdown mode, diff, worktree selection, session restart. Accessibility and high-DPI manual matrix. Never run untrusted project code or plugins. Threat model covers Markdown injection, malicious paths, shell injection, unsafe repo config, log leakage, symlinks, resource exhaustion and dependency supply chain.

Packaging: GitHub Actions OS matrix, pinned action refs and dependency checksums, release artefact hashes, SBOM/license notices. Windows installer + portable archive (x64 initially); macOS signed/notarized dmg or zip, ARM64 + Intel subject to supported toolchains; Linux x64 AppImage or distro package, test glibc/GTK baseline; Linux ARM64 later if feasible. No promise of Windows 7 or every distro; define supported OS versions in Phase 0. Signing certificates/account required for production trust; unsigned internal builds explicitly labelled. Manual updates first. Verify fresh offline install and uninstall, app-data retention option; `app <file|folder>` and `app path:line` CLI optional with shell integrations later. No external telemetry by default.

## 13. Implementation roadmap / issue backlog

Suggested effort: 7–12 developer-weeks for a focused native v1, assuming reuse of editor/search components, plus platform QA; not a delivery promise. Team familiarity and architecture spikes can change this materially. Sequence by dependencies and measurable deliverables.

| Phase | Work | Exit gate |
|---|---|---|
| 0 | Research, competitor benchmark, wx/Qt/Lite XL spikes, Markdown renderer, license and OS matrix | ADR signed off; release builds and benchmark evidence |
| 1 | CMake/CI, native shell, document model, file open/save, tabs, theme, safe path APIs | 3 OS smoke; encoding, save failure and recovery tests |
| 2 | Workspace roots, lazy explorer, file operations, session, watcher, path search | 20k-path fixture; responsive UI; no lost dirty changes |
| 3 | rg integration, scoped search/filters/cancel, dirty buffer merge, replace preview | Correctness fixtures, no orphan processes, search budget |
| 4 | GFM read/source/split, links/outline, native renderer hardening | README fixtures and security gates; preview budget |
| 5 | Git trust, status/diff, branch picker, worktree list/create/open/remove | Temp repo integration suite, no data loss or forced Git operations |
| 6 | Performance tuning, low-power mode, packaging, docs, release | OS support matrix and measured targets; signed production or labelled beta |
| 7 (P1) | Symbols, headings search, staging/commit, history, streaming logs, saved presets | Per-feature benchmarks; maintain P0 resource targets |

Initial tickets: WSE-001 benchmark fixtures; WSE-002 native shell spike; WSE-003 alternative/fork spike; WSE-004 preview spike; WSE-005 ADR and licenses; WSE-010 build matrix; WSE-011 process abstraction; WSE-012 document identity; WSE-013 encoding/save; WSE-014 recovery; WSE-020 explorer; WSE-021 watcher; WSE-022 catalog; WSE-023 fuzzy; WSE-030 rg process; WSE-031 search results; WSE-032 dirty overlay; WSE-033 safe replace; WSE-040 Markdown renderer; WSE-041 outline and links; WSE-050 Git trust/status; WSE-051 diff; WSE-052 branches; WSE-053 worktrees; WSE-060 performance gates; WSE-061 platform packaging; WSE-062 release checklist. Every ticket includes tests and acceptance criteria from corresponding sections, a bounded scope and benchmark impact where applicable.

### Release acceptance journeys

1. Open repository with 20k paths, quickly fuzzy-find a file, open at line, edit, save and restart; tree/tabs restore and no unexpected network.
2. Search literal/regex within selected folder, cancel by typing new query, jump to Turkish/emoji-containing match, see dirty-buffer hits, preview replace and skip an externally changed file.
3. Open AGENTS.md or README.md, read GFM table/code/task list, navigate heading and relative docs, switch to source, edit and preview; malicious HTML/link cannot execute or fetch.
4. Open two linked worktrees with same relative path and different text; inspect both diffs and branches, create clean worktree, block unsafe removal and branch switch with unsaved buffer.
5. Disconnect network, remove Git from PATH, continue file editing/search. Kill app with dirty document and recover. Test on low-spec baseline and all supported OS releases.

## 14. Risk register

| Risk | Mitigation / gate |
|---|---|
| Native Markdown preview too limited | Prototype GFM, selectable code, local images and outline before architecture lock; renderer adapter |
| C++ complexity / memory safety | RAII, sanitizers, small modules, mature editor reuse, review, alternative Rust spike |
| Cross-platform widget/IME/accessibility gaps | Real OS tests before commit, native UI smoke matrix |
| Search too slow / resource spikes | ripgrep, bounded queues, low thread count, lazy indexing, cancellation, benchmark gate |
| Git/path mistakes lose data | Root-aware IDs, no forced commands, explicit mutation, dirty-state checks, conflict/recovery tests |
| External agent changes files during review | Watch reconciliation, revision checks, stale results, no silent overwrite |
| Feature creep into IDE | P0 non-goals, performance budget, ADR for each new runtime/service |
| Distribution and licence problems | Audit exact pinned versions, notices, SBOM, signing and OS compatibility plan |
| Existing product too close | Competitor UX and fork evaluation; validate differentiator with user testing before broad build |

## 15. Naming options (not brand-cleared)

| Candidate | Concept | Priority |
|---|---|---|
| FolioPath | documents + navigation | working title only |
| RootGlide | effortless repository navigation | shortlist |
| LeafTrace | files and paths, finding content | shortlist |
| PathQuill | paths and editing | shortlist |
| BranchFolio | worktrees and documentation | shortlist |
| RepoGlide | repository navigation | shortlist |
| TextRill | flowing lightweight text | alternative |
| TraceNest | finding content within workspaces | alternative |
| FileGlint | fast file inspection | alternative |
| RootSift | searching a project root | alternative |
| FolioSift | docs + search | alternative |
| TreeQuill | explorer + text editing | alternative |

Preliminary searches for earlier candidates found existing uses of RepoLoom (repository security product), Pathfolio (multiple apps), Trevia (software companies), TextGrove (text tools), Folivex (other brands), and Branchleaf (existing web identity); exclude these as primary options. The new shortlist has not been cleared or comprehensively checked. Before branding: check exact and similar names in GitHub, GitLab, app stores, package managers (winget/Homebrew/Flathub), web, UK IPO/EUIPO/USPTO trademark registers and actual registrar/RDAP status for .com/.app/.dev. Search similar spellings/phonetics; document evidence and date. Do not treat missing search result as availability. Keep app ID configurable and avoid permanent domain assumptions. Suggested positioning: “Open. Search. Read. Edit.” or “Your projects, without the weight of an IDE.”

## 16. Instructions for Codex / AGENTS.md seed

Copy this document to `docs/PRODUCT_ENGINEERING_PLAN.md`. Create AGENTS.md with project principles below. Do not implement the entire roadmap in one run.

- Read this plan, inspect the repository and existing code first; do not overwrite unrelated changes.
- Start with Phase 0 only. Verify current official docs and exact licences, build tiny prototypes, compare alternatives on identical reproducible fixtures; produce `docs/adr/0001-desktop-stack.md` and `benchmarks/REPORT.md` with actual commands/results, hardware/OS and failed tests. Do not invent benchmark data. If platforms unavailable, mark untested, do not claim support.
- Make decisions based on measured evidence, with the user's low RAM/CPU requirement as primary. No Electron, LSP, cloud, AI integration or new permanent background service without explicit approval and ADR.
- For each phase write a small implementation plan, implement vertical slices, run build/unit/integration tests and relevant benchmarks, report changed files/commands/results and remaining risks. Avoid speculative abstraction and unneeded dependencies. Pin dependencies. Keep Git commands explicit, no shell interpolation, no force/reset, no automatic commit/push. Never edit files outside requested repository.
- Keep documentation in sync: product scope, architecture ADRs, threat model, supported platform matrix, performance reports and backlog. Record P0/P1/P2 status. Do not claim implemented/verified when only planned.
- If an acceptance gate fails, stop and explain evidence, propose alternatives; do not silently relax performance, data safety or scope constraints.

Initial prompt for Codex:

> Read docs/PRODUCT_ENGINEERING_PLAN.md and the current repository. Execute Phase 0 only. Compare wxWidgets + Scintilla, Qt Widgets + Scintilla, Lite XL reuse and, if practical, Rust GPUI and Tauri + CodeMirror using an identical small workload. Verify licensing and supported platforms from primary sources. Create reproducible benchmark fixtures and scripts, minimal prototypes outside production code, and write an ADR and measured report. Check native GFM preview feasibility and Git worktree correctness. If an OS or toolkit cannot be tested, explicitly mark it. Recommend one stack based on actual data. Do not implement production features, download unreviewed executables, or claim results you have not measured. Keep the scope limited to the plan.

## 17. Reference sources (research, not benchmark evidence)

- Notepad++ manual: https://npp-user-manual.org/docs/session/ and https://npp-user-manual.org/docs/searching/
- Sublime projects: https://www.sublimetext.com/docs/projects.html ; Git: https://www.sublimetext.com/docs/git_integration.html
- Kate: https://kate-editor.org/en-gb/ ; https://apps.kde.org/kate/
- Zed Git/worktrees: https://zed.dev/docs/git
- Lite XL: https://lite-xl.com/ ; https://github.com/lite-xl/lite-xl
- CudaText: https://cudatext.github.io/
- Close references: https://github.com/datlt/kestrel ; https://github.com/SillyToolValley/OrPAD ; https://github.com/KevinKickass/openedit
- wxWidgets native UI/editor: https://wxwidgets.org/docs/faq/general/ ; https://wxwidgets.org/about/ ; https://github.com/wxWidgets/wxWidgets
- Scintilla: https://www.scintilla.org/ScintillaDoc.html ; Lexilla: https://www.scintilla.org/Lexilla.html
- Qt licensing and platforms: https://doc.qt.io/qt-6/licensing.html ; https://doc.qt.io/qt-6/supported-platforms.html
- GPUI component: https://github.com/longbridge/gpui-component ; https://github.com/longbridge/gpui-kit (confirm current project structure and licences)
- Tauri: https://tauri.app/concept/architecture/ ; CodeMirror: https://codemirror.net/docs/guide/
- ripgrep: https://github.com/BurntSushi/ripgrep ; https://github.com/BurntSushi/ripgrep/blob/master/GUIDE.md
- cmark-gfm: https://github.com/github/cmark-gfm
- Tree-sitter: https://tree-sitter.github.io/tree-sitter/
- Git status: https://git-scm.com/docs/git-status ; worktree: https://git-scm.com/docs/git-worktree
- Name collisions found: https://repoloom.com/ ; https://www.pathfolioapp.com/ ; https://trevia.tech/ ; https://text-grove.oumashu.top/ ; https://folivexplaza.com/ ; https://www.branchleaf.life/

**Open decisions:** actual stack after benchmark, supported OS versions and architectures, native preview strategy, release licence and distribution/signing costs, final branding and domain. No implementation, installation, live performance benchmark or trademark/registrar clearance was performed for this document. All figures are targets or planning estimates.
