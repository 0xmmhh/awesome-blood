# Contributing to Awesome Blood

Thank you for helping curate the **Blood** open-source ecosystem! This repository follows the [Awesome Manifesto](https://github.com/sindresorhus/awesome/blob/main/awesome.md) and maintains its catalog, `README.md`, and static web directory (`docs/index.html`) with pure Blood tooling (`src/main.blood`).

## Guidelines

Before submitting a project, please verify that it meets these criteria:

1. **Directly related to Blood**: The project must be written in Blood (`anomalyco/blood`), provide libraries/packages for Blood, offer editor/toolchain/build integration for Blood, or provide learning resources for Blood.
2. **Open-source and accessible**: Public repository with an OSI-approved license (or clear public documentation) and a meaningful README.
3. **Not a duplicate**: Search [`data/catalog.json`](data/catalog.json) first to confirm the repository is not already listed.
4. **Concise, objective description**: Keep descriptions factual, clear, free of hype, and ending with a period (`.`).
5. **One project per submission**: Makes reviewing and merging quick and clean.

## Option 1: Zero-Friction Issue Submission (Recommended)

You do not need to install Blood or fork the repository to submit a project:

1. Open a new [**Submit a Blood Project**](https://github.com/devswha/awesome-blood/issues/new?template=submit-project.yml) issue.
2. Fill in the **GitHub Repository** (`owner/repo` or full GitHub URL), select one of the **Category** options, and write a **Concise Description** ending with a period (`.`).
3. Submit the issue. Our pure-Blood GitHub Actions bot automatically:
   - Fetches live repository metadata via the GitHub API (`blood run -- submit`),
   - Sorts [`data/catalog.json`](data/catalog.json) and regenerates `README.md`,
   - Rebuilds the searchable static directory (`docs/index.html`) with `blood run -- site`,
   - Validates everything with `blood run -- check` and `blood test`, and
   - Opens a pull request linked to your issue for maintainer review!

## Option 2: Manual Pull Request

If you prefer to contribute directly via a pull request:

1. Fork this repository and clone your fork.
2. Install Blood (`curl -fsSL https://blood-lang.org/install.sh | sh`).
3. Add a project automatically via the pure-Blood CLI (recommended):
   ```sh
   blood run -- submit \
     --slug owner/your-project \
     --category libraries \
     --description "Concise one-sentence summary ending with a period."
   ```
   Or edit [`data/catalog.json`](data/catalog.json) manually and run `blood run -- render`.
4. Rebuild the static web directory and run the full verification suite:
   ```sh
   blood run -- site
   blood run -- check
   blood check
   blood lint
   blood test
   ```
5. Commit your changes (`data/catalog.json`, `README.md`, and `docs/index.html`) and open a pull request describing the project and why it is useful to Blood developers.

### Valid Category IDs

| Category ID | Title |
| --- | --- |
| `ai-agents` | AI, Machine Learning & Coding Agents |
| `ui-mobile` | UI Frameworks, Mobile & Desktop Apps |
| `browsers-web` | Browsers, Web Frameworks & Networking |
| `databases-data` | Databases, Storage & Data Engines |
| `graphics-media` | Graphics, Video, 3D & Creative Tools |
| `games-physics` | Games & Physics Engines |
| `systems-runtimes` | Systems, Compilers, VMs & Language Runtimes |
| `cli-tui` | Developer Tools, CLI & TUI |
| `libraries` | Libraries & Packages |
| `editors-packaging` | Editors, Language Tooling & Nix Packaging |
| `benchmarks-verification` | Benchmarks, Verification & Formal Proofs |
| `awesome-registries` | Registries, Directories & Awesome Lists |

## Show Off Your Listing

Once your project is listed in Awesome Blood, feel free to add the badge to your repository's `README.md`:

```markdown
[![Mentioned in Awesome Blood](https://awesome.re/mentioned-badge.svg)](https://github.com/devswha/awesome-blood)
```

[![Mentioned in Awesome Blood](https://awesome.re/mentioned-badge.svg)](https://github.com/devswha/awesome-blood)

## Maintaining & Syncing Ecosystem Data

Maintainers (and the nightly GitHub Action) refresh live star counts, toolchain pins, star deltas (`data/history.json`), `README.md`, and `docs/index.html` automatically using:

```sh
blood run -- sync
blood run -- site
blood run -- check
```

To discover newly popular Blood projects on GitHub not yet in the catalog:

```sh
blood run -- discover --min-stars 10
```
