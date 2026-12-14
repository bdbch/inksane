---
name: deltra
description: >-
  Use when working in a repository that uses Deltra for versioning and releases:
  writing or reviewing `.deltra/*.md` release notes (Deltrafiles) directly,
  choosing semver bumps, running or interpreting `deltra` CLI commands, or
  verifying release plans with `deltra check`, `deltra status`, and `--dry-run`.
---

# Deltra

Deltra manages versioning, internal dependency updates, changelogs, release PRs, and npm publishing for JavaScript/TypeScript packages and monorepos. Changes are recorded as Markdown files called **Deltrafiles** in `.deltra/`.

## Writing Deltrafiles Directly

Agents can write Deltrafiles directly without running `deltra add`.

### File Location and Naming

- Place files directly inside `.deltra/` with a `.md` extension (e.g., `.deltra/fix-cursor-undo-a1b2c3d4.md`).
- Subdirectories and non-`.md` files are ignored (or rejected if a subdirectory ends in `.md`).
- Use a short lowercase kebab-case slug describing the change, optionally followed by a short random/unique suffix to prevent filename collisions across parallel branches.

### Exact Format

A Deltrafile has YAML frontmatter between two `---` lines (starting on line 1 with no leading spaces), followed by a blank line and a Markdown summary:

```markdown
---
"@acme/core": minor
"@acme/web": patch
---

Add CSV export support to `exportTable()` and wire the download action in the web toolbar.
```

Rules enforced by Deltra's parser:

1. **Quote scoped package names**: Always wrap `@scope/name` in double quotes (`"@acme/core": minor`). Unquoted `@` is invalid YAML.
2. **Valid bump values only**: Each package value must be `patch`, `minor`, or `major`.
3. **Exact package names**: Every key must match a non-ignored package `name` in the workspace's `package.json` files. Check `deltra.yaml` (`ignore` list) and `package.json` files before writing.
4. **Summary is required**: Any Deltrafile listing one or more packages must have a non-empty summary after the closing `---`.
5. **Empty Deltrafile (waiver)**: To record a change that needs no release (e.g., tests, docs, CI), use empty frontmatter:
   ```markdown
   ---
   ---

   Update test fixtures only.
   ```
   A **newly added** empty Deltrafile waives `deltra check --since <ref>` coverage for the entire diff.

### Writing Good Release Summaries

Deltra writes summaries directly into `CHANGELOG.md` and release PR bodies, so write for someone upgrading:

- **Describe user-facing impact**, not internal implementation details or file names.
  - Good: `Fix cursor placement after undo in multi-line blocks.`
  - Poor: `Updated handleUndo in editor.ts and added a helper.`
- **Use concise Markdown**: Plain sentences, bullet points, and inline code for symbols/options. Avoid top-level headings (`#`, `##`) since Deltra provides package and version headings.
- **Document breaking changes (`major`)**: State what changed and show the replacement or migration step (e.g., `Replace getText() with toText(). The new method preserves line breaks.`).
- **Pick the right bump**:
  - `patch`: Bug fixes, performance fixes, or small adjustments with no new API surface.
  - `minor`: New backwards-compatible features, options, or exports.
  - `major`: Breaking changes to public APIs, config, CLI behavior, or minimum runtime requirements.
- **Only list directly changed packages**: You do not need to manually bump dependent workspace packages or every member of a `fixed`/`linked` group—Deltra calculates dependency propagation and group policies automatically.
- **Consider scoped releases**: If a repo uses `releasePr.mode: per-target` or scoped releases (`--group`, `--package`), separate unrelated changes into separate Deltrafiles when possible so each target can release cleanly.

---

## CLI Commands and Flags

Global flags supported by all commands:

- `--json` — Print a single JSON object (`schemaVersion: 1`, `command`, `warnings`, or `error` with exit code `1`).
- `--verbose` — Print extra diagnostic JSON to stderr (ignored when `--json` is set).
- `--no-color` — Disable ANSI color output.

| Command             | Purpose                                                                                                                              | Supports `--dry-run` |
| ------------------- | ------------------------------------------------------------------------------------------------------------------------------------ | -------------------- |
| `deltra init`       | Create missing `deltra.yaml` and `.deltra/`, preserving existing files.                                                              | Yes                  |
| `deltra add`        | Create one `.deltra/*.md` file. Non-interactive/CI requires `--package`/`--group`/`--since` + `--bump` + `--summary` (or `--empty`). | Yes                  |
| `deltra check`      | Validate `deltra.yaml`, packages, `.deltra/*.md` files, and release plan.                                                            | Read-only            |
| `deltra status`     | Preview proposed version bumps, reasons, and dependency range edits.                                                                 | Read-only            |
| `deltra version`    | Apply version bumps, dependency/catalog/lockfile updates, and changelogs locally; consume/trim Deltrafiles.                          | Yes                  |
| `deltra release-pr` | Create or update GitHub release PR(s).                                                                                               | Yes                  |
| `deltra publish`    | Publish versions missing from the npm registry (and optionally push tags / GitHub releases).                                         | Yes                  |
| `deltra migrate`    | Import pending notes and convert settings from Changesets or Bumpy (`--from changesets\|bumpy`).                                     | Yes                  |

### Key Command Flags

- `deltra check`:
  - `--since <ref>` — Require every package changed since `<ref>` (including uncommitted and untracked files) to be covered by a new/edited Deltrafile or waived by a new empty Deltrafile.
  - `--schema` — Print the JSON Schema for `deltra.yaml` (must be used alone).
- `deltra status` / `deltra version`:
  - `--group <name>` — Scope to a configured release group in `deltra.yaml`.
  - `--package <name>` — Scope to a single package.
  - `version` also accepts `--snapshot <label>` and `--allow-formatter`.
- `deltra release-pr`:
  - `--base <branch>` (default `main`), `--branch <name>` (default `deltra/release`), `--mode <single|per-target>`, `--group <name>`, `--package <name>`, `--allow-formatter`.
- `deltra publish`:
  - `--snapshot <label>`, `--git-tags`, `--github`, `--tag <dist-tag>`, `--concurrency <n>` (default `4`).

---

## Verification and `--dry-run` Workflow

After writing or editing a `.deltra/*.md` file, verify it without mutating the repository:

1. **Validate syntax, package names, and coverage**:
   ```sh
   deltra check
   # Or on a feature branch to verify all changed packages are covered:
   deltra check --since origin/main
   ```
2. **Inspect the resulting release plan**:
   ```sh
   deltra status
   # Machine-readable:
   deltra status --json
   ```
3. **Preview exact file edits before applying**:
   ```sh
   deltra version --dry-run
   deltra release-pr --dry-run --json
   deltra publish --dry-run
   ```

### `--dry-run` Caveats

- `deltra version --dry-run` and `deltra release-pr --dry-run` **skip custom `formatter` modules** (even if `--allow-formatter` is passed) and **skip lockfile regeneration**.
- `deltra release-pr --dry-run --json` previews the built-in PR body, target branch, and file paths without touching GitHub or Git remotes.
- `deltra publish --dry-run` **still queries the npm registry** (and remote Git tags when `--git-tags` or `--github` is set) to determine which versions are missing, without uploading packages or pushing tags.
