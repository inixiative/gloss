# FEAT-001: On-demand gloss hover for IDEs and PR review

**Status**: 🆕 Not Started
**Priority**: Medium
**Created**: 2026-12-07

---

## Why

`@inixiative/gloss` already gives coding agents zero-friction margin delivery via `PostToolUse` hooks (`gloss hook read`, `gloss hook grep`). For human engineers, the ergonomics still have a split-file gap:

- **In an IDE**, a `// gloss` or `// gloss:file` dagger tells you a margin exists, but reading it means hunting down `.gloss/<path>.md` in a parallel tree or running `gloss read` in a terminal.
- **In PR review** (GitHub diffs or a local diff viewer), hovering a symbol or dagger shows nothing unless the reviewer manually switches tabs to the mirrored `.gloss/` file.

The goal is the core gloss doctrine applied to human editors and reviewers: **code stays clean by default (glosses stay hidden unless asked for), and inspecting one takes a hover or single shortcut rather than a file hunt.**

---

## Goals

### 1. IDE integration (hidden by default, on-demand reveal)

- **Hover over `// gloss`, `// gloss:file`, or a glossed symbol declaration** to show the matching `.gloss/<path>.md` section (rendered markdown) plus its git-derived staleness header (`written YYYY-MM-DD, symbol changed N× since`).
- **Subtle non-intrusive indicator** (gutter mark or muted decoration on `// gloss` lines) with a toggleable command/shortcut to peek or open the mirrored `.gloss/` section side-by-side. Never inject full gloss bodies inline into the editor buffer by default.
- **Edit jump:** one click from the hover/peek opens `.gloss/<path>.md` at the exact `## <symbol>` heading.
- **Editor target:** start with a lightweight VS Code / Cursor / Antigravity extension (or thin LSP hover provider) so every VS Code-family editor works out of the box without duplicating resolver logic.

### 2. PR review hover

- **Hover a `// gloss` dagger or glossed symbol inside a PR diff** to display the section text and derived staleness at the PR's head revision, without forcing the reviewer to jump to `.gloss/` in the file tree.
- **Surface options to evaluate in design:**
  1. A small browser extension for GitHub PR diffs (reads `.gloss/<path>.md` at the PR head ref via GitHub API / raw blob and attaches hover popovers to `// gloss` lines and symbol headers).
  2. Shared hover/popover component wired into Foundry's code/diff viewer (see Foundry `tickets/VIEWER-004-gloss-viewer.md`, which already owns the Foundry UI side).

### 3. Shared lookup surface in `@inixiative/gloss`

- Keep one source of truth for resolving a `(filePath, line | symbol)` to `{ symbol, markdown, staleness, glossPath, glossLine }` so the CLI, Claude Code hooks, IDE extension, and PR viewer never re-implement marker resolution or staleness logic.
- Reuse existing primitives directly: `parseSource` (`src/resolver.ts`), `glossPathFor` / `parseGlossDoc` (`src/glossFile.ts`), `renderGloss` (`src/read.ts`), `sectionStaleness` / `fileStaleness` (`src/staleness.ts`), and `locateGlossFile` (`src/context.ts`).

---

## Non-goals (v1)

- Rendering full gloss text inline above every function by default (defeats clean source).
- Authoring or editing glosses inside the hover popup itself (v1 is read + jump-to-section; editing stays in `.gloss/<path>.md` or via `gloss harvest`).
- Hosting a SaaS backend for PR hover (both IDE and GitHub PR hover should work locally or directly against the repo/PR head).

---

## Open questions

1. **LSP vs. VS Code extension first?** A tiny LSP server shipped inside `@inixiative/gloss` (`gloss lsp`) would work in VS Code, Cursor, Antigravity, Neovim, and Zed via thin wrappers, at slightly higher initial plumbing cost than a VS Code-only extension.
2. **Staleness latency on hover:** `git log -L` is fast per symbol, but rapid hovering across a large file should cache `(commitHash, relPath, symbol)` in memory and return the markdown immediately if staleness is still computing.
3. **PR review scope:** Build the GitHub browser extension inside this repo (`packages/github-extension` or `ext/`), or keep this library strictly to the lookup/LSP core and let Foundry (`VIEWER-004`) + a separate extension consume it?
