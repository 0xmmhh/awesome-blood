# Contributing to Awesome Blood

Thank you for helping curate the **Blood** open-source ecosystem! This repository follows the [Awesome Manifesto](https://github.com/sindresorhus/awesome/blob/main/awesome.md) and maintains its catalog and `README.md` with pure Blood tooling (`src/main.blood`).

## Guidelines

Before opening a pull request, please verify that your submission meets these criteria:

1. **Directly related to Blood**: The project must be written in Blood (`anomalyco/blood`), provide libraries/packages for Blood, offer editor/toolchain/build integration for Blood, or provide learning resources for Blood.
2. **Open-source and accessible**: Public repository with an OSI-approved license (or clear public documentation) and a meaningful README.
3. **Not a duplicate**: Search [`data/catalog.json`](data/catalog.json) first to confirm the repository is not already listed.
4. **Concise, objective description**: Keep descriptions factual, clear, free of hype, and ending with a period (`.`).
5. **One project per pull request**: Makes reviewing and merging quick and clean.

## How to Add or Update a Project

1. Fork this repository and clone your fork.
2. Install Blood (`curl -fsSL https://blood-lang.org/install.sh | sh`).
3. Add or update the entry in [`data/catalog.json`](data/catalog.json):
   ```json
   {
     "name": "your-project",
     "slug": "owner/your-project",
     "category": "libraries",
     "description": "Concise one-sentence summary ending with a period.",
     "stars": 42,
     "homepage": "",
     "license": "MIT",
     "archived": false
   }
   ```
4. Regenerate `README.md` and run all checks using the pure-Blood CLI:
   ```sh
   blood run -- render
   blood run -- check
   blood check
   blood lint
   blood test
   ```
5. Open a pull request describing the project and why it is useful to Blood developers.

## Updating GitHub Star Counts

Maintainers (and the nightly GitHub Action) refresh live star counts and re-sort every category automatically using:

```sh
blood run -- sync
```

To discover newly popular Blood projects on GitHub not yet in the catalog:

```sh
blood run -- discover --min-stars 10
```
