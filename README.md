# sase-nvim — Neovim Plugin for sase

## Overview

Neovim plugin for [sase](https://github.com/sase-org/sase) integration. Provides filetype detection and syntax
highlighting for project spec files, plus YAML language server schema configuration for sase config and macro files.

## Features

### Filetype Detection & Syntax Highlighting

Automatic detection and syntax highlighting for canonical project spec files
(`~/.sase/projects/<project>/<project>.sase`) with colors matching sase's TUI:

- Field labels (`NAME:`, `STATUS:`, `HOOKS:`, `RUNNING:`, `WORKSPACE_DIR:`, etc.)
- Status values with distinct colors (WIP, Draft, Ready, Mailed, Submitted, Reverted, Archived)
- Entry numbers, proposed entries, and sub-entries
- Inline process states (PASSED, FAILED, RUNNING, DEAD, KILLED, STARTING)
- Suffix badges with background colors for errors, running agents/processes, and other markers
- Timestamps, durations, URLs, file paths, and test targets
- Hook command prefixes, reviewer types, and draft markers

### `<C-t>` Completion Dispatcher (opt-in)

Insert-mode `<C-t>` asks the SASE macro LSP for completion when available, then falls back to the picker dispatcher
when the server command is unavailable or disabled:

| Cursor on…                                   | Opens…                                                   |
| -------------------------------------------- | -------------------------------------------------------- |
| `#token` / `#!token` (macro reference)     | LSP completion, or macro picker                        |
| `/skill` / `/partial` (slash skill)          | LSP completion, or skill-filtered picker                 |
| `%directive`                                 | LSP directive completion                                 |
| `+` / `+project` (project tag trigger)        | LSP project-tag completion, or project picker (`+sase`)  |
| `#gh:` / `#git:` (VCS ref root)              | LSP VCS ref completion for projects, PRs, and namespaces |
| `#gh:owner/` / `#gh(owner/` (VCS repo ref)   | LSP VCS repository completion                            |
| `@` / `@kind:query` (artifact reference)     | LSP fuzzy artifact-reference completion, server-ranked   |
| bare snippet trigger prefix (`foo`)          | LSP SASE snippet completion                              |
| inside `<placeholder>`                       | LSP document-local placeholder completion                |
| path-like token (`~/foo`, `./bar`, `a/b.c`…) | LSP file completion, or file picker                      |
| empty / no token                             | LSP recent-file completion, or recent files picker       |

The keymap is **opt-in** — add this to your config to enable it:

```lua
require("sase").setup({
  complete = {
    keymap = true,                 -- or keymap = "<C-t>"
    completion_backend = "auto",   -- "auto", "lsp", or "picker"
  },
  lsp = {
    enabled = true,
    cmd = nil, -- string/table override; otherwise SASE_MACRO_LSP_CMD, `sase lsp`, or `sase-macro-lsp`
    allow_all_markdown = false, -- set true to attach to every Markdown buffer
    native_completion = "auto", -- true, false, or "auto"
  },
})
```

`completion_backend = "auto"` is the default. It uses the LSP when `sase lsp --version` succeeds or `sase-macro-lsp`
is executable, and otherwise keeps the existing picker behavior. Set `completion_backend = "picker"` or
`lsp.enabled = false` to keep the picker-only path. `lsp.native_completion = "auto"` enables Neovim's native
`vim.lsp.completion` frontend unless `nvim-cmp` / `cmp_nvim_lsp` is detected. Set it to `false` when `nvim-cmp` should
own LSP completion and snippet expansion.

The macro picker uses `sase macro list` insertion metadata. Inline macros and embeddable workflows insert
as `#name`; standalone workflows insert as `#!name`. Typing `#!` before `<C-t>` filters the picker to standalone
workflows. Typing `/` or `/partial` before `<C-t>` filters the picker to entries where `sase macro list` reports
`is_skill = true`, and inserts the selected skill as `/name`. When `sase macro list` includes descriptions, fallback
picker rows show the macro description, local picker filtering matches macro and input descriptions, and Telescope
previews include described inputs above the existing content preview.

In the recent-files picker, `<C-l>` (or `<Enter>`) inserts the highlighted path and `<C-d>` removes the highlighted
entry from `~/.sase/file_reference_history.json` and refreshes the picker in place. Run `:SaseFileHistoryRefresh` to
drop the cached list so the next `<C-t>` re-fetches from `sase file-history list`.

In the fallback file-system picker, candidates come from `sase file list --path <cwd> --token <token>`. Selecting a file
inserts the full path; selecting a directory drills down and re-opens the picker rooted at the chosen directory.

### Macro Picker

Typing `#@` opens the macro picker in insert mode. Picker entries show the same reference text that will be inserted,
so standalone workflows appear as `#!sync` while inline-capable prompts and workflows appear as `#commit`. Closing the
picker without a selection restores the original single `#`.

### YAML Language Server Schemas

Automatically configures `yamlls` with schema associations for sase YAML files:

- **Config schema** — Applied to project `sase/sase.yml`, global `sase_*.yml`, and
  `src/sase/default_config.yml`
- **Macro workflow schema** — Applied to YAML files under canonical `sase/macros/`, plus the
  pre-rename `sase/xprompts/` layout, which stays associated as a retired alias

New project content belongs under `sase/sase.yml` and `sase/macros/`. The schema path
resolves via `sase path macros-schema`, falling back to `sase path xprompts-schema` on older
sase installs.

Schema paths are resolved asynchronously via `sase path` to avoid blocking Neovim startup.

### Macro LSP

The plugin can start the SASE macro language server for git commit, `sase`, `sase_prompt`, and prompt-oriented
Markdown buffers. Plain Markdown prose files are skipped by default. Markdown buffers are eligible when they are under
the canonical `sase/macros/` directory, under packaged `default_macros/`, or when their filename matches SASE prompt
editor temporary files such as `sase_ace_prompt_*.md` or `sase_prompt_*.md`. The pre-rename
`sase/xprompts/` and packaged `default_xprompts/` layouts stay eligible as retired aliases. LSP-backed completion is
the normal path after `setup()`:

```lua
require("sase").setup({
  complete = {
    keymap = true,
    completion_backend = "auto", -- default: uses LSP when available, picker otherwise
  },
  lsp = {
    enabled = true, -- default
    -- cmd = { "sase", "lsp" },
    -- allow_all_markdown = false, -- set true for all-Markdown attachment
    -- native_completion = "auto", -- true, false, or "auto"
  },
})
```

Command resolution prefers `lsp.cmd`, then `SASE_MACRO_LSP_CMD` (then the retired
`SASE_XPROMPT_LSP_CMD`), then a verified `sase lsp`, then `sase-macro-lsp` (then the retired
`sase-xprompt-lsp` binary).
Set `lsp.allow_all_markdown = true` only if you want every Markdown buffer to attach to the macro LSP. The LSP client
uses `.sase` or `.git` as the project root when available. The `#@` trigger and
`:SaseMacros` picker commands remain picker-based browse surfaces. They keep using `sase macro list`
(falling back to `sase xprompt list` on older sase installs) until the LSP
exposes a browse/catalog request, and file-history deletion keeps using `sase file-history delete`.

When the LSP is attached, normal Neovim go-to-definition works for disk-backed macro references. Use your existing LSP
mapping, such as `gd`, or call `vim.lsp.buf.definition()` on `#foo`, `#!workflow`, namespaced references like
`#gh__review`, or slash skills like `/sase_plan`. The plugin does not parse source paths in Lua; it relies on the
server's standard `textDocument/definition` response.

The LSP client advertises snippet-capable completion, using `cmp_nvim_lsp.default_capabilities()` when available and a
snippet-capable fallback otherwise. Bare SASE snippet trigger prefixes can complete to `CompletionItemKind.Snippet`
items supplied by the server, including braced `${1:default}` placeholders unescaped in `textEdit.newText` and suffix
triggers such as `--` → `—`. Snippets come from the same Snipstop registry as the prompt widget in sase's TUI
(`~/.config/snipstop/snippets.yml` plus `scopes.sase` and an opt-in project `.snipstop.yml`), overlaid on read-only
macros marked with `snippet: true` or `snippet: <trigger>`. The Lua plugin does not shell
out to load that registry.

#### Model shortcuts

The server advertises `*` as a completion trigger character. `*alias` completion lists model alias rows and rewrites the
token to `%m:@alias`; `**model` completion lists concrete model rows and rewrites the token to `%m:model`. Native
`vim.lsp.completion` and `nvim-cmp` both receive the same `filterText`, `labelDetails`, and `textEdit` fields from the
server, so the plugin does not carry a Lua-side model parser.

#### Argument colon conversion

When the attached SASE server supports `textDocument/onTypeFormatting`, this plugin enables Neovim's native
`vim.lsp.on_type_formatting` for that client only. Typing `(` immediately after an argument-opening colon removes the
colon for macro/workflow references and supported directives such as `%q:`, `%w:`, and `%m:`. With an editor pairing
plugin enabled, `%q:` becomes `%q()` with the cursor between the parentheses; without pairing, Neovim inserts the typed
`(` and the LSP deletes only the colon.

The same on-type path handles double-colon text shorthand. Typing `(` after `::` and any ASCII spaces inserts a full
argument pair before the delimiter and keeps the authored text block delimiter after it: `#review:: body` becomes
`#review():: body`, with the insert cursor inside `()`. Existing body text and spacing are preserved, and an adjacent
editor-generated `)` is reused rather than duplicated.

This feature requires a Neovim runtime that provides `vim.lsp.on_type_formatting.enable()` and a SASE LSP new enough to
advertise `documentOnTypeFormattingProvider`. Older clients still attach and keep completion, definition, diagnostics,
and highlighting, but they will not perform this typing-time conversion.

#### Placeholder completion

Typing `<` inside a prompt offers placeholder texts already used elsewhere in the current buffer. Continue typing to
filter them case-insensitively, then accept a row to replace the current inner text and finish the closing `>`. The menu
stays quiet when the buffer has no reusable placeholders.

The server advertises `<` as a completion trigger, so native `vim.lsp.completion` and `nvim-cmp` open the menu without
extra Lua configuration. A SASE snippet whose first tabstop is immediately inside `<>` also asks the editor to trigger
completion after expansion; for example, accepting a `cbi` snippet such as `` `<$1>`$0 `` moves directly into the
placeholder menu while preserving later snippet tabstops. Use the configured `<C-t>` dispatcher to request the same
completion manually.

The server also advertises `+` as a completion trigger character. Typing `+` at the start of a line, at end of buffer,
or after whitespace, `{`, or `|` opens a menu of active projects; typing `+sa` filters by project name. Accepting a
project row replaces the typed `+query` token in place with the project tag (e.g. `+sase `, or `#gh:<name> ` when the
name cannot be written as a tag); accepting a PR row inserts its `#` spelling instead. Accepting also removes every
other workspace target from the same prompt segment, so picking a project always leaves exactly one. This is served
entirely by the LSP — native `vim.lsp.completion` inherits the `+` trigger and applies the replacement plus the
removal as `additionalTextEdits` edits, and `nvim-cmp` picks it up the same way through
`cmp_nvim_lsp.default_capabilities()`. No extra Lua configuration is required. Pressing `<C-t>` on a `+query` asks the
LSP for the same completion first; when the server is unavailable — or native completion is disabled, as with an
`nvim-cmp` setup — it falls back to a project picker built from `sase project list --json` that inserts the chosen
`+name` (with a trailing space) in place of the query. Unlike LSP accept, the picker replaces only the `+query`
token: every other workspace target in the prompt stays. When `sase project list --json` fails, prints nothing, or
prints invalid JSON, the picker warns and cancels instead of opening. The completion catalog is materialized by
`sase` at LSP launch and re-read per
request, so newly created or archived projects appear after the catalog is rewritten.

Root ref completion is available inside registered VCS workflow refs before the namespace slash. Typing `:` or `(` after
a workflow tag, such as `#gh:` or `#git(`, opens project and PR-sized Patch rows for that provider. Providers can
also add local namespace rows; accepting a namespace inserts a trailing slash such as `#gh:sase-org/` and asks the
editor to trigger completion again so repository completion can take over. Accepting a project or Patch completes
the current ref token, for example `#gh:sase ` or `#gh(sase)`.

Repository-name completion is available inside registered VCS workflow refs after the namespace slash. Typing a ref such
as `#gh:bbugyi200/` or `#gh(bbugyi200/` asks the owning workspace provider for repositories in that namespace. Accepting
a row replaces only the ref value, preserving the workflow prefix and HITL suffix; colon refs receive a trailing space
(`#gh:bbugyi200/sase `), while parenthesized refs receive a closing parenthesis (`#gh(bbugyi200/sase)`).

Artifact-reference completion is available on `@` tokens, which the server also advertises as a trigger character. A bare
`@` lists artifact kinds such as `@plans:` plus local paths such as `@src/`; after `@kind:` it lists that kind's
payloads. Matching is **fuzzy and ranked server-side**, so any memorable fragment of a payload's path or title finds it —
`@research:site` completes `@research:202607/sase_sites_hub_and_pages/sase_sites_hub_and_pages.md`. No Lua configuration
is needed, but the ranking depends on two things the server sets deliberately: every item's `filterText` is the reference
text **as typed** rather than the inserted reference, so Neovim's prefix filter keeps the fuzzy rows, and the response is
an incomplete list, so Neovim re-requests per keystroke and leaves the server's `sortText` order alone instead of
re-sorting. Because editors cannot highlight inside a completion label, the matched characters are bolded in each item's
markdown `documentation` preview, with the document title on a second line.

Manual smoke check (snippets):

1. Seed an isolated Snipstop config (`SNIPSTOP_CONFIG=<tmp>/snippets.yml`, YAML 1.2 `version: 1`, `snippets:` plus `scopes: { sase: ... }`) with word, `${1:default}`, and `--` suffix triggers, plus a macro with `snippet: true`.
2. Open an eligible Markdown or SASE prompt buffer under that project and type the snippet trigger prefix.
3. Invoke LSP completion, accept the snippet item, and verify Neovim expands the `$1`/`$0` tabstops (braced `${1:default}` keeps its default text, `--` completes to `—`).

Manual smoke check (model shortcuts):

1. Open an eligible prompt buffer and type `*la`; verify model alias rows such as `@large` appear and accepting one
   through native completion inserts `%m:@large`.
2. Type `**`; verify concrete model rows appear in server order, aliases stay out of the menu, and accepting a filtered
   row such as `**gpt` inserts `%m:<model>`.
3. Type a provider-qualified query such as `**codex/g`; verify rows are scoped to that provider.
4. While the native menu is open, type `*`, then another `*`, then backspace; verify completion switches from aliases to
   concrete models and back to aliases. Also invoke manual completion on an existing `**` query.

The headless equivalent of this check lives in `tests/lsp_model_shortcut_smoke.lua`.

Manual smoke check (placeholder completion):

1. Open an eligible prompt buffer and enter a reusable placeholder, such as `Review <the plan> first.`
2. On another line, type `<`; verify `the plan` appears. Continue with `<the p` to verify prefix filtering.
3. Accept the row and verify the text becomes `<the plan>` with the cursor after `>`. Press `<C-t>` inside another
   placeholder to verify the manual trigger path.
4. If a snippet such as `` cbi: '`<$1>`$0' `` is configured, accept `cbi` and verify the placeholder menu opens at
   `$1` while normal snippet tabstop navigation remains available.

The headless equivalent of this check lives in `tests/lsp_placeholder_smoke.lua`.

Manual smoke check (`+` VCS project completion):

1. From an active SASE project, open an eligible buffer (e.g. `sase_prompt_*.md`) under a `.sase`/`.git` root.
2. Type a prompt followed by `+` (for example `Describe this repo. +`); the project menu opens. Filter with `+sa`.
3. Accept a project and verify the prompt becomes `Describe this repo. +<project>` with any prior VCS tag removed.
4. With the LSP disabled (`lsp.enabled = false`, `completion_backend = "picker"`), press `<C-t>` on `+sa` and verify
   the project picker offers matching `+name` rows and inserts the chosen tag with a trailing space, leaving any
   other workspace target in the prompt alone.

The headless equivalent of this check lives in `tests/lsp_vcs_project_smoke.lua`; the picker fallback checks live in
`tests/project_tag_picker.lua`.

Manual smoke check (`#gh:` VCS ref-root completion):

1. From an active SASE project with the relevant workspace-provider plugin installed, open an eligible prompt buffer.
2. Type a registered workflow ref root, such as `#gh:` or `#git:`, and verify projects and active PR-sized Patches
   appear. For GitHub, namespace rows such as `sase-org/` may also appear.
3. Accept a project and verify the ref becomes `#gh:sase ` or `#gh(sase)`. Accept a namespace and verify it becomes
   `#gh:sase-org/` without closing the prompt token, ready for repository completion.

The headless equivalent of this check lives in `tests/lsp_vcs_ref_smoke.lua`.

Manual smoke check (`#gh:owner/` VCS repository completion):

1. From an active SASE project with the relevant workspace-provider plugin installed, open an eligible prompt buffer.
2. Type a registered workflow ref and namespace slash, such as `#gh:bbugyi200/`; filter by continuing the repository
   name.
3. Accept a repository and verify only the ref value changes, such as `#gh:bbugyi200/sase ` or `#gh(bbugyi200/sase)`.

The headless equivalent of this check lives in `tests/lsp_vcs_repo_smoke.lua`.

Manual smoke check (`@` artifact-reference completion):

1. From an active SASE project with a document sidecar, open an eligible prompt buffer.
2. Type `@` and verify artifact-kind rows appear; continue with a fuzzy fragment such as `@rsch` and verify `@research:`
   is still offered.
3. Accept the kind, then type a fragment of a document's path or name, such as `@research:site`. Verify the full nested
   reference appears, that the preview window bolds the matched characters, and that accepting it inserts the whole
   `@research:<path>` reference.

The headless equivalent of this check lives in `tests/lsp_artifact_ref_smoke.lua`.

#### Macro argument semantic highlighting

The macro LSP emits keyword-argument structure with standard semantic token types: keys use `parameter`, delimiters
and `=` use `operator`, ordinary and quoted values use `string`, numeric values use `number`, and boolean-like values use
`keyword`. Most of those stay entirely colorscheme-owned. On Neovim's plain defaults, argument keys and punctuation are
hard to tell apart, so `sase-nvim` adds two opt-out overlay groups:

| Highlight group            | Applied to                         | Default link |
| -------------------------- | ---------------------------------- | ------------ |
| `SaseMacroArgKey`        | SASE macro argument `parameter` tokens | `Identifier` |
| `SaseMacroArgOperator`   | SASE macro argument `operator` tokens  | `Comment`    |

Override either group in your colorscheme or after setup:

```lua
vim.api.nvim_set_hl(0, "SaseMacroArgKey", { link = "Identifier" })
vim.api.nvim_set_hl(0, "SaseMacroArgOperator", { link = "Delimiter" })
```

The feature is enabled by default after `setup()` when Neovim exposes `LspTokenUpdate` and
`vim.lsp.semantic_tokens.highlight_token`:

```lua
require("sase").setup({
  macro_highlight = {
    enabled = true, -- default
  },
})
```

The retired `xprompt_highlight` setup key still maps to `macro_highlight` with a
one-time deprecation warning; the same holds for `xprompt_spacer` → `macro_spacer`.

The headless smoke check for the LSP payload lives in `tests/lsp_argument_semantic_smoke.lua`; the Neovim overlay checks
live in `tests/macro_semantic_highlight.lua`.

#### Project tag highlighting

The macro LSP emits each project tag (`+sase`) as two `saseProjectTag` semantic tokens — the `+` sigil plus the name —
with an `accentN` modifier resolved from the Python-owned 18-color accent palette, `unknown` for unresolvable tags, and
`disabled` for disabled tags and resolved tags without a VCS provider. `sase-nvim` maps those tokens onto highlight
groups built from the palette the server publishes in its initialize result, so tags render in the same accent as the
TUI project chip: the `+` sigil in the dim accent, the name in the bold accent.

| Highlight group              | Applied to                              | Default                                       |
| ---------------------------- | --------------------------------------- | --------------------------------------------- |
| `SaseProjectTagAccent0…17`    | Tag names resolving to accent `N`       | bold, `fg` from the server palette            |
| `SaseProjectTagSigil0…17`     | `+` sigils resolving to accent `N`      | `fg` from the server palette (not bold)       |
| `SaseProjectTagUnknown`       | Unknown or ambiguous tags               | theme warning color with an underline         |
| `SaseProjectTagDisabled`      | Disabled, provider-less, or accent-less tags (`+home`) | `Comment`                        |

Override any group in your colorscheme or after setup:

```lua
vim.api.nvim_set_hl(0, "SaseProjectTagAccent3", { fg = "#B46817", bold = true })
```

Server palette refreshes never clobber those overrides: groups you customized keep their colors while the rest track
the published palette (and re-apply on `ColorScheme`).

The feature is enabled by default after `setup()` when Neovim exposes `LspTokenUpdate` and
`vim.lsp.semantic_tokens.highlight_token`:

```lua
require("sase").setup({
  project_tag_highlight = {
    enabled = true, -- default
  },
})
```

Manual smoke check (project tag highlighting):

1. From an active SASE project, open an eligible prompt buffer and type a known tag such as `+sase`.
2. Verify the name renders bold in the project's accent color and the `+` sigil renders in the same accent without
   bold, matching the TUI chip.
3. Type an unknown tag such as `+nope` and verify it renders in the warning color with an underline.

The headless equivalent of this check lives in `tests/lsp_project_tag_highlight_smoke.lua`; the Neovim overlay checks
(including the `+` token recognition used by `<C-t>`) live in `tests/project_tag_highlight.lua` and
`tests/project_tag_token.lua`.

#### Glossary term underline

The macro LSP emits project glossary phrases as standard `type` semantic tokens. Neovim keeps coloring those tokens
through your semantic-token theme, and `sase-nvim` adds the followable-term affordance with one extra highlight group.
Argument semantic tokens use other standard token types, so the glossary underline is applied only to unmodified SASE
`type` tokens:

| Highlight group    | Applied to                          | Default                                   |
| ------------------ | ----------------------------------- | ----------------------------------------- |
| `SaseGlossaryTerm` | SASE glossary phrase `type` tokens | underline only; color left to colorscheme |

Override the underline in your colorscheme or after setup:

```lua
vim.api.nvim_set_hl(0, "SaseGlossaryTerm", { underline = false, undercurl = true })
```

The feature is enabled by default after `setup()` when Neovim exposes `LspTokenUpdate` and
`vim.lsp.semantic_tokens.highlight_token`:

```lua
require("sase").setup({
  glossary_highlight = {
    enabled = true, -- default
  },
})
```

Manual smoke check (glossary underline):

1. From a SASE project with a `memory.glossary` entry in `sase/sase.yml`, open an eligible prompt buffer.
2. Enter a known glossary phrase and wait for the `sase-macro-lsp` client to attach.
3. Verify the phrase is underlined and still uses the colorscheme's semantic-token color.
4. Override `SaseGlossaryTerm` in the colorscheme and verify the override wins after a `:colorscheme` reload.

The headless equivalent of this check lives in `tests/glossary_highlight.lua`.

For troubleshooting, check Neovim's LSP log (`:lua print(vim.lsp.get_log_path())`) and verify the server command with
`sase lsp --version` or `sase-macro-lsp --version` (`sase-xprompt-lsp --version` on installs
that predate the rename).

### Alt Brace Syntax (`%{...}`)

The plugin highlights and helps edit the `%{A | B}` alt fan-out shorthand (sase's preferred spelling for `%alt(A, B)`)
in the same prompt-oriented buffers the LSP attaches to: `gitcommit`, `sase`, `sase_prompt`, and eligible `markdown`
buffers (under canonical `sase/macros/`, packaged `default_macros/`, or matching SASE prompt temp files), honoring
`allow_all_markdown`. Both features are on by default after `setup()` and
inherit the LSP filetype and `allow_all_markdown` settings.

**Highlighting** comes from the macro LSP: the server scans each prompt for alternations and this plugin overlays its
own highlight groups on the server's semantic tokens, so delimiters read differently from branch separators. There is
no Lua copy of the alternation grammar — `%{` opens anywhere outside literal zones, including mid-word
(`foo%{bar | baz}qux`) — while the legacy `%(`/`%alt(` forms still need a directive-valid position. Highlighting
requires a Neovim with `LspTokenUpdate` support; without it the groups below stay defined but nothing is colored:

| Highlight group     | Spans                            | Default link |
| ------------------- | -------------------------------- | ------------ |
| `SaseAltDelimiter`  | `%{` openers and `}` closers     | `Delimiter`  |
| `SaseAltSeparator`  | top-level `\|` branch separators | `Operator`   |
| `SaseAltBranchName` | `name=` named-branch prefixes    | `Identifier` |
| `SaseAltError`      | unmatched `%{` openers           | `Error`      |

Override the look by linking or defining those groups in your colorscheme (e.g.
`vim.api.nvim_set_hl(0, "SaseAltDelimiter", { link = "Special" })`).

**Editing** mirrors the prompt input in sase's TUI for `%{...}` shorthand spacing:

- Typing `{` immediately after any `%` inserts two spaces after the opening brace and parks the cursor
  after the first space, including mid-word (`foo%` + `{` becomes `foo%{  `). Openers inside inline code are ignored.
  The plugin does not insert the closing `}`; use your normal editor auto-pair plugin for brace
  pairing. Padding fires at end of line, before whitespace, before a bracket closer (`)`, `]`, `}`, `>`), and before
  trailing punctuation (`.`, `,`, `;`, `:`, `!`, `?`); it remains suppressed before word characters and other
  token-opening characters.
- Typing `|` inside a live `%{...}` span inserts a padded ` | ` separator, keeps the cursor before the closing `}`, and
  normalizes comma spacing in the current branch — for example, typing `|` after `%{foo ,bar, and baz` yields
  `%{foo, bar, and baz | }`. When alternations nest, the innermost enclosing span wins; an unclosed span never reaches
  past its own line.

The plugin does not perform paired deletion for an empty `%{}`. The `#@` macro picker trigger and ordinary `{` / `|`
typing outside a `%{...}` context are unaffected.

Configure or disable either feature through `setup()`:

```lua
require("sase").setup({
  alt_highlight = {
    enabled = true,             -- default
    -- allow_all_markdown / filetypes are accepted for backward compatibility
    -- but no longer gate anything: the server owns buffer eligibility.
    -- debounce_ms / max_lines / max_bytes are likewise accepted and ignored.
  },
  alt_editing = {
    enabled = true,             -- default
    allow_all_markdown = false, -- inherits from lsp.allow_all_markdown by default
    -- filetypes = { ... },     -- inherits from lsp.filetypes
  },
})
```

The legacy `%(A, B)` shorthand still launches correctly, but new prompts should prefer `%{A | B}`; separator editing
covers only the brace form, and highlighting follows the server grammar for both.

## Requirements

- Neovim >= 0.8
- `sase` on `PATH` for picker fallback, file-history deletion, schema discovery, and the default LSP wrapper — install
  it with `uv tool install sase` (see the [SASE install guide](https://github.com/sase-org/sase/blob/master/INSTALL.md))
- `sase lsp` support or a standalone `sase-macro-lsp` binary for LSP-backed completion
- Optional: Neovim with `vim.lsp.on_type_formatting.enable()` plus an editor pairing plugin for the `%q:` → `%q()`
  typing shortcut. Without pairing, the LSP still deletes only the colon.
- Optional: `nvim-telescope/telescope.nvim` for the richer picker UI. Without Telescope, pickers fall back to
  `vim.ui.select`.
- Optional: `yamlls` / `yaml-language-server` if you want automatic sase YAML schema associations.

## Installation

### lazy.nvim

```lua
-- Remote
{ "sase-org/sase-nvim" }

-- Local
{
  name = "sase-nvim",
  dir = "~/projects/github/sase-org/sase-nvim",
}
```

### packer.nvim

```lua
use "sase-org/sase-nvim"
```

### vim-plug

```vim
Plug 'sase-org/sase-nvim'
```

## Setup

Most plugin files load automatically when Neovim starts:

- `.sase` filetype detection and syntax highlighting
- `#@` insert-mode macro picker trigger
- `:SaseMacros`, `:SaseMacrosRefresh`, and `:SaseFileHistoryRefresh`
- YAML schema registration for `yamlls`

The `<C-t>` completion dispatcher is opt-in:

```lua
require("sase").setup({
  complete = {
    keymap = true, -- binds <C-t>
  },
})
```

To use a different insert-mode mapping:

```lua
require("sase").setup({
  complete = {
    keymap = "<C-x><C-s>",
  },
})
```

To force the picker-only fallback:

```lua
require("sase").setup({
  complete = {
    keymap = true,
    completion_backend = "picker",
  },
  lsp = {
    enabled = false,
  },
})
```

The old `completion_backend` value `"legacy"` is accepted as a compatibility alias for `"picker"`; new configs should
use `"picker"`.

## Commands

| Command                   | Description                                      |
| ------------------------- | ------------------------------------------------ |
| `:SaseMacros`           | Open the macro picker manually                 |
| `:SaseMacrosRefresh`    | Refresh the cached `sase macro list` results   |
| `:SaseFileHistoryRefresh` | Refresh the cached `sase file-history list` data |

`:SaseXPrompts` and `:SaseXPromptsRefresh` remain as deprecated aliases that warn once
per name (see [Migrating from xprompts](#migrating-from-xprompts)).

## Migrating from xprompts

SASE renamed reusable prompt definitions from **xprompts** to **macros**. Update your
config to the new spellings; the old ones keep working with a one-time deprecation
warning:

| Old                                | New                                  |
| ---------------------------------- | ------------------------------------ |
| `require("sase.xprompt")`          | `require("sase.macro")`              |
| `require("sase.complete.xprompt")` | `require("sase.complete.macro")`     |
| `require("sase.xprompt_semantic_highlight")` | `require("sase.macro_semantic_highlight")` |
| `require("sase.xprompt_spacer")`   | `require("sase.macro_spacer")`       |
| `xprompt_highlight = {...}` setup key | `macro_highlight = {...}`         |
| `xprompt_spacer = {...}` setup key | `macro_spacer = {...}`               |
| `:SaseXPrompts` / `:SaseXPromptsRefresh` | `:SaseMacros` / `:SaseMacrosRefresh` |
| Telescope `sase.xprompts` picker   | Telescope `sase.macros` picker       |
| `SaseXpromptArgKey` / `SaseXpromptArgOperator` highlight groups | `SaseMacroArgKey` / `SaseMacroArgOperator` |
| `SASE_XPROMPT_LSP_CMD` env var     | `SASE_MACRO_LSP_CMD`                 |
| `sase-xprompt-lsp` binary          | `sase-macro-lsp` (via `sase lsp`)    |
| `sase/xprompts/` definition dirs   | `sase/macros/`                       |

Supplying both the old and new spelling of a setup key is an error. An override of
either the new or the legacy highlight-group name takes effect; when both are
customized, the new name wins.

## Project Structure

```
├── ftdetect/
│   └── sase_project_spec.lua    # Filetype detection for .sase files under .sase/projects/
├── lua/
│   ├── sase/
│   │   ├── init.lua               # require("sase").setup entry point
│   │   ├── lsp.lua                # macro LSP client setup
│   │   ├── glossary_highlight.lua # glossary semantic-token underline
│   │   ├── macro.lua              # #@ macro picker core
│   │   ├── macro_semantic_highlight.lua # macro argument token overlay
│   │   ├── macro_spacer.lua       # optional-only macro `:` spacer rewrite
│   │   └── complete/
│   │       ├── _picker.lua      # shared insertion and insert-mode restore helpers
│   │       ├── _token.lua       # picker fallback token classification
│   │       ├── file.lua         # fallback file-system picker
│   │       ├── file_history.lua # fallback recent-file picker
│   │       ├── project_tag.lua  # fallback project-tag picker (`sase project list`)
│   │       └── macro.lua      # fallback macro picker wrapper
│   └── telescope/
│       └── _extensions/sase.lua # Telescope pickers for macros, files, and recent files
├── plugin/
│   ├── sase_complete.lua        # completion cache command registration
│   ├── sase_macro.lua         # #@ trigger and macro commands
│   └── sase_yamlls.lua          # YAML language server schema configuration
└── syntax/
    └── sase_project_spec.vim    # Syntax highlighting rules
```

## License

MIT
