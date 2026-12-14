# AGENTS.md

Project instructions for inksane. Read this before work.
Global and personal rules live in the shared AGENTS.md, not here.

## Version control

- If jj is initialized locally, use jj instead of git for version control.
- Run `jj status` to check. If it reports a working copy, the repo is jj-tracked.
- Prefer jj for status, diffs, commits, and history. Do not mix git and jj on the same change.
- Git-only rules below still apply. Never push automatically, and let the user open pull requests.

## Git and pull requests

- Never push automatically. Leave `git push` to the user.
- Never create pull requests automatically. Write the description and stop, so the user can review and open it.
- Write commit messages as Conventional Commits, for example `fix(core): ...` or `feat(react): ...`.
- Write pull request titles in the same Conventional Commit style.
- Use the `unslop` skill on any text other people will read, such as PR descriptions, issue text, review replies, and comments.

## Releases: Deltra, not Changesets or Bumpy

- This repo uses Deltra (`@deltra/cli`), not Changesets or Bumpy. Never add `.changeset` or `.bumpy` files.
- Release notes (Deltrafiles) live in `.deltra/` as small markdown files.
- Create them directly by hand. Do not run the interactive Deltra CLI.
- Create a Deltrafile only when a change affects a published package. Published packages are `@inksane/core`, `@inksane/react`, and `@inksane/extension-collaboration`.
- Do not create Deltrafiles for docs or playground-only changes. `@inksane-internal/docs` and `@inksane-internal/playground` are ignored in `deltra.yaml` and are never released.
- Name the file with a short lowercase kebab-case slug, for example `add-react-bindings.md`.
- Pick the level by the change, not the amount of code:
  - `patch` for bug fixes and internal changes with no public API change.
  - `minor` for new backwards-compatible features or public API additions.
  - `major` for breaking changes to public API or behavior.
- The frontmatter maps each changed package to its level. The body is the changelog entry in plain language. Quote scoped package names in YAML.

```markdown
---
"@inksane/core": minor
---

Added the `mount` and `unmount` editor events.
```

- Only list directly changed packages. `@inksane/core` and `@inksane/react` share the fixed `core` group in `deltra.yaml`, so Deltra versions them together automatically.
- Keep the Deltrafile in sync with the pull request. If the scope grows, update the level and message.
- Separate unrelated changes across groups (`core` vs `extensions`) into separate Deltrafiles so `per-target` release PRs stay clean.
- Check the release metadata before opening a pull request:

```sh
pnpm release:check
pnpm release:status
```

See `deltra.yaml`, `.agents/skills/deltra/SKILL.md`, and `CONTRIBUTING.md` for the full details.
