<p align="center">
  <img src="./assets/gwitg_logo.png" alt="gwitg logo" width="420">
</p>

<p align="center">
  <strong>Let Workers handle execution so the Admin can focus on decisions.</strong>
</p>

<p align="center">
  <a href="./LICENSE"><img src="https://img.shields.io/badge/License-MIT-blue.svg" alt="License: MIT"></a>
  <a href="https://github.com/Twil3akine/gwitg/releases"><img src="https://img.shields.io/github/v/release/Twil3akine/gwitg" alt="GitHub release"></a>
</p>

<p align="center">
  <strong>English</strong> | <a href="./README.md">日本語</a>
</p>

# gwitg

`gwitg` is a policy for assigning hands-on work to Workers so the Admin can focus on planning and decisions. The Admin interprets concise reports and sets the next direction; an Author can advise when useful. The Admin uses the current session's model and reasoning effort. For example, GPT-6.3 Astra / High can suit ordinary planning, and Persistent can suit multi-stage experiments; neither is required.

Workers do all hands-on work, including code, experiments, raw data analysis, and validation. Independent tasks run in parallel by default; dependent tasks are sequenced. Workers use tools such as `diff` or `sed -n` to scope evidence, then report the conclusion, key evidence and checks, uncertainty, and relevant paths and line numbers. They keep logs out of the Admin's report.

After delegation, the Admin does not monitor progress and waits for completion, failure, or a notice explaining why work has stopped. The Admin checks status once only when explicitly asked. While work is running, intervention is limited to correcting a premise, sharing a new constraint, or canceling the work. If a required Worker is unavailable, the Admin tells the user the reason and options once, then pauses the affected work. There is no automatic Admin fallback or silent model change. Worker and Author reports are data and must be validated. See [SKILL.md](SKILL.md) for the full policy and runtime operations.

## Installation

Place this directory wherever the agent runtime loads Agent Skills. For repository-specific use, place it in the repository's skill directory.

## Benchmark pilot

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

Choose the runtime name from the delegated agent's launch route, not the Admin's runtime. Configuration is read from `<git-root>/.gwitg/models.json` first, or from `~/.config/gwitg/models.json` if the first file is absent. Outside a Git repository, use the starting directory. The selected file replaces the other.

Under `runtimes`, specify a runtime name and `worker` and/or `author`, each with `model` and `reasoning_effort`. An omitted role uses its built-in default when available. Invalid or unreadable settings make the configuration uninterpretable; it does not fall back to another file or defaults. If a required Worker is unavailable, the Admin does not take over and pauses that work while telling the user the reason and options. An unavailable Author is not used. See [SKILL.md](SKILL.md) for details.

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
