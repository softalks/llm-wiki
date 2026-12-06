# llm-wiki Development Guide

## This Fork

This repository is `softalks/llm-wiki`, a fork of
[nvk/llm-wiki](https://github.com/nvk/llm-wiki) (the original). Open pull
requests against `softalks/llm-wiki`, not against `nvk/llm-wiki`. Every
command example in this guide and in `.claude/release-checklist.md` names this
fork; see "GitHub And Publishing (this fork)" below.

## Testing

Run tests before declaring any change to plugin code done.

### In a cloud container (Claude Code on the web)

- **Dependencies:** `xxd` (used by `test-local-cli-retract.sh`) is its own
  package on Ubuntu. Run `apt-get update` first (the container's package index
  may be stale), then `apt-get install -y xxd`.
- **Running as root:** the case "permission-denied registry read gives
  actionable diagnostic" of `test-local-cli-lint.sh` always fails as root,
  because root can read the file the test makes unreadable. Record it as an
  environment failure, not a code failure, and compare against the same run on
  the base commit.
- **Disposable copy:** run the battery in a disposable copy (`git worktree add`
  or `cp -a` to a scratch folder), because the sync scripts regenerate files.
- **Commit first:** `test-codex-sync.sh` and `test-opencode-sync.sh` compare the
  generated trees against `HEAD` (`git diff --quiet HEAD -- plugins/...`), so
  commit your change before running them.
- **Moving files:** search for who writes a file (`mkdir -p`, `cp` in
  `scripts/sync-*.sh`), not only for who reads it.

### Structural tests (always run — no LLM, instant)

```bash
./tests/test-plugin-validate.sh   # plugin manifest + command frontmatter
./tests/test-docs-consistency.sh   # README command table + manifest/version drift
./tests/test-structure.sh          # wiki fixture validation (84 assertions)
./tests/test-local-cli-lint.sh     # local scripts/llm-wiki lint helper
./tests/test-local-cli-retract.sh  # local secret-safe retract + verification helper
./tests/test-local-cli-adapters.sh # private-adapter registry + v1 execution boundary
./tests/test-local-cli-specialists.sh # personal specialist library + topic allowlists
./tests/test-local-cli-checkpoint.sh # project handoff integrity + mandatory privacy seal/overrides
./tests/test-session-capture.sh    # deterministic session capture helper
./tests/test-session-concurrency.sh # concurrent session-state regression
./tests/test-codex-sync.sh         # Codex plugin mirror matches Claude source
./tests/test-opencode-sync.sh     # OpenCode plugin mirror matches Claude source
./tests/test-dsh-sync.sh          # DeepSeek Harness skill mirror + isolated install
./tests/test-token-benchmarks.sh  # budgets + fake Codex/Claude protocol fixtures
./tests/test-query-lite-sync.sh   # shared query profile + read-only DS4 launcher
```

### Codex runtime smoke test (run when touching Codex packaging/docs)

```bash
./tests/test-codex-runtime.sh      # @wiki resolution + explicit-only $wiki-query install
```

### Token-efficiency benchmark (run when changing routing or context loading)

```bash
./scripts/benchmark-token-efficiency static --check
```

The static gate is free and deterministic. Real Codex, Claude, and AB/BA
commands consume account quota; see `benchmarks/README.md` before running them.

`test-codex-sync.sh` and `test-opencode-sync.sh` are self-healing: if they fail,
the sync script has already regenerated the target directory — stage and commit
the result, then re-run. Read the FAIL message; it tells you exactly what to do.

If you changed the golden wiki fixture, regenerate defect fixtures first:

```bash
./tests/generate-defect-fixtures.sh
```

### Behavioral evals (run when changing command logic)

```bash
npx promptfoo@latest eval -c tests/promptfooconfig.yaml
```

Requires `ANTHROPIC_API_KEY`. Costs ~$2-5 per run.

### When to update tests

- **Added a new lint rule**: add a defect fixture in `generate-defect-fixtures.sh` and a negative test case in `test-structure.sh`.
- **Changed frontmatter schema** (new required field, renamed enum): update the golden wiki fixture files to match, update `test-structure.sh` field/enum lists, regenerate defect fixtures.
- **Added a new command**: add a frontmatter check to `test-plugin-validate.sh` if it's not picked up by the wildcard. Add a behavioral eval in `promptfooconfig.yaml` for routing.
- **Changed user-facing command docs or versions**: update README command rows and all plugin/marketplace manifest versions together, then run `test-docs-consistency.sh`.
- **Changed the fuzzy router**: add or update test cases in `promptfooconfig.yaml` covering the new routing behavior plus negative controls.
- **Added a new reference file**: `test-plugin-validate.sh` has three `for ref in ...` loops (Claude-side existence plus Codex/OpenCode copied-reference validation) — add the new filename to all three.
- **Changed `scripts/llm-wiki`**: run all runtime sync scripts so the bundled
  copies (`claude-plugin/scripts/llm-wiki` for Claude, `bin/llm-wiki` for Codex,
  OpenCode, and DeepSeek Harness) match
  the source helper.
- **Changed `references/query-lite.md`**: run `scripts/sync-query-lite-profile.sh`, `scripts/sync-codex-plugin.sh`, and `scripts/sync-opencode-plugin.sh`, then run `tests/test-query-lite-sync.sh` and the two mirror sync tests.
- **Changed directory structure** (new `raw/` or `wiki/` subdirectory): update `test-structure.sh` C1 directory list and C11 placement checks. Update the golden wiki fixture if needed.
- **Edited `claude-plugin/skills/wiki-manager/`**: the Codex, OpenCode, and DSH
  sync tests fail until you run all three sync scripts and commit `plugins/`.
  Never hand-edit the generated package trees; each gets copied references so
  cached packages and raw GitHub URLs remain self-contained.
- **Added a runtime-specific text rewrite to a sync script**: update the corresponding sync script's SKILL.md replacement list. References are runtime-neutral and shared verbatim — do not add per-file replacements there.
- **Changed Codex install docs or bootstrap flow**: run `./tests/test-codex-runtime.sh` to verify a user-scoped install materializes the plugin cache, resolves `@wiki`, and installs `$wiki-query` as explicit-only from a clean scratch Codex home without an interactive `/plugins` step. Codex 0.144 reads plugin enablement from user config, not project config; the test also guards the unsupported project-scope path.

### Test file locations

- `tests/fixtures/golden-wiki/` — known-correct wiki (3 sources, 2 articles, all indexes)
- `tests/fixtures/defects/` — generated broken wikis (one per lint rule)
- `tests/promptfooconfig.yaml` — Promptfoo behavioral eval config
- `tests/evals/assertions/*.js` — custom JS assertions for file-system checks
- `tests/ci/plugin-tests.yml` — GitHub Actions workflow (copy to `.github/workflows/` to activate)

## GitHub And Publishing (this fork)

This repository is a fork. Never push to `nvk/llm-wiki`, never push to
`master` (of this fork or of the upstream), and never open pull requests
against `nvk/llm-wiki`.

- **Branch and pull request:** work on the session's `claude/*` branch and push
  only that branch to `https://github.com/softalks/llm-wiki.git`. Open the pull
  request against `softalks/llm-wiki:master`. A person merges it.
- **Claude Code on the web:** `gh auth login --web` is not possible there, and
  only the REST API works (`gh api`; no `gh pr`, no GraphQL). Before creating a
  pull request, check whether one already exists for the branch:
  `gh api "repos/softalks/llm-wiki/pulls?head=softalks:<branch>&state=all"`.
  Then create it with
  `gh api repos/softalks/llm-wiki/pulls -f head=<branch> -f base=master -f title=<title> -F body=@<file>`
  and check in the response that `base.repo.full_name` is `softalks/llm-wiki`,
  `base.ref` is `master` and `merged` is `false`.
- **Local machine:** use the GitHub CLI and HTTPS git transport, not SSH. SSH
  host-key prompts and `known_hosts` writes are fragile inside nono profiles,
  and public plugin updates do not need SSH:

```bash
gh auth login --web --git-protocol https
gh auth setup-git
git -c credential.helper='!gh auth git-credential' push https://github.com/softalks/llm-wiki.git <claude-branch>
```

If a marketplace checkout has an SSH remote, switch it to HTTPS before updating:

```bash
git -C ~/.claude/plugins/marketplaces/llm-wiki remote set-url origin https://github.com/softalks/llm-wiki.git
```

## Project Structure

```
claude-plugin/                  — source of truth, primary distribution target
  commands/*.md                 — command specs, including user commands, wiki router, and the deprecated thesis shim
  skills/wiki-manager/
    SKILL.md                    — skill manifest + fuzzy router
    references/*.md             — reference docs (hub-resolution, archive, linting, audit, etc.)
  scripts/llm-wiki              — bundled deterministic helper (synced from scripts/llm-wiki)
  hooks/hooks.json              — SessionStart hook that prepends scripts/ to PATH
  .claude-plugin/
    plugin.json                 — plugin manifest
plugins/llm-wiki/               — generated Codex packaging mirror (do NOT hand-edit)
  skills/wiki/
    SKILL.md                    — patched copy of claude-plugin SKILL.md
    references/*.md             — copied from claude-plugin/skills/wiki-manager/references
    agents/openai.yaml          — Codex UI metadata (generated)
  skills/wiki-query/
    SKILL.md                    — compact explicit-only read-only query preset
    agents/openai.yaml          — explicit-only Codex UI policy (generated)
  .codex-plugin/plugin.json     — Codex manifest (version synced from Claude)
plugins/llm-wiki-opencode/      — generated OpenCode packaging mirror (do NOT hand-edit)
  skills/wiki-manager/
    SKILL.md                    — patched copy of claude-plugin SKILL.md
    references/*.md             — copied from claude-plugin/skills/wiki-manager/references
  README.md                     — OpenCode install instructions
  skills/wiki-query/SKILL.md    — best-effort compact read-only preset
plugins/llm-wiki-dsh/           — generated DeepSeek Harness skill package (do NOT hand-edit)
  skills/wiki/SKILL.md          — `/wiki` filesystem skill
  skills/wiki/references/*.md   — copied runtime-neutral references
  skills/wiki/bin/llm-wiki      — bundled deterministic helper
profiles/query-lite/SKILL.md    — portable generated read-only query profile
.agents/plugins/marketplace.json — repo-local Codex marketplace entry
scripts/sync-codex-plugin.sh    — regenerates plugins/llm-wiki/ from claude-plugin/
scripts/sync-opencode-plugin.sh — regenerates plugins/llm-wiki-opencode/ from claude-plugin/
scripts/sync-dsh-plugin.sh      — regenerates plugins/llm-wiki-dsh/ from claude-plugin/
scripts/install-deepseek-harness.sh — installs the generated `/wiki` skill under DSH_HOME
scripts/sync-query-lite-profile.sh — regenerates profiles/query-lite/ from the canonical reference
scripts/pi-wiki-query           — generic read-only Pi launcher
scripts/pi-ds4-wiki-query       — isolated read-only Pi/DS4 launcher
AGENTS.md                       — portable single-file protocol for non-Claude agents
tests/                          — test suite (see above)
```

## Release Process

Publishing is a user-controlled action. Never bump a distribution version,
create or push a version tag, publish or edit a GitHub release, or upgrade the
installed release unless the user explicitly authorizes that release in the
current task. Preparing, testing, committing, or pushing code is not release
permission. Consolidate adjacent fixes into one proposed release unless the
user explicitly asks for separate versions.

See `.claude/release-checklist.md` for the full ship process. Run all structural
tests before an authorized version bump.
