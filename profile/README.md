<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/FieldmouseWorks/.github/main/profile/assets/banner-dark.png">
    <img src="https://raw.githubusercontent.com/FieldmouseWorks/.github/main/profile/assets/banner-light.png" alt="Fieldmouse Works: a field mouse on a rock looking up into a shaft of light. Open tools for closed systems." width="520">
  </picture>
</p>

<p align="center">
  <a href="https://fieldmouseworks.com">Website</a> ·
  <a href="#projects">Projects</a> ·
  <a href="#principles">Principles</a> ·
  <a href="#get-involved">Get involved</a>
</p>

Fieldmouse Works builds open-source software for ecosystems that are expensive, restrictive, or difficult to leave. You should be able to run the software, understand how it behaves, move your data, and keep operating on your own terms.

Built and maintained by **[Peter Permenter](https://github.com/TusanHomichi)**. The repositories here are built by AI coding agents working under his direction—architecture, specs, workspace rules, deterministic verification gates, signed provenance, and undoable NixOS infrastructure—with the infrastructure itself open-sourced in [Conary](https://github.com/FieldmouseWorks/Conary) and [burrow](https://github.com/FieldmouseWorks/burrow). Current work focuses on provenance and reversibility for agent-written code, undoable NixOS hosts, proven upgrade paths for legacy Linux machines, and open self-hosted software for emergency communications.

## Projects

### [Conary](https://github.com/FieldmouseWorks/Conary) · signed provenance ledger for code that agents write

Every change carries why it exists, who made it, and what proved it, layered on top of plain git and GitHub.

- **Every pull request, recorded.** `cn` keeps an append-only, signed op log of every PR on a machine's repositories: its intent, its authoring session, its class, every pushed head, its attested evidence, and where it landed.
- **`why` from anywhere.** `cn why FILE:LINE` names the change, task, session, and evidence that brought a line onto trunk, from the ledger or from `refs/notes/conary` git notes in any fresh clone.
- **Reversible without rewriting history.** `cn undo` reverts a single PR, every change one agent session landed across repositories, or everything since a point in time—always as a new change.
- **Tamper-evident & agent-legible.** The ledger is anchored at a ref on GitHub so a log that loses ops is refused (`cn verify`). `conaryd` serves the ledger read-only over a Unix socket, `conary-mcp` exposes it to agents as MCP tools, and `gate-reuse` serves verified CI check lookups.

**Status:** active development. Recording (`cn init`/`sync`/`ingest`/`backfill`/`verify`), `cn why`, `cn search`, `cn class`, `cn policy`, `cn undo`, `cn attest`, `conaryd`, `conary-mcp`, `gate-reuse`, and standalone Linux setup work today. MIT.<br>
[Repository](https://github.com/FieldmouseWorks/Conary) · [Standalone setup](https://github.com/FieldmouseWorks/Conary/blob/main/docs/standalone.md) · [Canon](https://github.com/FieldmouseWorks/burrow/blob/main/docs/CANON.md)

### [burrow](https://github.com/FieldmouseWorks/burrow) · NixOS modules and shared tooling for a self-operating, undoable host

Pair an interactive development host with a layered safety net and shared CI infrastructure, so coding agents can work freely because nearly everything they do is undoable.

- **Undo instead of prompts.** `burrow.undo` delegates ZFS `@pre-*` snapshot rights and prunes old snapshots so mistakes on disk are cheap to reverse.
- **System changes that revert themselves.** `burrow.switch` puts a new NixOS generation live without making it the boot default; unless confirmed (`HOST-confirm`), it reverts automatically. `HOST-boot` gives a new kernel a single GRUB trial boot and falls back if it hangs.
- **Encrypted backups, health & OOM protection.** Off-site encrypted ZFS-snapshot backups via restic + rclone with daily verification and restore drills (`burrow.backup`), hardware watchdog and `systemd-oomd` (`burrow.ops`), host healthchecks (`burrow.health`, `burrow.heartbeat`), Hetzner out-of-band recovery (`burrow.robot`), and owner alerts (`burrow.notify`).
- **Shared build, browser & GitHub plumbing.** Signed Nix binary cache writable only by OIDC-attested CI jobs (`burrow.builds`), per-App GitHub installation-token broker (`burrow.github`), socket-activated webhook dispatcher (`burrow.events`), chrooted per-user `sccache` (`burrow.rustCache`), `heavy` build-slot queue and `burrow-eval-reserve` (`burrow.cpu`), on-demand signed-in Chromium via Playwright MCP and noVNC (`burrow.browser`), and Conary ledger integration (`burrow.ledger`).

**Status:** in daily use on one host; options may still move. MIT.<br>
[Repository](https://github.com/FieldmouseWorks/burrow) · [Canon](https://github.com/FieldmouseWorks/burrow/blob/main/docs/CANON.md) · [Example machine](https://github.com/FieldmouseWorks/burrow/blob/main/examples/minimal.nix)

### [wend](https://github.com/FieldmouseWorks/wend) · proven upgrade routes for old Linux machines

Upgrade a 2007 server to today, one release at a time, along a path someone already proved works.

- **A map, not a magic upgrader.** Small, reviewed fixes for the places where a plain release upgrade breaks, pinned into release-to-release routes. The machine's own package manager stays in charge.
- **Six routes so far:** Debian 4.0 etch (2007) to Debian 13, Ubuntu 14.04 to 26.04, and CentOS 4, 5, 7 and 8 to AlmaLinux 10, crossing yum to dnf and the /usr merge.
- **Every route carries evidence:** replays from scratch on test machines, with every health check green. Kernels, bootloaders and real reboots are tested separately in VMs.
- **No model at upgrade time.** A static Rust client (in progress) will snapshot before each hop and roll back if a check fails. When a hop breaks, a scrubbed gap report the user reviews feeds the next fix.

**Status:** early; the fix format may still change. MIT OR Apache-2.0.<br>
[Repository](https://github.com/FieldmouseWorks/wend) · [Spec](https://github.com/FieldmouseWorks/wend/blob/main/SPEC.md) · [Contributing](https://github.com/FieldmouseWorks/wend/blob/main/CONTRIBUTING.md)

### [Consolebook](https://github.com/FieldmouseWorks/consolebook) · training records for 911 centers

Self-hosted training records for 911 centers, with agency-owned data, designed and built by a working 911 dispatcher. `npm run demo` serves a throwaway installation full of invented records; the README has screenshots.

- **The training record, end to end.** Versioned programs, Daily Observation Reports, weekly summaries, task signoffs, and trainee histories, with assignment-scoped access.
- **Records you can defend.** Finalized records are immutable; corrections create amendments or successor versions. Acknowledgments, retention policies, and holds are built in.
- **Data you can take with you.** Record exports, trainee packets, and a complete installation export that carries everything except credentials, each of which verifies from the file alone.
- **Small enough to run yourself.** One executable and one data directory, installed with one command. Upgrades take a validated backup before any database migration.

**Status:** pre-alpha, [v0.3.0](https://github.com/FieldmouseWorks/consolebook/releases/latest), for development and evaluation only; never use real personnel data. AGPL-3.0-only.<br>
[Repository](https://github.com/FieldmouseWorks/consolebook) · [Install guide](https://github.com/FieldmouseWorks/consolebook/blob/main/docs/install.md) · [Roadmap](https://github.com/FieldmouseWorks/consolebook/blob/main/docs/roadmap.md) · [Contributing](https://github.com/FieldmouseWorks/consolebook/blob/main/CONTRIBUTING.md)

### [Callcraft](https://github.com/FieldmouseWorks/callcraft) · open 911 dispatcher training simulator

A free alternative to closed 911 dispatcher training simulators where the open scenario and rubric format is the product, so agencies keep ownership of their training content.

- **Open content layer.** Portable YAML scenarios, rubrics, and deterministic checklist scoring with evidence linked back to the call transcript.
- **Self-hosted runner & authoring UI.** Validator, text-mode runner, loopback web UI (`callcraft serve`), native Tauri desktop shell, and structured authoring against the same schema.
- **Swappable adapters.** Voice and model adapters sit behind the same open format and are configured locally.

**Status:** early development. MIT.<br>
[Repository](https://github.com/FieldmouseWorks/callcraft) · [Roadmap](https://github.com/FieldmouseWorks/callcraft/blob/main/docs/ROADMAP.md)

## Principles

- **Operate on your own terms.** Self-hosting, understandable deployments, and freedom from permanent vendor dependence are design priorities.
- **Make state and recovery explicit.** Inspectable behavior, durable records, useful exports, and reproducible recovery matter as much as the happy path.
- **Keep the claims honest.** Implemented features, experiments, and future plans stay clearly separated. Each project's README and status documents describe its actual readiness.

## Get involved

Start with the README and contribution guide of the project that interests you. Reproducible bug reports, documentation corrections, and feedback grounded in real workflows are welcome.

- **Conary & burrow:** reports from running them on machines and repositories outside the host they were built on are especially useful.
- **wend:** a gap report from a real upgrade that broke is the most useful contribution. Fixes come in as pull requests that CI replays.
- **Consolebook & Callcraft:** use invented examples only. Never submit real personnel records or operational data.

## Why the field mouse?

A small creature willing to take on something much larger than itself. That is a useful model for the work here: understand the closed system, then build the open door.

<sub>[fieldmouseworks.com](https://fieldmouseworks.com) ([source](https://github.com/FieldmouseWorks/website)) · [peter@fieldmouseworks.com](mailto:peter@fieldmouseworks.com) · Peter's hardware emulation crates and native game reconstructions live on his [personal profile](https://github.com/TusanHomichi).</sub>
