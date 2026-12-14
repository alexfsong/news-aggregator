# news-aggregator

A scheduled AI news digest. The `aggregator` CLI (Python 3.11+, uv) fetches the RSS, YouTube, podcast and
news sources in `sources.yaml`. A Claude Code routine (`.claude/routines/news-digest.md`) then runs
triage → deepen → synthesize → assemble → publish, commits the digest to `digests/`, and emails it through Resend.

## Commands
- Setup: `scripts/agent/setup` (uv sync). Verify: `scripts/verify` (runs pytest once `tests/` exists, plus a secret scan).
- Pipeline stages: `scripts/routine-entry.sh <fetch|expand-trending|deepen|assemble|publish>`.

## Layout
- `aggregator/`: the CLI (`cli.py`) and its stages. `sources.yaml`: sources by topic. `config.yaml`: settings and recipients.
- `digests/`: published digests (the routine commits these). `state/`: per-run state and `seen.sqlite`.
- `.claude/routines/news-digest.md`: the digest routine's prompt.

## Rules for agents working issues
- Never run the `publish` stage or send email. Publishing is the digest routine's job; it runs in its own
  environment, which holds the Resend key.
- Don't hand-edit `digests/` or `state/`, and don't change `config.yaml` recipients.
- No tests exist yet: add pytest tests under `tests/` with every behaviour change.

<!-- agent-kit:start (managed by agent-ops: `ao sync` rewrites this block; edit outside it) -->
## Working in this repo (humans and agents)

**Memory.** Read before you start, and update before you finish:
- `docs/agents/PROGRESS.md`: state, next up, gotchas.
- `docs/agents/DECISIONS.md`: why things are the way they are.
- `docs/agents/journal/`: one entry per session.
- `docs/agents/ROADMAP.md`: goals.

**Work queue.** GitHub issues plus `agent:*` labels; the protocol is in `docs/agents/README.md`. Use `scripts/agent/gh-agent` for GitHub, because `gh issue` and `gh pr` don't work in cloud sessions. Skills: `/next-task`, `/spec`, `/validate`, `/groom`, `/wrap-up`. Subagents: `verifier`, `reviewer`.

**Definition of done:**
1. `scripts/verify` passes.
2. Commits are on a `claude/<topic>` branch, and the branch is pushed.
3. The PR is opened with `scripts/agent/gh-agent pr --issue <n> ...`.
4. `PROGRESS.md` and a journal entry are updated.

Stuck? Use `scripts/agent/gh-agent block <n> "<specific question>"`.

**Never:**
- push to the default branch, force-push, or merge PRs;
- read, print or commit secrets (`.env*`, keys, wallets, tokens, credential stores);
- deploy, publish, or touch real networks or paid services;
- weaken, skip or delete tests or checks to get green;
- edit guardrail files: `.claude/settings*.json`, `.claude/hooks/`, `.claude/guard-patterns`, `scripts/agent/`, `scripts/verify`, `.github/workflows/`.

A guard hook enforces most of this. If it blocks you, don't route around it: ask.
<!-- agent-kit:end -->
