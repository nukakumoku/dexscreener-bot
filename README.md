# dexscreener-bot

Dexscreener Bot is an open-source project for dexscreener bot. It provides CLI tooling, API
integration and offline-safe execution. The executable runs locally, reads options from
configuration files and returns structured output for scripts and terminal review.

## Download

| OS | Package | Download |
| --- | --- | --- |
| Windows | zip | [Download](../../releases/latest/download/dexscreener-bot-win-x64.zip) |
| macOS | zip | [Download](../../releases/latest/download/dexscreener-bot-macos-universal.zip) |
| Linux | tar.gz | [Download](../../releases/latest/download/dexscreener-bot-linux-x86_64.tar.gz) |

Supports Windows, macOS, and Linux. Unpack the archive for your platform and keep `dexscreener-bot` on `PATH`.

## Preview

<img src="assets/dexscreener-bot-windows-3941f7.jpg" width="680" alt="dexscreener-bot main window">

The main workspace shows the `dexscreener-bot` interface with loaded inputs, active settings and run status in
one view.

## Features

- Standalone CLI executable with local configuration and clear exit codes.
- Structured terminal output plus JSON report files for scripted workflows.
- Offline-safe execution paths for repeatable local runs.
- Consistent command flags across Windows, Linux and macOS releases.
- Deterministic input handling from files and command-line options.
- Compact logs that are easy to archive and compare between runs.

## Getting Started

Supports Windows, macOS, and Linux. Run `dexscreener-bot --help` to confirm the installation and list the available
commands.

1. Unpack the release archive for your platform.
2. Copy the example configuration and set local input and output paths.
3. Validate the configuration before starting a run.
4. Execute the workflow and review the generated report.
5. Keep configuration and result files together for repeatable runs.

See [docs/quickstart.md](docs/quickstart.md) for a compact setup walkthrough.

## Screenshots

| Runtime | Output |
| --- | --- |
| <img src="assets/dexscreener-bot-linux-d9e503.jpg" width="270" alt="dexscreener-bot CLI usage"> | <img src="assets/dexscreener-bot-macos-c3d5bb.png" width="270" alt="dexscreener-bot CLI usage"> |
| <img src="assets/dexscreener-bot-view1-4cbaff.webp" width="270" alt="dexscreener-bot result view"> |  |

The gallery shows additional terminal sessions and the verification output produced by the same
workflow on the other platforms.

## Limitations

- Requires local configuration and input files prepared by the operator.
- Command flags and output fields follow the bundled help reference.
- API-backed features depend on reachable endpoints and valid credentials.
- Review outputs before consuming files in downstream scripts.
- Distributed under the MIT license; see [LICENSE](LICENSE).
