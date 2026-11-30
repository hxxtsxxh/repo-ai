<picture>
  <source media="(prefers-color-scheme: dark)" srcset=".github/readme/hero-dark.svg">
  <img alt="repo-ai: know what a change actually did before you trust it, whether a person or a coding agent wrote it" src=".github/readme/hero-light.svg" width="100%">
</picture>

**[Docs](https://hxxtsxxh.github.io/repo-ai/)** · **[PyPI](https://pypi.org/project/repo-ai-cli/)** · **[Releases](https://github.com/hxxtsxxh/repo-ai/releases)** · **[Changelog](CHANGELOG.md)**

<picture>
  <source media="(prefers-color-scheme: dark)" srcset=".github/readme/chips-dark.svg">
  <img alt="60K lines of Python in src/; 3,543 tests collected by pytest; CI on Python 3.10 to 3.14 across Linux, macOS and Windows; 0.12.9 is the latest release on PyPI" src=".github/readme/chips-light.svg" width="100%">
</picture>

## Why it exists

A green checkmark from an agent, or from a hurried human, usually means "something passed", not "the change is safe". repo-ai is a local-first CLI that indexes your repository offline, works out which code units and tests a diff touches, runs those tests sandboxed in a disposable copy against the base commit, and reports exactly what was observed, never more. A PASS means *the selected tests passed*, not *the task is correct*.

Coding agents are optional. When you opt in, repo-ai drives them in isolated worktrees with frozen acceptance tests, a cost ceiling and explicit apply/undo.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset=".github/readme/session-dark.svg">
  <img alt="Recorded repo-ai session on a two-file pytest project: init, verify selects test_calc.py for a change to mean(), verify --run passes it in the seatbelt sandbox and confirms the source tree is unchanged" src=".github/readme/session-light.svg" width="100%">
</picture>

<sub>A real session with repo-ai 0.12.9 on macOS: `calc.py` + `test_calc.py`, after editing `mean()`. Output trimmed, not reworded.</sub>

## How it works

<picture>
  <source media="(prefers-color-scheme: dark)" srcset=".github/readme/architecture-dark.svg">
  <img alt="repo-ai pipeline: a diff or an agent's isolated worktree is indexed, mapped to the tests it can break, run in an OS sandbox and re-checked against the base commit, then reported as evidence" src=".github/readme/architecture-light.svg" width="100%">
</picture>

- **Deterministic index, no model in the loop.** A scanner with a gitignore-style pipeline and secret quarantine feeds a parser (stdlib `ast` for Python, optional tree-sitter for other languages) and an analyzer for imports, manifests, frameworks, routes and test links. Everything lands in a SQLite FTS5 index with atomic writes and lock files ([`scanner.py`](src/repo_ai/scanner.py), [`parser.py`](src/repo_ai/parser.py), [`index.py`](src/repo_ai/index.py)).
- **Test impact from changed units.** `verify` maps the diff to changed units, then to linked tests, and labels each link as static (imports, file names) or runtime (recorded with `verify --record`). The confidence level says which kind of evidence the verdict rests on ([`verify/select.py`](src/repo_ai/verify/select.py), [`verify/testmap.py`](src/repo_ai/verify/testmap.py)).
- **Differential runs against the base.** Selected tests run per file or in batches under watchdog limits. Failures are re-checked at the base commit, so new failures are kept apart from failures that were already there ([`verify/engine.py`](src/repo_ai/verify/engine.py), [`verify/runner.py`](src/repo_ai/verify/runner.py)).
- **Real OS sandboxes.** macOS uses `sandbox-exec` with a generated `(deny default)` seatbelt profile, and Linux uses bubblewrap with `--unshare-all` and a read-only root. Windows runs in podman or docker only. Each backend is probed before use, and a tree-integrity check confirms the working tree is unchanged afterwards ([`sandbox.py`](src/repo_ai/sandbox.py), [`verify/isolate.py`](src/repo_ai/verify/isolate.py)).
- **Agents under constraint.** Provider adapters run Claude Code, Codex, Antigravity, OpenCode with a local model, or IBM Bob in an isolated worktree with fail-closed USD caps. Tournaments abstain unless exactly one distinct candidate passes. Handoff capsules are integrity-checked, and `apply`/`undo` leave receipts ([`providers/adapters.py`](src/repo_ai/providers/adapters.py), [`mission/runtime.py`](src/repo_ai/mission/runtime.py)).

## Run it locally

Python 3.10–3.14 on macOS, Linux or Windows. The runtime dependencies are `pathspec` and, on 3.10, `tomli`. The distribution is `repo-ai-cli` because `repo-ai` was already taken on PyPI. The command is still `repo-ai`.

```sh
pipx install repo-ai-cli           # or: python -m pip install repo-ai-cli
cd your-git-project
repo-ai quickstart                 # where you are and what to run next
repo-ai init --agent none          # build the local index under .repo-ai/
# ...edit some code...
repo-ai verify                     # read-only: changed units, linked tests, confidence
repo-ai verify --run               # run them sandboxed in a disposable copy of the tree
repo-ai evidence                   # does the last result still cover the working tree?
```

`repo-ai uninstall --agent all` removes everything repo-ai created; add `--dry-run` to preview. For non-Python symbol extraction, install the extra with `pip install 'repo-ai-cli[ast]'`.

<details>
<summary><b>With Claude Code</b></summary>

```sh
repo-ai init --agent claude        # CLAUDE.md block, skills, confidence-gated context hooks
claude                             # context arrives with each prompt when repo-ai has evidence
```

repo-ai never adds permission allow-rules or `bypassPermissions`. Details: [docs/CLAUDE_CODE.md](docs/CLAUDE_CODE.md).
</details>

<details>
<summary><b>Missions with coding agents (opt-in)</b></summary>

```sh
repo-ai agents list                # offline: what is installed; no model call
repo-ai agents route               # which provider would be chosen and why; no model call
repo-ai do "make mean() return 0 for an empty list" --dry-run     # plan only (the default)
repo-ai do "make mean() return 0 for an empty list" --agent codex \
    --allow-write calc.py --run --allow-live-provider              # live, isolated, consented
repo-ai apply <mission-id>         # explicit; re-verifies after applying
repo-ai undo <mission-id>          # restores the original bytes
```

Running a mission needs:

- a clean, committed checkout;
- explicit write paths;
- pytest or `node --test`;
- a sandbox backend (macOS or Linux; missions are not supported on Windows).

`--tournament codex,agy` runs independent candidates against the same frozen tests. `--expect-fix TEST` declares which tests the task must fix on a suite that already has failures. The result is then `PASS_WITH_PRE_EXISTING_FAILURES`, never a plain PASS. Recipes: [docs/roadmap/REALITY-ENGINE-USAGE.md](docs/roadmap/REALITY-ENGINE-USAGE.md).

| Provider | Through `repo-ai do` (isolated) | Notes |
|---|---|---|
| Claude Code | live, verified changes on small tasks (macOS) | uses its own login, never copied; file tools only; hard USD cap |
| OpenAI Codex CLI | live, verified changes on small tasks | runs under repo-ai's outer sandbox; cost UNKNOWN under a subscription |
| Antigravity `agy` | live on macOS only | cost UNKNOWN under a subscription |
| OpenCode + a local model | live on macOS, account-free, $0 | loopback-only network, deny-by-default tools; small local models often fail (1 of 4 passed) |
| IBM Bob | live, verified changes on small tasks (earlier release) | hard USD cap supported |

"Live" means a change generated by a model was independently re-verified through repo-ai on the project's development machine, with a small number of runs.
</details>

## Limitations: what it does not claim

- **Agent benefit is not demonstrated.** Preregistered studies found no lift. In a 150-run Claude study, plain Claude solved 92% of tasks, against 90% and 88% with repo-ai. The smaller Bob studies were inconclusive or hit the ceiling. The status is `NOT_YET_DEMONSTRATED` ([docs/STATUS.md](docs/STATUS.md)).
- **Retrieval is weak on prose.** It is strong on symbol names, but recall@5 is 0.32 on natural-language and error-message queries ([docs/RETRIEVAL.md](docs/RETRIEVAL.md)).
- **Verification is not always faster.** Verify was slower than the native suite on 3 of 5 small suites, at 1.44–2.31× ([benchmarks/speed-v1/RESULTS.md](benchmarks/speed-v1/RESULTS.md)).
- **Runner coverage is narrow.** Only pytest and `node --test` are qualified. unittest, TypeScript and Jest/Vitest/Mocha are not.
- **Some commands are experimental.** Many commands say so in `--help`. The full matrix, with the evidence for each command, is in [docs/STATUS.md](docs/STATUS.md).

## Safety and privacy

repo-ai runs locally and sends no telemetry. It uses the network only on explicit commands: live missions, `--online` skill vetting and `sandbox pull`. Secrets are quarantined or reported as a rule plus `path:line`, never by value. Writes never leave the repository or follow symlinks. `repo-ai privacy audit` lists every store and whether it is committed. Threat model: [docs/SECURITY.md](docs/SECURITY.md), [docs/VERIFY-THREAT-MODEL.md](docs/VERIFY-THREAT-MODEL.md).

Each release ships the wheel, the sdist, `SHA256SUMS` and a CycloneDX SBOM, with build-provenance attestations (`gh attestation verify <file> -R hxxtsxxh/repo-ai`). CI fails the build if research data ends up in a release artifact.

## Stack

| Layer | What |
|---|---|
| Core | Python 3.10–3.14, stdlib `ast` + `sqlite3` (FTS5), `pathspec`; optional tree-sitter |
| Isolation | macOS seatbelt (`sandbox-exec`), Linux bubblewrap, podman/docker; git worktrees |
| Test runners | pytest, `node --test` |
| Quality | ruff (incl. security rules), mypy, GitHub Actions on Linux, macOS and Windows |
| Docs site | Astro + MDX on GitHub Pages ([`site/`](site/)) |

## Documentation

[Getting started](docs/GETTING-STARTED.md) · [CLI reference](docs/CLI-REFERENCE.md) · [Full guide](docs/GUIDE.md) · [Verify](docs/VERIFY.md) · [Status matrix](docs/STATUS.md) · [Architecture](docs/ARCHITECTURE.md)

## Contributing, security, license

[CONTRIBUTING.md](CONTRIBUTING.md) · [SECURITY.md](SECURITY.md) (report vulnerabilities privately) · [CODE_OF_CONDUCT.md](CODE_OF_CONDUCT.md) · [SUPPORT.md](SUPPORT.md)

MIT license ([LICENSE](LICENSE)). Bundled third-party evaluation tasks keep their own licenses ([notices](docs/release/THIRD-PARTY-NOTICES.md)).

Built by [Heet Shah](https://heettshahh.com).
