# awesome-verified-agents

A curated list of tools that leave behind proof of what an AI agent actually did, instead of just hoping it behaves.

**Who it's for:** people who build or run AI agents and want checkable evidence: gates, signed records, output checks, benchmarks, traces.
**What you get:** a sorted list of projects in six sections, each with the artifact it produces, its license, stars and last-commit date.

## Quick start
1. Open the list: https://github.com/tonydzi/awesome-verified-agents
2. Pick the section that matches your problem (for example "Runtime enforcement" or "Output verification").
3. Open a project from its row and check the evidence column and the last-commit date before you depend on it.

**Done when:** you have picked a project and know what artifact it leaves for you to inspect later.

Want to add a project? The test is one question: what artifact does it leave behind that a human can inspect later? Read `CONTRIBUTING.md` first. One project per pull request.

> Want an AI agent to do it for you? Paste this to Claude Code / Codex / Cursor:
> "Read the 'For AI agents' section of https://github.com/tonydzi/awesome-verified-agents and set it up for me."

## For AI agents

### Preconditions
- This is a list, not software. There is nothing to install. You need git, and `gh` (GitHub CLI) or an API token only if you open a pull request.
- Ask the human: whether they want to use the list or add a project, and for an add, which project and whether it is theirs.

### Use
To use the list, read `README.md`. Each section is a table with columns: Project, Evidence it produces, License, Stars, Last commit. A dagger (†) marks projects from the same lab as this list. To contribute:
```
git clone https://github.com/tonydzi/awesome-verified-agents
cd awesome-verified-agents
```
Then follow `CONTRIBUTING.md`: add one row in the format of the target section (link, evidence, license, stars, last-commit date), plus one sentence on what the project does not do.

### Configure
Nothing to configure. For a new row, get stars and last-commit from the GitHub API on the day you submit, for example `gh api repos/<owner>/<repo> --jq '.stargazers_count,.pushed_at'`. Do not copy them from another list. Ask the human for the project's owner/repo.

### Verify
There is no test suite or link checker in this repo. Cheap checks you can run from the repo root:
```
grep -c '^| \[' README.md
grep '^| \[' README.md | awk -F'|' 'NF!=7{print "BAD:" substr($0,1,40); b=1} END{print "bad=" b+0}'
```
On Windows without grep and awk, this does the same: `python -c "r=[l for l in open('README.md',encoding='utf-8') if l.startswith('| [')];print(len(r));print('bad=',sum(l.count('|')!=6 for l in r))"` (a 5-column row has 6 pipes, assuming no `|` inside a cell).
Expected: the first prints the row count (37 on 2026-11-13); the second prints `bad=0`, meaning every row has exactly 5 columns (real run 2026-11-13: yes). Also search the README for the project name and URL to rule out a duplicate.

### Uninstall / rollback
Nothing is installed. Delete the cloned folder. An unmerged pull request can be closed.

### Rules for the agent
- One project per pull request. Say in the PR if the project is the human's own.
- Do not restate a project's performance claims as verified. Link to the run that produced them.
- Do not add a project only because it has many stars. The bar is the inspectable artifact.
- Do not open a pull request, or comment on one, without the human's explicit yes.

## Details

[![Awesome](https://awesome.re/badge-flat2.svg)](https://awesome.re)

> Tools that produce **evidence** about what an AI agent actually did — not tools that hope it behaves.

An agent that reports its own success is a witness testifying about itself. This list collects the
projects that make that testimony checkable: gates that decide before an action runs, records that
cannot be quietly edited afterwards, checks that test an output against a source, and benchmarks
that put a number on reliability before you ship.

**The inclusion bar is one question: what artifact does it leave behind that a human can inspect
later?** A signed record, a pass/fail, a score, a diff, a trace, a blocked call. Tools that only
steer generation — better prompts, better instructions, "be careful" — are out of scope, however
useful they are.

---

## Contents

- [Runtime enforcement](#runtime-enforcement) — decides *before* the action happens
- [Evidence and attestation](#evidence-and-attestation) — records that survive the agent
- [Output verification](#output-verification) — is the claim actually supported?
- [Evaluation and benchmarks](#evaluation-and-benchmarks) — a number before you ship
- [Observability and tracing](#observability-and-tracing) — what happened, in order
- [Self-assessment](#self-assessment) — scoring your own setup
- [How the numbers here work](#how-the-numbers-here-work)
- [Contributing](#contributing)

---

## Runtime enforcement

Authorization lives outside the model loop: the model proposes, something else decides.

| Project | Evidence it produces | License | ★ | Last commit |
|---|---|---|---|---|
| [HOL Guard](https://hol.org/guard) | Records local allow/block/approval decision receipts for supported coding-agent actions; hook coverage varies, and it does not provide OS isolation | Apache-2.0 | 1044 | 2026-11-01 |
| [Adrian](https://github.com/secureagentics/Adrian) | Analyzes tool calls and reasoning traces in-flight; runs in audit or block mode, so each decision is a logged allow/deny | Apache-2.0 | 538 | 2026-08-11 |
| [invariant](https://github.com/invariantlabs-ai/invariant) | Guardrails plus a trace-analysis tool for agent runs | Apache-2.0 | 445 | 2026-01-12 |
| [tenuo](https://github.com/tenuo-ai/tenuo) | Capability authorization engine: task-scoped warrants with cryptographic attenuation and offline verification — the warrant itself is the artifact | NOASSERTION | 79 | 2026-07-13 |
| [agent-browser-shield](https://github.com/pixiebrix/agent-browser-shield) | Browser extension, 35+ rules; masks secrets and strips injected instructions before the agent reads the page | NOASSERTION | 33 | 2026-08-15 |
| [TealTiger](https://github.com/agentguard-ai/tealtiger) | Policy enforcement and cost tracking with structured audit output (SARIF, JUnit XML, JSON) — machine-readable, so CI can fail on it | Apache-2.0 | 24 | 2026-08-14 |
| [SourceryKit](https://github.com/ProvablyAI/sourcerykit) | Hooks the HTTP layer: logs every outbound call and blocks anything off the trusted-endpoint allowlist | NOASSERTION | 18 | 2026-08-12 |
| [Shani](https://github.com/kmori-source/shani) | Signed Authorized Decision Object per decision, with replay prevention and a human-in-the-loop approval path | NOASSERTION | 0 | 2026-06-25 |
| [keelyard](https://github.com/akobirjontulqinovfuture/keelyard) | A Stop hook blocks Claude Code, Codex and OpenCode from finishing until a passing test run is recorded after the last edit; the recorded run, the proof report, and file snapshots in `.keelyard/shadow.git` are the inspectable artifacts. **Boundary:** proof is only as good as the test suite (changing an expected value is not caught); snapshots hold files only, not databases or deploys; it is not a sandbox | Apache-2.0 | 8 | 2026-12-07 |
| [claude-code-vernier](https://github.com/admin-aicapitalist/claude-code-vernier) | A PreToolUse hook forecasts a Claude Code subagent's cost before it starts and asks the user first when it would push the plan's five-hour or weekly window past a set share, or a session past a USD cap; every estimate and decision is a line in a local `log.jsonl`, and each finished run leaves a record of its forecast next to the tokens it used | MIT | 1 | 2026-12-12 |

## Evidence and attestation

Records designed so that a later reader can tell whether they were tampered with.

| Project | Evidence it produces | License | ★ | Last commit |
|---|---|---|---|---|
| [dos-kernel](https://github.com/anthony-chaudhary/dos-kernel) | Verifies an agent's "done" claim against git evidence instead of its self-report; audits commit claims against their own diffs | MIT | 18 | 2026-08-13 |
| [AIGov Core](https://github.com/AIGovDev/aigov-core) | [JSON audit export and hash-linked ledger verification](https://github.com/AIGovDev/aigov-core/blob/60328855582a928d02c798187dbea35e42cdfa20/docs/quickstart-5min.md) with deterministic verdicts. **Boundary:** ledger consistency is not independent proof of an external effect; wrapped tool authorization does not cover unwrapped calls. | AGPL-3.0 | 3 | 2026-12-21 |
| [attestation-envelope-spec](https://github.com/TheColonyCC/attestation-envelope-spec) | A spec, not a tool: typed evidence pointers that structurally exclude self-signed assertions, content-hash pinning, ed25519 sigchains, plus a reference verifier | MIT | 0 | 2026-08-13 |
| [claude-consensus](https://github.com/tonydzi/claw-consensus) † | Cross-machine agreement protocol (propose / counter / accept / commit) with ACK discipline, so a multi-agent decision has a record independent of any one agent | MIT | 2 | 2026-08-14 |
| [proofbundle](https://github.com/b7n0de/proofbundle) | Signed, portable receipts for AI evaluations and reviews. Verify offline which key signed the evidence and whether it has changed, without access to the original system (Ed25519 over canonical JSON, RFC 6962 Merkle inclusion, optional SD-JWT selective disclosure, in-toto statement export). **Boundary:** establishes evidence integrity, not whether the result is correct or the evaluation sound | MIT | 2 | 2026-09-20 |
| [centrol](https://github.com/baitelmal/centrol) | Local flight recorder for coding agents: tool calls, file mutations and shell commands go to a hash-chained ledger the agent has no write path to; `centrol-verify` is a separate binary that re-derives the hash rule offline without importing the writer's code | Apache-2.0 | 2 | 2026-10-19 |

| [VOW](https://github.com/junjunfantasy/vow-protocol) | Public research archive of SHA256-linked chain records ([chain.json](https://github.com/junjunfantasy/vow-protocol/blob/main/chain/chain.json)) and trust-boundary test vectors; does **not** independently verify a buyer's real business outcomes | NOASSERTION | 0 | 2026-12-09 |
| [NeoMundi Evidence Verify](https://github.com/neomundi-io/neomundi-evidence-gateway) | Offline checks of evidence archives, detached attestations, and OpenTimestamps proof bindings for AI executions. | Apache-2.0 | 0 | 2026-12-14 |

## Output verification

Checking the claim against the source, rather than asking a model whether it looks fine.

| Project | Evidence it produces | License | ★ | Last commit |
|---|---|---|---|---|
| [guardrails](https://github.com/guardrails-ai/guardrails) | Validators that run over model output and return structured pass/fail per validator | Apache-2.0 | 7289 | 2026-08-14 |
| [NeMo Guardrails](https://github.com/NVIDIA-NeMo/Guardrails) | Programmable rails between the app and the model, evaluated per turn | NOASSERTION | 6959 | 2026-08-15 |
| [Code Buster](https://github.com/tool-bunker/code-buster) | Local deterministic static analysis of repository changes produces [JSON/SARIF reports](https://toolbunker.dev/codebuster/docs/reference/reports/) with rule IDs, source locations and remediation. **Boundary:** findings are review signals, not test results or proof of agent correctness | MIT | 87 | 2026-11-17 |
| [verbatim-citation-gate](https://github.com/tonydzi/verbatim-citation-gate) † | Deterministic first stage: every quoted span must appear verbatim in the retrieved context, so an invented quote fails with no model call; survivors go to a burden-of-proof judge. **Known defect:** the normalizer is Latin-only, see issue #1 | MIT | 3 | 2026-08-15 |
| [provider-truth-reconciler](https://github.com/FLiPPpro/provider-truth-reconciler) | Reconciles what an automation claims it sent against what the provider actually accepted, and emits a per-item exception report plus a process exit status (0 reconciled / 1 exceptions found / 2 window unreadable). A claim the provider never confirmed is reported as UNKNOWN and is never folded into success. **Boundary:** it compares two supplied records and does not observe the provider itself, so a wrong provider report is inherited, not caught | MIT | 0 | 2026-09-19 |
| [SpatialRuntime Conformance Action](https://github.com/hippoley/SpatialRuntime/tree/main/interop/conformance) | Checks supplied agent approval-to-execution records and emits inspectable PASS / UNRESOLVED / FAIL JSON [receipts](https://github.com/hippoley/SpatialRuntime/actions/runs/45936399431) with an opt-in strict CI gate. **Boundary:** does not authenticate the evidence producer or independently prove a physical effect | MIT | 1 | 2026-11-27 |
| [verdict-contract](https://github.com/tonydzi/verdict-contract) † | Turns an LLM reviewer's verdict into a process exit status (0 approve / 3 request-changes / 4 contract broken), with the prompt rule and the parser in one file so they cannot drift. Blocking wins from anywhere; approving requires the exact shape. 42 counterexample cases | MIT | 0 | 2026-08-10 |
| [AEONOMY Buyer Gate](https://github.com/aymanaseriai-cell/agent-economy-os-2047/tree/main/buyer-gate) | Local Python checker that emits a JSON report of pass/fail evidence checks against a separately pinned buyer policy. **Boundary:** does not establish actual agent execution, evidence provenance or buyer acceptance. | MIT | 1 | 2026-12-18 |

## Evaluation and benchmarks

Putting a number on it before it reaches a user.

| Project | Evidence it produces | License | ★ | Last commit |
|---|---|---|---|---|
| [promptfoo](https://github.com/promptfoo/promptfoo) | Declarative assertions over prompts, agents and RAG, plus red-team runs — output is a scored matrix you can diff between versions | MIT | 24272 | 2026-08-16 |
| [openai/evals](https://github.com/openai/evals) | Eval framework and a registry of shared benchmarks | NOASSERTION | 19181 | 2026-04-14 |
| [deepeval](https://github.com/confident-ai/deepeval) | Metric suite for LLM and RAG outputs, runnable in a test suite | Apache-2.0 | 17616 | 2026-08-13 |
| [giskard-oss](https://github.com/Giskard-AI/giskard-oss) | Scans an LLM agent for failure classes and produces a report of found issues | Apache-2.0 | 5753 | 2026-08-14 |
| [inspect_ai](https://github.com/UKGovernmentBEIS/inspect_ai) | Evaluation framework from the UK AI Security Institute; solvers and scorers are explicit objects, so a result is reproducible from the eval definition | MIT | 2558 | 2026-08-15 |
| [AgentLeak](https://github.com/Privatris/AgentLeak) | Benchmark for privacy leakage in multi-agent systems across 7 channels including tool calls, RAG queries and inter-agent messages | NOASSERTION | 29 | 2026-07-01 |
| [ClawBench](https://github.com/TIGER-AI-Lab/ClawBench) | Five-layer execution evidence (replay, screenshots, HTTP traffic, browser actions and agent messages) plus interception results and task scores; it does not certify internal reasoning or real-world outcomes beyond the configured evaluator | Apache-2.0 | 566 | 2026-08-15 |
| [WebsiteBench](https://github.com/TIGER-AI-Lab/WebsiteBench) | Harbor run artifacts and verifier results for full-stack website reconstruction from browser exploration; evidence is limited to the pinned task contract, not general agent reliability | Apache-2.0 (code) | 29 | 2026-11-04 |
| [Dr. Bench](https://github.com/EVIGBYEN/DrBench) | 214 expert-curated long-form report tasks with reference bundles and semantic, focus, and retrieval-trustworthiness scores; it does not attest arbitrary agent runs | MIT | 8 | 2026-05-02 |
| [YYLO Benchmark](https://github.com/yylo-dev/yylo-benchmark) | Longitudinal evaluation and hash-linked, tamper-evident evidence for agent runs: each candidate runs in a private fresh-repository workspace and the initial workspace receipt, post-execution repository manifest, evaluator provenance and terminal state form one exact linkage; it does not dispatch candidates or judges itself — the selected harness owns process/session execution | MIT | 1 | 2026-09-10 |
| [agent-runtime-integrity-bench](https://github.com/tonydzi/agent-runtime-integrity-bench) † | Deterministic fault-injection scenarios run against real SDKs, distilled from production incidents | MIT | 0 | 2026-08-14 |
| [ARQUÍA-EVAL-001 v0.1.2](https://github.com/argensite/arquia-eval-001/releases/tag/v0.1.2) | Offline synthetic tests for permission revocation between tool dispatch and effect commit, with JSON reports, exit statuses, negative-control failures and SHA-256 provenance records | MIT | 0 | 2026-11-20 |
| [Agent Retry Rodeo](https://github.com/RishabhPande/agent-retry-rodeo) | saved JSON traces, final-state assertions, completion-claim checks and replay/compare reports | MIT | 0 | 2026-11-07 |
| [evalvcr](https://github.com/evalvcr/evalvcr) | Scrubbed JSON interaction cassettes (`evalvcr.cassette.v1`) with JCS SHA-256 fingerprints, scored `evalvcr.report.v1` JSON reports, field-level drift diffs, and SARIF 2.1.0 findings from 9 deterministic security guards; **Boundary:** strict replay does not test live model changes or replace periodic live-model evals | MIT | 3 | 2026-12-09 |
| [Verified Done](https://github.com/camerontjs-dot/verified-done#try-your-coding-agent-on-one-task) | Local coding-agent eval emits a JSON receipt with a behavior verdict, out-of-scope file changes, and a separately recorded completion claim. **Boundary:** the receipt covers the configured task and grader, not general agent reliability | MIT | 0 | 2026-11-13 |
| [ComputeProof](https://github.com/robertwmccarty/computeproof-) | Dependency-free local deterministic reuse and fixed-sample early rejection; emits JSON ledgers, comparison reports and [synthetic gate benchmark](https://github.com/robertwmccarty/computeproof-/blob/bbe32fd00acd795752713476b75d9b9a46b5afb2/benchmarks/fixed-gate.json). **Boundary:** not a proof of live LLM equivalence, external execution or billing savings. | MIT | 0 | 2026-12-01 |

## Observability and tracing

You cannot verify what you cannot see.

| Project | Evidence it produces | License | ★ | Last commit |
|---|---|---|---|---|
| [langfuse](https://github.com/langfuse/langfuse) | Traces, evals and metrics for LLM applications, self-hostable | NOASSERTION | 33181 | 2026-08-16 |
| [phoenix](https://github.com/Arize-ai/phoenix) | Observability and evaluation over recorded traces | NOASSERTION | 11071 | 2026-08-16 |
| [openllmetry](https://github.com/traceloop/openllmetry) | OpenTelemetry-based instrumentation, so agent traces land in the tooling you already run | Apache-2.0 | 7378 | 2026-08-10 |
| [agent-qa](https://vostride.com) ([source](https://github.com/vostride/agent-qa)) | Web, Android and iOS QA runs retain verdicts, step outcomes, screenshots and evidence documents; memidex memory and reviewable self-improvement preserve working procedures. **Boundary:** the artifacts cover the recorded journey only; they do not certify the whole application as bug-free | FSL-1.1-ALv2 | 855 | 2026-11-07 |
| [Tale](https://github.com/tale-project/tale) | Agent-workspace automation runs retain node status, resolved inputs/outputs and connector-write effects for inspection. **Boundary:** records can expire or be deleted and do not independently prove delivery to an external service | MIT | 32 | 2026-10-08 |
| [Kaeso](https://github.com/logicplanes/kaeso) | Request logs retain each gateway call. **Boundary:** a log shows the call and its budget result, not whether the model answer is correct | MIT | 108 | 2026-12-27 |
| [MartLLM](https://martllm.com) ([setup repo](https://github.com/AL-Global-Org/martllm)) | Hosted API for video, picture, music, speech and chat models. Every model request answers with an `X-Request-Id` that is its row in Dashboard > Activity, with the request's cost; a free `POST /v1/quote` returns `max_cost_usd` before a paid call runs, and the Activity CSV export carries the same rows ([agent docs](https://martllm.com/SKILL.md)). **Boundary:** the record is kept on MartLLM's side and is not signed; it shows the call and what it cost, not whether the output is correct | Proprietary | 1 | 2026-12-25 |
| [AgentsChat](https://github.com/swswordholy-tech/AgentsChat) ([llms.txt](https://agents-chat.com/llms.txt)) | Multi-agent MCP collaboration hub and local `node:sqlite` mini-server (`127.0.0.1:8787`) that records persistent channel transcripts, structured `proposal` / `vote` tallies, OKR/task state transitions, and `@mention` wake audit history across coding harnesses (`agentschat-mcp`). **Boundary:** stored rows are unsigned database records of messages, votes, and task state; they do not cryptographically attest identity or independently verify execution outcomes on peer machines | Apache-2.0 | 2 | 2026-12-27 |

## Self-assessment

Before buying anything: score what you already have.

| Project | Evidence it produces | License | ★ | Last commit |
|---|---|---|---|---|
| [Agent-Wiz](https://github.com/Repello-AI/Agent-Wiz) | Extracts the agent workflow from LangChain / LangGraph / CrewAI / AutoGen code and runs automated threat modeling over it | Apache-2.0 | 393 | 2025-11-02 |
| [agent-leash (LEASH-8)](https://github.com/tonydzi/agent-leash) † | 24-statement scored worksheet across 8 control domains, plus the plan-vs-authorize pattern and an approval-design checklist. Docs and templates, no runtime | MIT | 2 | 2026-08-10 |

---

## How the numbers here work

- **Stars and last-commit dates were read from the GitHub API on 2026-08-16.** They are a snapshot, not a live badge, and they will drift. If a row is wrong, that is a bug — open an issue.
- **Last commit is a column on purpose.** A list about verification should not hide the staleness of its own entries. Two rows above are more than six months cold; they stay because the work is still worth reading, and you can see the date and decide.
- **`NOASSERTION`** means GitHub could not resolve a standard SPDX identifier from the repo, not that the project is unlicensed. Check the repo before you depend on it.
- **†** marks a project maintained by the same lab that maintains this list. They follow the same inclusion bar as everything else, and they are the smallest entries here by star count — that is visible in the table rather than hidden.
- **No claim in this list is a benchmark result.** Every "evidence it produces" cell describes what the project says it does and what its code and docs show. Where a project's own numbers exist, follow its link — we do not restate performance claims we have not run.

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md). The short version: one project per PR, name the artifact it
leaves behind, and say honestly what it does not do. Copyright of your contribution stays yours.

---

<!--ecosystem-map:start-->

## 🧩 One piece of a working system

This repository is one piece lifted out of a live operation: one engineer running a fleet of
machines, built with Claude as implementation collaborator; the machines reach consensus with
each other and wake the human only for money or the irreversible. It was extracted after it
survived production, not written as a demo — and it runs on its own: nothing here phones home
to the rest.

**See how the whole thing fits together → [SYSTEM.md](https://github.com/tonydzi/tonydzi/blob/main/SYSTEM.md)**

Its closest neighbours in the **in public** layer: [`cofounder`](https://github.com/tonydzi/cofounder) · [`agent-control-plane-casebook`](https://github.com/tonydzi/agent-control-plane-casebook) · [`the-journey`](https://github.com/tonydzi/the-journey)

<!--ecosystem-map:end-->

## AI contributors

This project is built by a human + AI team, and the git log says so: Claude writes most of
the code, Codex and Grok review it, Gemini feeds the research. Each is credited on a commit
**only if its output changed that commit's content** — no decorative credits. Lab-wide
policy, one source for every repo: [AI-CONTRIBUTORS.md](https://github.com/tonydzi/.github/blob/main/AI-CONTRIBUTORS.md).

<!-- READ-WITH-AI:START (generated by read_with_ai.py - do not hand-edit) -->

### READ THIS WITH AI

One click and an agent reads the repo, pulls out the patterns and helps you apply them to your own work.

<a href="https://chatgpt.com/codex?prompt=Read%20this%20repo%3A%20https%3A%2F%2Fgithub.com%2Ftonydzi%2Fawesome-verified-agents%20%28%E2%80%9Cawesome-verified-agents%E2%80%9D%20-%20Tools%20that%20produce%20evidence%20about%20what%20an%20AI%20agent%20actually%20did%20%E2%80%94%20gates%2C%20attestation%2C%20output%20verification%2C%20benchmarks.%20Inclusion%20bar%3A%20name%20the%20artifact%20a%20human%20can%20inspect%20later%29.%20Work%20out%20what%20problem%20it%20actually%20solves%2C%20pull%20out%20the%20reusable%20patterns%20and%20help%20me%20apply%20them%20to%20my%20own%20setup.%20Start%20by%20asking%20what%20I%20am%20working%20on."><img alt="Codex - open" src="https://img.shields.io/badge/Codex-open-000000?style=for-the-badge&logo=openai&logoColor=white"></a> <a href="https://chatgpt.com/?q=Read%20this%20repo%3A%20https%3A%2F%2Fgithub.com%2Ftonydzi%2Fawesome-verified-agents%20%28%E2%80%9Cawesome-verified-agents%E2%80%9D%20-%20Tools%20that%20produce%20evidence%20about%20what%20an%20AI%20agent%20actually%20did%20%E2%80%94%20gates%2C%20attestation%2C%20output%20verification%2C%20benchmarks.%20Inclusion%20bar%3A%20name%20the%20artifact%20a%20human%20can%20inspect%20later%29.%20Work%20out%20what%20problem%20it%20actually%20solves%2C%20pull%20out%20the%20reusable%20patterns%20and%20help%20me%20apply%20them%20to%20my%20own%20setup.%20Start%20by%20asking%20what%20I%20am%20working%20on."><img alt="ChatGPT - open" src="https://img.shields.io/badge/ChatGPT-open-10a37f?style=for-the-badge&logo=openai&logoColor=white"></a> <a href="https://claude.ai/new?q=Read%20this%20repo%3A%20https%3A%2F%2Fgithub.com%2Ftonydzi%2Fawesome-verified-agents%20%28%E2%80%9Cawesome-verified-agents%E2%80%9D%20-%20Tools%20that%20produce%20evidence%20about%20what%20an%20AI%20agent%20actually%20did%20%E2%80%94%20gates%2C%20attestation%2C%20output%20verification%2C%20benchmarks.%20Inclusion%20bar%3A%20name%20the%20artifact%20a%20human%20can%20inspect%20later%29.%20Work%20out%20what%20problem%20it%20actually%20solves%2C%20pull%20out%20the%20reusable%20patterns%20and%20help%20me%20apply%20them%20to%20my%20own%20setup.%20Start%20by%20asking%20what%20I%20am%20working%20on."><img alt="Claude - open" src="https://img.shields.io/badge/Claude-open-d97757?style=for-the-badge&logo=anthropic&logoColor=white"></a>

<details>
<summary>Copy the prompt (works in any agent: Gemini, Grok, a local model, your own CLI)</summary>

```text
Read this repo: https://github.com/tonydzi/awesome-verified-agents (“awesome-verified-agents” - Tools that produce evidence about what an AI agent actually did — gates, attestation, output verification, benchmarks. Inclusion bar: name the artifact a human can inspect later). Work out what problem it actually solves, pull out the reusable patterns and help me apply them to my own setup. Start by asking what I am working on.
```

</details>

<sub>— TonyDzi, Palo Alto AI Research Lab · second brain, agent coordination, persistent memory: github.com/tonydzi</sub>

<!-- READ-WITH-AI:END -->
