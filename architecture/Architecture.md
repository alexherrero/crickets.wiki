<!-- mode: index -->
# Architecture

Crickets is a toolkit of composable plugins for Claude Code and Antigravity. Its architecture is the machinery that builds those plugins, lets them compose, and lets them reach into AgentM — the capabilities themselves come after.

![High-level crickets architecture: a primitive is authored once in src/, the build system composes it and generates a native plugin for Claude Code and Antigravity, the plugins compose via the enhances config, and a one-way bridge reaches into the AgentM substrate of memory, opinions, and personas when AgentM is installed](https://raw.githubusercontent.com/wiki/alexherrero/crickets/architecture/diagrams/crickets-architecture.svg)

## The architecture

Underneath the plugins, crickets is four systems:

- **The build system** — every primitive is authored once; the build composes it and generates a native plugin, and a check fails if the generated copies ever drift from the source. → [Build & distribution](Build-And-Distribution) · [design](https://github.com/alexherrero/crickets/blob/main/wiki/designs/crickets-build-system.md)
- **Per-host generation** — the build targets each host's surface, so the same primitive lands correctly in Claude Code and in Antigravity. → [Host adapters](Host-Adapters)
- **The `enhances` config** — a manifest model that lets one plugin add to another when both are installed, without either reaching into the other's code. → [Customization model](Customization-Model) · [design](https://github.com/alexherrero/crickets/blob/main/wiki/designs/crickets-composition.md)
- **Reaching into AgentM** — a one-way bridge crickets uses to find and use AgentM's memory, opinions, and personas when AgentM is installed, and to skip gracefully when it isn't. → [Harness interface](Harness-Interface) · [design](https://github.com/alexherrero/crickets/blob/main/wiki/designs/crickets-composition.md)

Crickets stands on the AgentM substrate; see [AgentM's architecture](https://github.com/alexherrero/agentm/wiki/Architecture) to read more about what's underneath.

## The plugins available

The capabilities crickets ships — built, generated, and composed by the systems above:

- [Development-lifecycle](https://github.com/alexherrero/crickets/blob/main/wiki/designs/crickets-development-lifecycle.md) — the dev loop: plan, work, review, release, and the rest of a feature's life.
- [Code review](https://github.com/alexherrero/crickets/blob/main/wiki/designs/crickets-code-review.md) — adversarial review of a change: assume there's a bug and prove otherwise.
- [Design](https://github.com/alexherrero/crickets/blob/main/wiki/designs/crickets-design.md) — writing design docs at the right size, from a quick sketch to a full architecture.
- [Developer safety](https://github.com/alexherrero/crickets/blob/main/wiki/designs/crickets-developer-safety.md) — the safety net for an autonomous session: stop/redirect controls, a recoverability check, auto-saved work.
- [Wiki](https://github.com/alexherrero/crickets/blob/main/wiki/designs/crickets-wiki.md) — keeping the docs true to the code, in your house voice.
- [GitHub projects](https://github.com/alexherrero/crickets/blob/main/wiki/designs/crickets-github-projects.md) — mirroring your plans and progress onto a GitHub board, one way.
- [Maintenance](https://github.com/alexherrero/crickets/blob/main/wiki/designs/crickets-maintenance.md) — keeping a shipped codebase healthy: dependency repair, security patches, tech-debt tracking.
- [Conventions](https://github.com/alexherrero/crickets/blob/main/wiki/designs/crickets-conventions.md) — the house standards for testing, releasing, docs, and more, kept in one place.
- [Token audit](https://github.com/alexherrero/crickets/blob/main/wiki/designs/crickets-token-audit.md) — measuring what a session costs, with a live meter.
- [Privacy](https://github.com/alexherrero/crickets/blob/main/wiki/designs/crickets-privacy.md) — keeping secrets and personal data out of what gets committed or shared.
- [Research](https://github.com/alexherrero/crickets/blob/main/wiki/designs/crickets-research.md) — bringing in what the agent hasn't seen: codebase search, web lookups, scheduled learning *(designed, not yet built)*.
- [Diagnostics](https://github.com/alexherrero/crickets/blob/main/wiki/designs/crickets-diagnostics.md) — analyzing failures and suggesting what went wrong; it diagnoses, it doesn't fix *(designed, not yet built)*.
- [Reporting](https://github.com/alexherrero/crickets/blob/main/wiki/designs/crickets-reporting.md) — the operator-facing digest of what autonomous work did *(designed, not yet built)*.
- [Obsidian vault](https://github.com/alexherrero/crickets/blob/main/wiki/designs/crickets-obsidian-vault.md) — keeps the vault in a synced folder.
- [vault-git](https://github.com/alexherrero/crickets/blob/main/wiki/designs/crickets-vault-git.md) — how the vault's history and off-device backup run today, outside crickets *(plugin closed, not needed)*.

## Recent changes

> [!NOTE]
> **Latest: the design set is complete and published ([v3.23.0](https://github.com/alexherrero/crickets/releases/tag/v3.23.0), 2026-07-01).** Every plugin now has a combined Architecture + Reference page, and each decision lives in its design's own history — the standalone ADR model is retired. See [Designs](https://github.com/alexherrero/crickets/blob/main/wiki/designs/Designs.md) for the full set.
