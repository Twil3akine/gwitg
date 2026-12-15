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
