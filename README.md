# Knowz CLI

`knowz` is the command-line client for Knowz. Connect to Knowz Cloud, your selfhosted instance or another compatible Knowz endpoint; work with knowledge, vaults, files and agent memory from the terminal; and start a local Knowz on your own machine with `knowz up`. This page describes CLI 0.5.45.

## Requirements

- Docker with Compose 2.20 or later for `knowz up`, already running on your machine. Use Docker Desktop on macOS or Windows, or Docker Engine with the Compose plugin on Linux.
- Node.js 22 or later, only if you install with npm. The install scripts and native installers bundle Node.js.

## Install

macOS and Linux:

```sh
curl -fsSL https://raw.githubusercontent.com/knowz-io/knowz-cli/main/install.sh | sh
```

This installs into `~/.knowz/cli/<version>` and links `knowz` into `~/.local/bin` (add that to your `PATH` if it is not there). Pin a version with `curl -fsSL https://raw.githubusercontent.com/knowz-io/knowz-cli/main/install.sh | sh -s -- --version 0.5.45`; use `--prefix /absolute/path` for an isolated installation.

Windows (PowerShell 5.1 or 7, x64):

```powershell
irm https://raw.githubusercontent.com/knowz-io/knowz-cli/main/install.ps1 | iex
```

This installs into `%LOCALAPPDATA%\Knowz\cli\<version>` and adds `%LOCALAPPDATA%\Knowz\bin` to your user `PATH`; no administrator rights are needed. Open a new terminal afterwards. Pin a version with `& ([scriptblock]::Create((irm https://raw.githubusercontent.com/knowz-io/knowz-cli/main/install.ps1))) -Version 0.5.45`. Windows on ARM: use npm.

Both scripts select the newest release, download the archive for your platform and refuse to install anything that does not match `SHA256SUMS`.

npm, on any platform with Node.js 22 or later:

```sh
npm install -g @knowzai/cli
```

Check the result with `knowz --version`.

Open the interactive menu with `knowz --profile personal` or `knowz --profile=personal`. Menu actions use that profile until you exit. Your saved default stays the same.

## Start

```sh
knowz up
```

Asks which Knowz you want, then the browser guides configuration, first sign-in and connecting the CLI:

- **Knowz Self-Hosted (the default; free, open source)** — no account, license or GitHub membership. Without an AI provider you can store and browse knowledge; AI answers need a configured provider.
- **Knowz Platform (license required)** runs locally once a license is active on this computer. Run `knowz activate` first and approve the code at https://app.knowz.io/link, or activate it on the setup page. `knowz up` checks the license before it downloads anything. The linked account authorizes private image downloads from pull.knowz.io. Check your account for any trial end date, payment terms and renewal price. Offline license validity does not extend a trial.

Skip the question with `knowz up --edition selfhosted`, or `knowz up --edition portable` after `knowz activate`. Scripts and CI runs (no terminal, `--json` or `--yes`) start Self-Hosted unless `--edition` is given.

**Portable eligibility.** Ask Knowz to assign a Portable license to the email you use for activation. Knowz Cloud Free and Professional, legacy Free and Basic, Standard and higher plans, and all trials require a separate Portable license. Paying an invoice does not activate Portable. [Request a Portable license](https://app.knowz.io/settings/installations) and check the signed-in email. Once approved, run `knowz activate` and retry `knowz up --edition portable`.

**Cloud costs.** On Knowz Cloud Free, Professional billing starts automatically if managed cloud usage stays above 50 GB or 1,000 live knowledge entries for 72 hours. Returning within both limits during that period cancels the switch. Monthly prices are USD 20 per tenant, USD 5 per active full member and USD 0.04 per GB of all managed storage. Local Portable storage is separate.

**First Portable answer.** Approving Cloud AI is separate from linking the installation. Choose Knowz Cloud only if you want prompts and content for enrichment sent to the cloud. Model tests and usage consume metered credit. Choose **Refresh balance** or open [Cloud AI settings](https://app.knowz.io/settings/cloud-ai). Claim starter credit if offered and confirm the balance and expiry. Allow time for usage to settle.

After setup, open the printed local URL. Sign in with the local owner credentials you set during setup. The CLI checks service health. If the app asks for a tenant license, the installation owner can review the assignment on that screen.

Upload a short synthetic text file to a test vault, wait for indexing, then ask a question about a fact in that file. Open the citation and check it leads to the source. Remove the test file when finished.

`knowz down` stops a runtime and keeps its data.

## Search a Web Git Sync project

Sign in with `knowz login` and let the first sync in Knowz Web finish. In the matching checkout, try `knowz search "retryBudget" --explain` with a name from your project. Add `--vault "$VAULT_ID"` if a different vault is selected.

The first search can use the cloud while the CLI prepares a local copy. A strong match returns immediately from your device. For weaker matches the CLI searches locally and online in parallel. Searches can trigger background updates after a minute.

On eligible ordinary vaults the CLI stores **readable text from the whole vault** in private plaintext files on this device. Offline access expires within five minutes of the last access check. Expiry leaves the files on disk. To prevent automatic copies, set `KNOWZ_GIT_LOCAL_SEARCH=off` before signing in or searching. To remove a copy, run `knowz sync cache --clear --vault "$VAULT_ID"` before changing credentials.

## Find a source or ask for a summary

Start with `knowz search` if you or your coding agent can answer from the evidence. To look up a source in Ask or Chat, set `VAULT_ID` to the UUID of a synced vault. Replace the example identifier with one from that vault.

```sh
knowz ask "Find holdMinutes" --vault "$VAULT_ID" --explain
knowz chat "Summarize room holds" --vault "$VAULT_ID" --explain
knowz chat --vault "$VAULT_ID"
knowz knowledge get "$ITEM_ID" --vault "$VAULT_ID" --cache-only --content
```

- **Direct lookup** — A current, strong match can return labeled excerpts and source IDs immediately, with no model call. Ask needs an explicit vault for automatic local lookup. Ordinary unscoped Ask still spans accessible vaults online. Chat uses the selected project or profile default when available. A cold lookup can use the server while a worker checks eligibility and builds the same private index as Search.
- **Generated answer** — Summaries, explanations and unresolved questions use the hosted service when allowed. `source=hybrid` means the CLI also found related local items. They appear separately as `localMatches` in JSON. The service gets the question and prior hosted conversation. The CLI keeps local turns and passages out of that history. Name the topic again when moving from a local excerpt to a hosted summary.
- **Choose a route** — `--cloud` requests generation directly. `--cache-only` shows excerpts from a current snapshot without a network request, refresh or AI. Private projects keep queries local and can refresh the vault in the background. Explicit generation options such as Chat modes, spoken output and personas require hosted access.
- **Open a source** — In interactive Chat, including the menu, use `/sources`, then `/open 1` for the first item in the current vault snapshot. `/reset` clears the list. From the shell, set `ITEM_ID` to the item UUID. Cached reads include text and basic metadata. Fetch live details before editing.

## Native installers

Native packages include Node.js. The macOS packages are signed and notarized. The Windows MSI is unsigned. Use npm on Windows if you need an alternative. See release.json for each artifact.

| Platform | Download |
| --- | --- |
| Linux x64 | [Archive](https://github.com/knowz-io/knowz-cli/releases/download/v0.5.45/knowz-cli-v0.5.45-linux-x64.tar.gz) |
| Linux ARM64 | [Archive](https://github.com/knowz-io/knowz-cli/releases/download/v0.5.45/knowz-cli-v0.5.45-linux-arm64.tar.gz) |
| macOS Intel | [Installer](https://github.com/knowz-io/knowz-cli/releases/download/v0.5.45/knowz-cli-v0.5.45-darwin-x64.pkg) · [Archive](https://github.com/knowz-io/knowz-cli/releases/download/v0.5.45/knowz-cli-v0.5.45-darwin-x64.tar.gz) |
| macOS Apple Silicon | [Installer](https://github.com/knowz-io/knowz-cli/releases/download/v0.5.45/knowz-cli-v0.5.45-darwin-arm64.pkg) · [Archive](https://github.com/knowz-io/knowz-cli/releases/download/v0.5.45/knowz-cli-v0.5.45-darwin-arm64.tar.gz) |
| Windows x64 | [Installer](https://github.com/knowz-io/knowz-cli/releases/download/v0.5.45/knowz-cli-v0.5.45-win32-x64.msi) · [Archive](https://github.com/knowz-io/knowz-cli/releases/download/v0.5.45/knowz-cli-v0.5.45-win32-x64.tar.gz) |

## Verify

Every asset is listed in [SHA256SUMS](https://github.com/knowz-io/knowz-cli/releases/download/v0.5.45/SHA256SUMS). For example, from the download folder:

```sh
grep 'knowz-cli-v0.5.45-darwin-arm64.pkg$' SHA256SUMS | shasum -a 256 -c -   # Linux: sha256sum -c -
```

On Windows, compare `(Get-FileHash .\knowz-cli-v0.5.45-win32-x64.msi -Algorithm SHA256).Hash` with its line in `SHA256SUMS`. [release.json](https://github.com/knowz-io/knowz-cli/releases/download/v0.5.45/release.json) records exact compatibility, image digests and per-artifact signing status.

## Platform notes

- Self-Hosted images run natively on x64 and ARM64. Portable platform images run natively on ARM64 when dual-architecture images are published for a release; for amd64-only portable releases, Apple Silicon and ARM64 Linux hosts require emulation (so first start is slower).
- Windows needs Docker Desktop with Linux containers on the WSL 2 backend. Windows-containers mode cannot run Knowz.
- Linux needs Docker Engine with the Compose plugin (`docker compose version`).
- Installer checks alone do not certify every Docker Desktop or Podman environment.

## Upgrade and uninstall

To upgrade, rerun the install command: the new version installs beside the old one and the `knowz` launcher moves to it. With npm, run `npm install -g @knowzai/cli@latest`. That updates the CLI. To upgrade Knowz itself, run `knowz upgrade`: it finds the latest approved release, saves an encrypted backup, upgrades and checks the result. Both editions encrypt new backups. Enter a hidden passphrase at the prompt, or supply `KNOWZ_BACKUP_PASSPHRASE` through the process environment for automation. Store the passphrase separately for recovery.

Uninstalling keeps runtime data, credentials and profiles unless you ask to purge a runtime:

- Script install, macOS/Linux: `sh ~/.knowz/cli/<version>/uninstall.sh` (add `--purge --edition selfhosted --name <name>` to destroy that runtime first).
- Script install, Windows: `powershell -ExecutionPolicy Bypass -File "$env:LOCALAPPDATA\Knowz\cli\<version>\uninstall.ps1"` (add `-Purge -Edition selfhosted -Name <name>`).
- macOS package: `sudo /usr/local/lib/knowz-cli/uninstall.sh`. Windows MSI: Settings → Apps. npm: `npm uninstall -g @knowzai/cli`.

## Agent skills

### Connect a coding assistant

For authorized research, try `knowz search "mobile architecture" --research --explain --json` (CLI 0.5.24+). In a new workspace with no project restrictions this searches accessible vaults on the active profile, even with a profile default. Use `--vault ID` for a restricted scope or a focused follow-up. Respect project routes, offline settings, private data and agent consent. No setup or write permission is implied.

From a trusted checkout run `knowz repo agents` or choose **Settings → Project agent setup**. Select a vault, clients and either project guidance or verification reminders. Review the preview before applying. Claude Code, Codex, Gemini CLI, Antigravity and Cursor (Grok Build Agents Window) have native reminders. Grok Build terminal uses explicit search and verification. Review client trust, reopen your project and run `knowz repo agents doctor`. No automatic transcript uploads.

Preview without changing files with `knowz repo setup --vault VAULT_ID --agents codex,gemini --participation verify --dry-run`. Preview removal with `knowz repo agents remove --agents codex,gemini --dry-run`. Remove the preview flag to apply.

Download the [Claude skill](https://github.com/knowz-io/knowz-cli/releases/download/v0.5.45/knowz-cli-SKILL.md) or [Codex skill](https://github.com/knowz-io/knowz-cli/releases/download/v0.5.45/knowz-cli-codex-SKILL.md) for this CLI version. The inventory is generated from the same command manifest as the native and npm packages.

### See parallel work

After reading the owner brief, run `knowz resume --changes --profile "$PROFILE" --vault "$VAULT" --item "$ITEM"` in a terminal. Review the milestones and open changed sources in full. Type `reviewed` to keep your place, press Enter to check again or type `q` to quit and forget it. This reads on demand. For scripts, add `--json` and process each page separately.

With permission to report, start a run on an existing shared item. For example, run `knowz report start "Checking the login form" --vault "$VAULT" --item "$ITEM" --json`. Keep the returned run ID private to that session and pass it with `--run` on later reports.

Each report and heartbeat returns up to five other active or recently closed runs. For separate features, a trusted host can set `KNOWZ_SESSION_RELATED` to up to four comma-separated item IDs in the same vault. Each report writes only to its own item. When `parallel.partial` is true, check affected items before relying on the snapshot. A successful report does not need resending.

## Editions and source

[Knowz Self-Hosted](https://github.com/knowz-io/knowz-selfhosted-source) is available under Apache-2.0. It provides local knowledge, search, optional AI and MCP using your infrastructure. See its quickstart for setup, password recovery and encrypted backup/restore.

The Knowz Platform edition is proprietary. Check the Portable eligibility section above for qualifying plans and grants. New acquisition and updates are authorized by your Knowz account's plan; registry credentials alone do not authorize them. Private platform code and repository history are excluded from this channel.

## Reporting issues

[Open an issue](https://github.com/knowz-io/knowz-cli/issues) with your operating system, CLI version and redacted error output. Never attach credentials, license tokens or private environment files.
