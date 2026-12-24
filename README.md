# @inixiative/gloss

> One of the [inixiative](https://www.inixiative.com) building blocks. Stop rediscovering what you need to build. See [all the projects](https://github.com/inixiative).

**Comment-free TypeScript source with mirrored per-file markdown margins: AST-bound daggers, mechanical comment harvesting, bidirectional CI checks and repair, git-derived staleness, and harness-neutral agent context hooks.**

Inline comments inflate every file read and rot without telling you when the code changed underneath them. Separate documentation files drift silently as soon as a symbol is renamed or a file moves. `@inixiative/gloss` moves commentary into a mirrored `.gloss/` tree (`src/billing/invoice.ts` -> `.gloss/src/billing/invoice.ts.md`), keeps source files limited to content-free `// gloss` daggers, machine directives, and rare one-line `// why:` notes, enforces dagger-to-section integrity in CI, and derives per-symbol staleness live from git history. Zero runtime dependencies. MIT licensed.

## Install

```bash
bun add -d @inixiative/gloss
bunx gloss setup
# or with npm
npm install -D @inixiative/gloss
npx gloss setup
```

`typescript` (`>=6.0.0`) is a peer dependency used to parse `.ts`, `.tsx`, `.mts`, and `.cts` files. Runtime dependencies are zero. The CLI targets Node 20+ or Bun and shells out to `git` for `.gitignore` filtering, `--staged` harvesting, section history, and derived staleness (outside a git repository, file walks still run and staleness reports `untracked`).

If your package publishes to npm, add `".gloss"` to `package.json` `"files"` so daggers in published `node_modules` files still resolve to their margin.

## Where the margin lives and what stays inline

Every glossed source file mirrors its repository path under `.gloss/` with `.md` appended:

```text
src/billing/invoice.ts       ->  .gloss/src/billing/invoice.ts.md
packages/api/src/routes.ts   ->  .gloss/packages/api/src/routes.ts.md
```

Comment-free source files get no mirror. Every walk skips `node_modules`, `dist`, `fixtures`, and untracked paths matched by `.gitignore` (because `git check-ignore` omits tracked files, a committed file stays in the walk even if a later `.gitignore` rule matches it). `check` and `fix` also skip every dot-directory; `harvest`, `lint`, and `watch` skip only `.git` and `.gloss`. `.gloss/` is committed like ordinary docs; only `.gloss/.events.jsonl` (harvester run log) is local and added to `.gloss/.gitignore` automatically on first harvest.

Source files keep three comment forms. Everything else, including JSDoc (`/** ... */`) and JSX `{/* ... */}` comment containers, is harvestable:

- **Daggers:** exact single-line existence markers with zero trailing text. `// gloss` sits on its own line directly above a declaration (no blank lines in between; decorators and adjacent comments stay attached). `// gloss:file` sits before the first statement to pair with a file-level preamble.
- **Machine directives:** shebangs (`#!`), `/// <reference`, `eslint-disable`/`eslint-enable`, `biome-ignore`, `@ts-expect-error`/`@ts-ignore`/`@ts-nocheck`, `prettier-ignore`, `#__PURE__`, `@__NO_SIDE_EFFECTS__`, webpack/vite magic comments, `istanbul`/`c8` ignores, `@vitest-environment`, `sourceMappingURL=`, license headers (`SPDX-License-Identifier:`, `/*!`, `/* Copyright`), and `@atlas`.
- **One-line `// why:`:** any comment form (`//`, `///`, `/* */`, own-line or trailing) whose text starts with `why:`, kept to one line within the character limit (120 characters by default). Multi-line `why:` blocks, consecutive `why:` lines, over-limit lines, and plain overflow comments directly beneath an own-line `why:` are flagged as `longWhy` by lint. The harvester never removes a `why:` comment; it sweeps plain overflow lines underneath it.

Extend directives, path excludes, or the `// why:` length limit under `"gloss"` in `package.json`:

```json
{
  "gloss": {
    "whyMaxLength": 100,
    "directives": ["@internal-codegen\\b"],
    "exclude": ["vendor/legacy-erp"]
  }
}
```

- **`whyMaxLength`:** positive integer overriding the 120-character default (`DEFAULT_WHY_MAX_LENGTH`).
- **`directives`:** array of JavaScript regex source strings tested against full comment text.
- **`exclude`:** path prefixes matched on segment boundaries (`vendor/erp` does not exclude `vendor/erp-v2`), applied across harvest, lint, check, and fix. Leading `./` and trailing slashes are normalized away; an empty string throws.

The CLI reads this block through `loadRepoDirectives`, which throws on invalid JSON, non-arrays, invalid regexes, empty excludes, or non-positive limits rather than silently dropping a pattern and sweeping protected directives on the next harvest.

## Harvest comments into the margin

A sidecar file is plain markdown with no frontmatter: an `# <sourcePath>` h1, an optional file preamble, and one `## <symbol>` section per glossed declaration (`Class.method` for class methods and function-valued class fields, `default` for anonymous `export default`). Single-line entries up to 72 characters serialize as a bullet (`- ...`); longer or multi-line notes serialize as paragraphs with column-0 `#` escaped so markdown headings inside comments cannot forge sections.

`harvestSource` runs in memory over a single file and returns `{ cleanSource, gloss, moved }`: the cleaned source, the updated `GlossDoc` (the parsed sidecar, `{ sourcePath, preamble, sections }`), and the comments it moved:

```ts
import { glossPathFor, harvestSource, serializeGlossDoc } from '@inixiative/gloss';

const sourcePath = 'src/billing/invoice.ts';
const source = [
  'export function computeInvoiceTotal(lineCents: number[]): number {',
  '  // why: ERP exports reject half-to-even rounding',
  '  // Round each line item before summing to match legacy ERP totals.',
  '  // biome-ignore lint/style/noNonNullAssertion: loop bounds guarantee an element',
  '  let total = 0;',
  '  for (let i = 0; i < lineCents.length; i += 1) total += Math.round(lineCents[i]!);',
  '  return total;',
  '}',
  '',
].join('\n');

// 3rd arg: existing GlossDoc to merge into (`undefined` starts a fresh doc)
// 4th arg: repo-relative path written into the sidecar's `#` header
const result = harvestSource(sourcePath, source, undefined, sourcePath);

result.moved.length; // 1
glossPathFor(sourcePath); // '.gloss/src/billing/invoice.ts.md'
result.cleanSource;
// // gloss
// export function computeInvoiceTotal(lineCents: number[]): number {
//   // why: ERP exports reject half-to-even rounding
//   // biome-ignore lint/style/noNonNullAssertion: loop bounds guarantee an element
//   let total = 0;
//   for (let i = 0; i < lineCents.length; i += 1) total += Math.round(lineCents[i]!);
//   return total;
// }
serializeGlossDoc(result.gloss);
// # src/billing/invoice.ts
//
// ## computeInvoiceTotal
//
// - Round each line item before summing to match legacy ERP totals.
```

- **Directives and `// why:` stay inline:** only the plain comment is moved and replaced with a `// gloss` dagger above `computeInvoiceTotal`.
- **Safe refusal on broken markers:** if the TypeScript AST resolver (`parseSource`) finds any resolver error (`markerTrailingContent`: text after `// gloss` or `// gloss:file`; `stackedMarkers`: two `// gloss` lines stacked above one declaration; `multiDeclaratorMarker`: `// gloss` above `const a = 1, b = 2`; or `danglingMarker`: `// gloss` with no declaration directly below it, or `// gloss:file` after the first statement), `harvestSource` leaves the source untouched and returns `moved: []`.
- **JSX comment containers:** when a `{/* ... */}` expression container inside JSX holds a single harvestable comment, the harvester removes the surrounding braces along with the comment.
- **Pre-commit and watch paths:** run `gloss harvest --staged` in pre-commit to sweep comments and re-stage touched source and mirror files; `gloss watch` is an opt-in debounced file watcher (10-second default debounce).

## Lint source comments

`lintSource` checks one file in memory for harvestable comments (`forbiddenComment`), `// why:` length or multi-line warnings (`longWhy`), and the four marker errors above (`markerTrailingContent`, `stackedMarkers`, `multiDeclaratorMarker`, `danglingMarker`). `lintPaths` runs the same check across a repository:

```ts
import { lintSource } from '@inixiative/gloss';

const draft = [
  '// Sums rounded integer cents.',
  'export function computeInvoiceTotal(lineCents: number[]): number {',
  '  // why: ERP exports reject half-to-even rounding',
  '  // why: switching to bankers rounding broke Q3 reconciliation',
  '  return lineCents.reduce((sum, item) => sum + Math.round(item), 0);',
  '}',
  '',
].join('\n');

const violations = lintSource('src/billing/invoice.ts', draft);
violations.map((v) => [v.line, v.kind]);
// [ [ 1, 'forbiddenComment' ], [ 3, 'longWhy' ] ]
```

In the CLI, `gloss lint` exits `1` on `forbiddenComment` or marker errors and exits `0` when only `longWhy` warnings remain. To resolve a `longWhy`, drop the `why:` prefix from the extra lines and run `gloss harvest` so they move into the symbol's margin section.

## Bidirectional checks and mechanical repair

`gloss check` audits every source file against its mirror in both directions and blocks CI on seven violation kinds: `markerWithoutSection`, `sectionWithoutMarker`, `fileMarkerWithoutPreamble`, `preambleWithoutFileMarker`, `orphanGlossFile`, `headerPathMismatch`, and `resolverError`.

Never delete a dagger or gloss section to pass a failing check after a rename or move. `gloss fix` (`fixRepo`) heals unambiguous drift in three passes: moving an orphan gloss file to the sole mirror-less source with the same marker set (`moveGlossFile`), re-pairing one bare dagger with one stranded section in the same file (`renameSection`), and correcting a mismatched `# <sourcePath>` h1 (`rewriteHeaderPath`). Ambiguous ties are left untouched for a human.

Suppose `computeInvoiceTotal` is renamed to `calculateInvoiceTotal` while its mirror still holds the old heading:

```text
src/billing/invoice.ts
  // gloss
  export function calculateInvoiceTotal(lineCents: number[]): number { ... }

.gloss/src/billing/invoice.ts.md
  # src/billing/invoice.ts

  ## computeInvoiceTotal

  - Round each line item before summing to match legacy ERP totals.
```

Running `checkRepo` and `fixRepo` from that repository root detects the mismatch and renames the section heading in place:

```ts
import { checkRepo, fixRepo } from '@inixiative/gloss';

checkRepo('.').map((v) => v.kind);
// ['markerWithoutSection', 'sectionWithoutMarker']

fixRepo('.').map((a) => a.kind);
// ['renameSection']

checkRepo('.');
// []
```

## Derived staleness and reading

Stored timestamps rot; derived ones do not. `sectionStaleness` compares `git log -L` history of the mirror section against the AST-resolved line range of the declaration (`parseSource`); `fileStaleness` compares the mirror preamble's history against every commit to the source file. Nothing is written back to disk.

- **Shallow-clone and untracked guards:** on a shallow clone, staleness returns `{ reliable: false, reason: 'shallowClone' }` instead of misreporting the clone boundary. Untracked files return `{ reliable: false, reason: 'untracked' }`; missing symbols or commits return `{ reliable: false, reason: 'noHistory' }`.
- **Rename-laundering defense:** if a single commit performed a pure `R100` rename of both the source file and its mirror, staleness walks back past that commit so a file move cannot make an old note look newly written.
- **Advisory reading model:** `gloss read <file> [symbol]` (`renderGloss`) prints each heading with its derived freshness note (`written YYYY-MM-DD, source unchanged since` or `written YYYY-MM-DD, source changed N× since (last YYYY-MM-DD)`) and an advisory footer reminding readers to trust the code first. `gloss history <file> [symbol]` (`sectionHistory`) runs `git log -p --follow` on the whole mirror file, or `git log -L` on one section's line range when a symbol is given.

```ts
import { renderGloss, sectionHistory, sectionStaleness } from '@inixiative/gloss';

// On a committed repo where `calculateInvoiceTotal` changed twice since its note was written:
sectionStaleness('.', 'src/billing/invoice.ts', 'calculateInvoiceTotal');
// {
//   reliable: true,
//   writtenAt: '2026-11-02T14:22:00Z',
//   sourceChangesSince: 2,
//   lastSourceChangeAt: '2026-12-01T09:15:00Z',
// }

renderGloss('.', 'src/billing/invoice.ts', 'calculateInvoiceTotal');
// Returns the `## calculateInvoiceTotal` section with the derived note
// ("written 2026-11-02, source changed 2× since (last 2026-12-01)") and advisory footer.

sectionHistory('.', 'src/billing/invoice.ts', 'calculateInvoiceTotal');
// Returns `git log -L` patches for the `## calculateInvoiceTotal` line range in the mirror.
```

## Setup, git hooks, and agent hooks

`gloss setup` creates `.gloss/README.md` (without overwriting an existing one) and installs the agent instructions from [`snippets/CLAUDE.gloss.md`](./snippets/CLAUDE.gloss.md) into `CLAUDE.md` between `<!-- gloss:begin -->` and `<!-- gloss:end -->` markers. If your repo has customised that block, `setup` prints a line diff and leaves it intact unless confirmed interactively or invoked with `--update-block`. CRLF line endings compare equal to LF, and an unclosed `<!-- gloss:begin -->` marker is never overwritten.

`setup` never edits `lefthook.yml`, git config, or `package.json`. Copy the pre-commit harvester and pre-push check from [`snippets/lefthook.gloss.yml`](./snippets/lefthook.gloss.yml):

```yaml
pre-commit:
  commands:
    gloss-harvest:
      glob: '*.{ts,tsx}'
      run: bunx gloss harvest --staged
      stage_fixed: true

pre-push:
  commands:
    gloss-check:
      run: bunx gloss check
```

To deliver the margin automatically when Claude Code reads or greps a file, run `gloss setup --hooks` (or `--no-hooks` to skip without prompting). Setup merges two `PostToolUse` entries into `.claude/settings.json`, preserving existing hooks and skipping duplicates:

```json
{
  "hooks": {
    "PostToolUse": [
      {
        "matcher": "Read",
        "hooks": [
          {
            "type": "command",
            "command": "test -x \"$CLAUDE_PROJECT_DIR/node_modules/.bin/gloss\" && \"$CLAUDE_PROJECT_DIR/node_modules/.bin/gloss\" hook read || true",
            "timeout": 20,
            "statusMessage": "gloss: margin for this file"
          }
        ]
      },
      {
        "matcher": "Grep",
        "hooks": [
          {
            "type": "command",
            "command": "test -x \"$CLAUDE_PROJECT_DIR/node_modules/.bin/gloss\" && \"$CLAUDE_PROJECT_DIR/node_modules/.bin/gloss\" hook grep || true",
            "timeout": 20,
            "statusMessage": "gloss: sections for this pattern"
          }
        ]
      }
    ]
  }
}
```

Both hooks invoke `"$CLAUDE_PROJECT_DIR/node_modules/.bin/gloss"` rather than `bunx gloss` so a checkout without `node_modules` stays silent instead of downloading an unrelated unscoped `gloss` package. Hooks fail silently with exit `0` (`GLOSS_HOOK_DEBUG=1` writes swallowed errors to stderr) and truncate output at 8,000 characters.

For other editors or agent harnesses, call the harness-neutral context functions directly:

```ts
import {
  formatAdditionalContext,
  glossContextForGrep,
  glossContextForRead,
} from '@inixiative/gloss';

// Against a repository containing the repaired `.gloss/src/billing/invoice.ts.md`:
glossContextForRead('.', 'src/billing/invoice.ts');
// 'gloss for src/billing/invoice.ts (margin commentary; `bunx gloss read src/billing/invoice.ts [symbol]` re-prints it):\n\n...'

const onGrep = glossContextForGrep('.', 'calculateInvoiceTotal');
// 'gloss sections whose symbol matches "calculateInvoiceTotal" (`bunx gloss read <file> <symbol>` prints one in full):\n  src/billing/invoice.ts → calculateInvoiceTotal: - Round each line item before summing to match legacy ERP totals.'

formatAdditionalContext(onGrep ?? '');
// '{"suppressOutput":true,"hookSpecificOutput":{"hookEventName":"PostToolUse","additionalContext":"gloss sections whose symbol matches \\"calculateInvoiceTotal\\" (`bunx gloss read <file> <symbol>` prints one in full):\\n  src/billing/invoice.ts → calculateInvoiceTotal: - Round each line item before summing to match legacy ERP totals."}}'
```

`glossContextForGrep` extracts the longest identifier token of at least four characters from the grep pattern (`identifierToken`) and returns up to eight matching symbol sections with a 160-character first-line snippet each.

## CLI commands

Run with `bunx gloss <command>` or `npx gloss <command>` (invalid commands or flags print usage and exit `64`):

| Command | Behavior |
| --- | --- |
| `gloss lint [paths]` | Flag harvestable comments and malformed daggers (exits `1`) plus `longWhy` warnings (exits `0`). |
| `gloss check [paths]` | Audit daggers against gloss sections in both directions, plus orphans and header paths (exits `1` on drift). |
| `gloss fix [paths]` | Repair unambiguous renamed sections, moved mirrors, and mismatched `# <path>` headers. |
| `gloss harvest [paths] [--staged]` | Move harvestable comments into `.gloss/` and plant daggers. `--staged` operates on and re-stages staged source files. |
| `gloss watch [paths] [--debounce <ms>]` | Opt-in debounced file watcher that harvests on save (default `10000` ms). |
| `gloss read <file> [symbol]` | Print a file's gloss or one symbol section with git-derived staleness headers and advisory footer. |
| `gloss history <file> [symbol]` | Print `git log -p --follow` for a gloss mirror or `git log -L` for a single symbol section. |
| `gloss setup [--hooks \| --no-hooks] [--update-block]` | Create `.gloss/README.md`, install or diff the `CLAUDE.md` gloss block, and optionally merge Claude Code hooks. |
| `gloss hook <read\|grep>` | Claude Code `PostToolUse` handler reading hook JSON from stdin and emitting `additionalContext` JSON. |

## Exports

All programmatic exports come from `@inixiative/gloss`:

| Area | Runtime exports | Types |
| --- | --- | --- |
| Constants | `DAGGER`, `FILE_DAGGER`, `WHY_PREFIX`, `DEFAULT_WHY_MAX_LENGTH`, `DIRECTIVE_PATTERNS`, `CLAUDE_HOOK_EVENTS`, `CLAUDE_SETTINGS_FILE` | `SymbolKind`, `CommentKind` |
| Parsing & comments | `parseSource`, `classifyComments`, `setRepoDirectives`, `loadRepoDirectives` | `ParsedSource`, `SymbolEntry`, `CommentHit`, `ResolverError`, `ResolverErrorCode` |
| Sidecar files | `glossPathFor`, `sourcePathFor`, `parseGlossDoc`, `serializeGlossDoc`, `upsertSection` | `GlossDoc`, `GlossSection` |
| Harvest & lint | `harvestSource`, `harvestPaths`, `lintSource`, `lintPaths`, `setWhyMaxLength` | `HarvestResult`, `LintViolation`, `LintViolationKind` |
| Check & repair | `checkFile`, `checkRepo`, `fixRepo` | `CheckViolation`, `CheckViolationKind`, `FixAction` |
| Staleness, read & history | `sectionStaleness`, `fileStaleness`, `renderGloss`, `sectionHistory` | `Staleness` |
| Context & Claude hooks | `findGlossRoot`, `locateGlossFile`, `glossContextForRead`, `glossContextForGrep`, `identifierToken`, `isClaudeHookEvent`, `claudeHookContext`, `formatAdditionalContext`, `runClaudeHook`, `claudeHookEntry`, `claudeHookGroups`, `installClaudeHooks`, `hasClaudeHooks` | `GlossLocation`, `ClaudeHookEvent`, `ClaudeHookEntry`, `ClaudeHookGroup`, `ClaudeHooksOutcome` |
| Setup | `setup`, `claudeBlockStatus`, `readClaudeSnippet` | `SetupOptions`, `SetupReport`, `ClaudeBlockStatus` |

## Footprint

Measured on `v0.1.1`:

- **Production source:** 3,328 lines (108.7 KB) of TypeScript across 19 files in `src/`.
- **Test suite:** 3,826 lines (129.0 KB) of TypeScript across 17 files in `test/` (297 tests, 736 `expect()` calls across 15 test files).
- **Built artifacts:** 76.2 KB ESM library bundle (`dist/index.js`), 89.1 KB CLI bundle (`dist/cli.js`), and 7.7 KB type declarations (`dist/index.d.ts`), with zero runtime dependencies and `typescript >=6.0.0` as a peer dependency.

## Contributing

Contributions are welcome. Read the [contributing guide](https://github.com/inixiative/.github/blob/main/CONTRIBUTING.md) before you open a pull request. Aron Greenspan and the inixiative project own inixiative. You keep ownership of what you contribute and give them full rights to use it under the contributor agreement.

## License

MIT
