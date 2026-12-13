# steam-cli

BTRC library package `Steam` (`src/`) that reads and writes Steam's binary `shortcuts.vdf` and resolves grid
artwork paths. No binary. Tests in `tests/`, with expected output in `tests/expected/`.

- Test: `btrc-build task unit` (flake checks through `.github/ci/checks.sh`); `btrc-build task lint` evaluates the flake.
- Untouched VDF bytes must survive a rewrite, and parsing must fail closed on anything it cannot read.
- Commits are signed through 1Password (op-ssh-sign). Never bypass signing.
