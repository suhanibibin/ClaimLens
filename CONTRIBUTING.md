# Contributing to ClaimLens

Thanks for your interest in ClaimLens! The project is at an early stage, so please open an issue to discuss an idea before starting larger work.

## Ground rules

- **Never commit real claim documents or personal data.** That includes bills, policies, settlement letters, names, policy numbers and phone numbers, even when anonymised. Only synthetic documents belong in `samples/golden/`.
- **Never commit secrets.** API keys go in `.env`, which is git-ignored. Use `.env.example` for placeholders.
- **Claude reads and explains; Python rules decide.** A discrepancy must only ever be raised by a deterministic Python rule. See the [developer handoff](docs/developer-handoff.md).
- **Permissive dependencies only** (MIT, BSD, Apache 2.0, ISC, PSF, MPL 2.0). No GPL or AGPL dependencies.

## How to contribute

The full branching and pull request process is in [docs/WORKFLOW.md](docs/WORKFLOW.md). In short:

1. Fork the repository and create a branch from **`dev`** (not `main`), named like `feature/r01-days-billed` or `fix/date-parsing`.
2. Make your change, with tests where relevant (every rule needs PASS, DISCREPANCY and NOT_CHECKED tests).
3. Use [Conventional Commits](https://www.conventionalcommits.org/) messages and sign off every commit (see below).
4. Open a pull request **into `dev`** and fill in the pull request template.

## Developer Certificate of Origin (DCO)

You keep the copyright to your contributions. By contributing, you license them to the project under the [Apache License 2.0](LICENSE) and certify the [Developer Certificate of Origin 1.1](https://developercertificate.org/): that you wrote the change, or otherwise have the right to submit it under this license.

To show this, add a `Signed-off-by` line to every commit with `git commit -s`:

```
Signed-off-by: Your Name <your.email@example.com>
```

The name and email must match your commit author. Pull requests with unsigned commits cannot be merged.

## Code of Conduct

This project follows the [Code of Conduct](CODE_OF_CONDUCT.md). By taking part, you agree to follow it.

## Security and privacy issues

Please do **not** open a public issue for security or privacy problems. See [SECURITY.md](SECURITY.md).
