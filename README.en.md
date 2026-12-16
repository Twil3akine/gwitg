<p align="center">
  <img src="./assets/gwitg_logo.png" alt="gwitg logo" width="420">
</p>

<p align="center">
  <strong>Keep focused work local. Delegate substantial investigation and verification together.</strong>
</p>

<p align="center">
  <a href="./LICENSE"><img src="https://img.shields.io/badge/License-MIT-blue.svg" alt="License: MIT"></a>
  <a href="https://github.com/Twil3akine/gwitg/releases"><img src="https://img.shields.io/github/v/release/Twil3akine/gwitg" alt="GitHub release"></a>
</p>

<p align="center">
  <strong>English</strong> | <a href="./README.md">日本語</a>
</p>

# gwitg

Use `$gwitg` to let the current agent (Admin) decide how much work to delegate. The Admin keeps its model and reasoning effort. It uses the information already available to choose a mode, without a separate planning call.

| Mode | When to use it | Who verifies the result |
| --- | --- | --- |
| Direct | A known edit, a short lookup, or formatting supplied text | The Admin performs the work and checks it without launching a Worker. |
| Delegate | Finding a bug requires tracing code across a repository or examining long logs | One Worker investigates, implements and tests the fix, then returns concise evidence. |
| Orchestrate | Separate deliverables can proceed independently, or a consequential risk needs independent review | Workers check their own work. A fresh reviewer checks the specific risk when warranted or requested. |

You can specify a mode in the request, for example `$gwitg Direct` or `$gwitg Delegate`. Explicit requests to work alone, delegate or obtain independent review take priority. If a small edit expands into a larger investigation, the Admin considers delegating only the remaining work.

Workers keep raw logs at the source. The Admin evaluates the evidence, follows up on gaps and waits for completion notifications without polling. An optional Author can advise on consequential decisions. See [SKILL.md](SKILL.md) for the full policy.

## Follow-up work

If the user asks which tests passed, the Admin can answer from a current, verified report. For a new request, it chooses a mode again. A known one-line fix can stay with the Admin even if a Worker investigated the original problem.

For a substantial follow-up, the Admin prefers an authorized, idle Worker with current evidence from the same checkout. When the runtime supports resuming that Worker, the Admin sends only what changed and what to verify. The Worker checks for changes before relying on its previous results. Work already in progress is never duplicated.

If essential context is lost or stale, the Admin passes a new Worker the remaining goal, constraints, paths, verified state and outstanding checks. An independent reviewer gets the question and evidence to inspect without the previous verdict. When slots are scarce, the Admin retains essential facts in the session and releases the least relevant idle Worker first. Reuse depends on the runtime and does not guarantee memory across sessions.

## Installation

Place this directory wherever the agent runtime loads Agent Skills. For repository-specific use, place it in the repository's skill directory.

## Benchmark pilot

The pilot used the earlier policy that required delegation for all hands-on work. We have not benchmarked automatic mode selection yet.

We ran six Rust tasks from [SWE-bench Multilingual](https://www.swebench.com/multilingual) three times per configuration. Both configurations passed every test in all 18 runs. With gwitg and GPT-6 Luna, **estimated API cost fell by 41.8% and fixes took 2.04× as long in total**.

| Metric | GPT-6.3 Astra alone | Astra + gwitg (Luna) |
| --- | ---: | ---: |
| Runs passing all tests | 18/18 | 18/18 |
| Total estimated API cost (USD) | 8.03 | 4.67 |
| Cumulative Admin tokens | 5,572,665 | 3,427,423 |
| Total tokens including Workers | 5,572,665 | 11,600,790 |
| Total time to produce fixes | 29m 02s | 59m 12s |

The Admin used 38.5% fewer tokens. Total token usage increased, but Luna accounted for just 4.2% of the estimated cost. This comparison measures gwitg and the choice of Worker model together, so it cannot isolate the effect of gwitg alone.

<details>
<summary>Setup and measurement</summary>

We used Codex CLI 0.177.4 and [gwitg 84ff6f6](https://github.com/Twil3akine/gwitg/commit/84ff6f69f672b33012db429ae48e319d24e36a0f) on December 16, 2026. Both configurations used GPT-6.3 Astra (`persistent`) as Admin. The solo configuration prohibited delegation. The gwitg configuration assigned hands-on work to GPT-6 Luna (`high`).

- We tested `axum-682`, `axum-691`, `axum-734`, `tokio-4867`, `tokio-6838`, and `tokio-7139`. Each pair started from the same commit. We alternated which configuration ran first.
- Time includes waiting for Workers and excludes environment setup and post-submission grading. We counted each thread's cumulative usage once and applied the [standard API rates](https://developers.openai.com/api/docs/pricing/) for uncached input, cached input, and output on the test date. We did not measure savings in ChatGPT's weekly allowance.
- In the first gwitg run on `tokio-6838`, a verification Worker reported reading local SDK and Rust standard library sources outside the permitted scope. The table includes all runs. Excluding that pair from both configurations yields a 42.8% reduction in estimated API cost.

</details>

## Model settings

Built-in Worker and Author defaults are listed below.

| Launch route | Worker | Author |
| --- | --- | --- |
| `codex-native` | `gpt-6-luna` / `high` | `gpt-6.2-sol` / `high` |
| `codex-cli` (another runtime launches `codex exec`) | `gpt-6-luna` / `high` | `gpt-6.2-sol` / `high` |

Users may define the optional routes `agy-native` (Antigravity subagents) and `agy-cli` (`agy -p`). These are not built-in defaults. JSON configuration alone does not add launch support, so a route must support the selected model, effort, permissions, and passive completion notices.

## Runtime launch methods

Only delegated work needs launch settings.

Choose the runtime name from the delegated agent's launch route, not the Admin's runtime. Configuration is read from `<git-root>/.gwitg/models.json` first, or from `~/.config/gwitg/models.json` if the first file is absent. Outside a Git repository, use the starting directory. The selected file replaces the other.

Under `runtimes`, specify a runtime name and `worker` and/or `author`, each with `model` and `reasoning_effort`. An omitted role uses its built-in default when available. Invalid or unreadable settings make the configuration uninterpretable; it does not fall back to another file or defaults. If a required Worker is unavailable, the Admin does not take over and pauses that work while telling the user the reason and options. An unavailable Author is not used. See [SKILL.md](SKILL.md) for details.

```json
{
  "runtimes": {
    "codex-native": {
      "worker": {"model": "gpt-6-luna", "reasoning_effort": "high"},
      "author": {"model": "gpt-6.2-sol", "reasoning_effort": "high"}
    }
  }
}
```

## Repository layout

```text
gwitg/
├── assets/gwitg_logo.png
├── LICENSE
├── README.md
├── README.en.md
└── SKILL.md
```

- [SKILL.md](SKILL.md): delegation policy, model settings, and runtime reference

## Links

- [Releases](https://github.com/Twil3akine/gwitg/releases)
- [Issues](https://github.com/Twil3akine/gwitg/issues)
- [Agent Skills specification](https://agentskills.io/)
