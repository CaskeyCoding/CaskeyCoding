<p align="center"><img src="assets/shear-gate-progression-banner.png" alt="Caskey Coding delivery loop: written spec, isolated worktree implementation, local pre-push CI, and live ship" width="100%" /></p>

# Eric Caskey

**AI reliability engineer and open-source builder.**

I build deterministic boundaries around probabilistic models: guardrails that block unsafe output, evaluation gates that fail a build on regression, and written specs that tell an agent what done means. The model proposes; the checks decide what ships.

These are personal projects, built on my own time.

## Open source

### [Ballast](https://github.com/CaskeyCoding/ballast)

A self-healing RAG system, a guardrails gateway, and an evaluation gate over one shared core. Ballast retrieves and grades its evidence, generates a cited answer, critiques that answer for groundedness, and declines when the evidence does not support one. Includes pure-stdlib `submodular.py` for budgeted context packing with prefix-cache stability and `epistemic.py` for a provenance semilattice.

### [Loop Harness](https://github.com/CaskeyCoding/loop-harness)

A versioned backlog schema and loop protocol for dependency-ordered agent work. One item per iteration, verification before merge, and a human gate on anything irreversible, billable, or outward-facing. Ships with pure-stdlib verification scripts (`verdict_axioms.py`, `hypercheck.py`, `patch_commute.py`, `causal_bisect.py`, `visual_axioms.py`, `temporal_axioms.py`, `ci_slice.py`, `cache_axioms.py`, and `pareto_evolve.py`).

Quickstart (`v1.4.0`): `uvx --from git+https://github.com/CaskeyCoding/loop-harness@v1.4.0 loop-harness --help`

### [Caskey Coding Public MCP](https://github.com/CaskeyCoding/caskeycoding-public-mcp)

A stateless 14-tool Streamable-HTTP MCP server on AWS Lambda serving published engineering posts, case studies, methodology guides, textbook math calculators, and bounded contact forwarding. Verified live at [`https://mcp.caskeycoding.com/mcp`](https://mcp.caskeycoding.com/mcp) with Ed25519 DNS TXT ownership proof (`v=MCPv1`), a ping fast path, and a 100/100 directory score. Documentation and client quickstarts live at [caskeycoding.com/mcp](https://caskeycoding.com/mcp).

### [Second Mind MCP](https://github.com/CaskeyCoding/second-mind-mcp)

Local-first cross-agent memory and a zero-dependency stdio MCP server. Indexes session transcripts with `SQLite FTS5` recall, applies 21-rule secret redaction before storage, and builds cache-stable recall digests for Claude Code and Codex.

Quickstart (`v0.1.0`): `uvx --from git+https://github.com/CaskeyCoding/second-mind-mcp@v0.1.0 second-mind-mcp --help`

### [prompt-cache-lint](https://github.com/CaskeyCoding/prompt-cache-lint)

A zero-dependency CLI and `.pre-commit-hooks.yaml` hook that catches LLM prefix-cache busts before merge across four deterministic axioms (`CA-1..CA-4`: volatile timestamps, non-deterministic JSON key ordering, tool-schema drift, and tail-isolation violations; `28/28` built-in benchmark scenarios passed).

Quickstart (`v0.1.0`): `uvx --from git+https://github.com/CaskeyCoding/prompt-cache-lint@v0.1.0 prompt-cache-lint --benchmark --strict`

### [git-worktree-accel](https://github.com/CaskeyCoding/git-worktree-accel)

A zero-dependency Windows NTFS Git worktree accelerator, parallel-agent orphan hygiene doctor, and reproducible worktree benchmark CLI. Tunes repo-local Git index and commit-graph settings without touching working-tree state and fails closed around dirty, locked, or unmerged worktrees.

Quickstart (`v0.1.0`): `uvx --from git+https://github.com/CaskeyCoding/git-worktree-accel@v0.1.0 git-worktree-accel --help`

### [SpecSelf Starter](https://github.com/CaskeyCoding/specself-starter)

A local-first, plain-Markdown template for principles, goals, projects, and reviews, written as specs an AI agent can reason over. The agent surfaces and challenges; the person decides and authors.

### [SpecSelf Local](https://github.com/CaskeyCoding/specself-local)

A local Python CLI and read-only MCP server for explicitly selected SpecSelf Markdown. Zero runtime dependencies and no network transport.

## How I work

- Write the spec and the acceptance checks before the code.
- Give an agent the context for the task in front of it, not the whole documentation tree.
- Put evaluation, review, and release checks in the delivery path, where skipping them fails the build.
- Keep a human on consequential decisions and irreversible actions.

## Experience behind the work

I am a Senior Software Engineer at Amazon, where I architect a multi-region workflow orchestration platform. Its guardrails have run **1,500,000 cumulative safety checks on workflow executions** before automated changes run.

Earlier at Amazon, I built a monitoring lifecycle platform that brought **3 million monitors** under standardized management across 2,750+ application stages. Before that, I spent nine years at Prudential Financial building remote-access, self-service, and cloud reliability systems.

That history shapes the open-source work: deterministic checks before action, explicit ownership, and systems that decline or roll back instead of failing silently.

## Writing

- Case studies and lessons: [caskeycoding.com](https://caskeycoding.com)
- Live MCP server docs and recipes: [caskeycoding.com/mcp](https://caskeycoding.com/mcp)
- Interactive verification workbenches: [Point Pins vs. Hyperproperties](https://caskeycoding.com/lab/hyperproperties), [Symptom vs. Actual Cause](https://caskeycoding.com/lab/causal-bisect), and [Trip the Guard](https://caskeycoding.com/lab/trip-the-guard)
- Career history and selected work: [ericcaskey.com](https://ericcaskey.com)

## Connect

- GitHub: [@CaskeyCoding](https://github.com/CaskeyCoding)
- [LinkedIn](https://www.linkedin.com/in/ericrcaskey)
- [Claude](https://claude.ai/u/ericcaskey)
- [Email](mailto:e@ericcaskey.com)

If a repository or workbench is useful in your own delivery pipeline, starring it or following on GitHub helps others find it.
