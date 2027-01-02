# AGENTS.md

Zero-dependency Node ESM (`>=20`) CLI (`bin/cycle.mjs` + lazily imported `bin/lint.mjs`) that renders shared workflow skills and `DOCTRINE.md` into consuming repos from `templates/`, `profiles/`, `backends/`, and `harnesses/`.

## Dogfood & generated files

- `.claude/skills/**`, `.agents/skills/**`, and `.agent/skills/**` in this checkout are **rendered output** from `.cycle/config.jsonc` — never hand-edit them. Change `templates/` or `.cycle/config.jsonc`, then run `node bin/cycle.mjs update`.
- Read your harness tree's `DOCTRINE.md` once per session (every skill cites it as `§N`).
- **Portability rule (`docs/AUTHORING.md`):** repo values go in config, tracker commands are backend verbs (`{{@verb}}`), harness differences are `{{harness.*}}` fields, and repo-only tables are overlays registered in `templates/overlays.jsonc`. Never inline literals in template prose (`cycle lint` enforces this).
- **Template design stance:** keep lines only if they communicate a repo binding, human-authority boundary, or non-obvious landmine.

## Commands & gates

```sh
node bin/cycle.mjs lint      # cross-refs, §N citations, verbs, overlays, profile membership, inlining
npm test                     # node --test test/*.test.mjs (exhaustive profile × backend × harness render)
node bin/cycle.mjs check     # dogfood drift gate (rendered trees match templates)
node bin/cycle.mjs render [filter]   # inspect rendered output without writing
node bin/cycle.mjs update --dry-run  # preview updates
```

- Run `lint`, `npm test`, and `check` before considering template work done (they catch different failures).
- Tests create temp git repos and spawn child processes; if a restricted sandbox rejects them with `EPERM`, rerun in an unrestricted environment instead of weakening or skipping tests.
- When changing a template, also render into a scratch repo and read the output, then propagate via `cycle check` → `cycle update --dry-run` → `cycle update`. Never force over local drift.
- Source layout: `docs/DEVELOPMENT.md`. Vocabulary: `docs/BACKENDS.md`, `docs/HARNESSES.md`.

## CI & branch protection

- `.github/workflows/ci.yml` runs `npm test` + `node bin/cycle.mjs check` on Node 22 and the declared Node `20.0.0` floor using `ubuntu-latest` (public repo; org self-hosted runner refuses public repos).
- `main` is branch-protected on the bare check context `gates` — do not push directly to `main` or rename the job check silently.
