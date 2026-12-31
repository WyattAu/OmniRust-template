# AGENTS.md — instructions for AI coding agents

Project: **OmniRust-template** — a member of the WyattAu Omni template family.

## Non-negotiable contract

1. **Scripts are canonical.** `scripts/*` do the work; `make` wraps them;
   CI runs the same scripts. NEVER add CI-only steps.
2. **One source of truth per concern.** Version pins, lint policy, and
   formatting each live in exactly one file. Never add a parallel config.
3. **Never weaken the gates.** Coverage thresholds, lints, and policy
   checks are lowered only via an ADR (`docs/adr/`) with justification.
4. **Never commit secrets.** Placeholders in `.env.example` style only.
5. **Decisions get ADRs.** Layout, gate, or tooling changes require
   `docs/adr/NNNN-*.md` (Status/Context/Decision/Consequences).

## Stack

- Cargo workspace — `cargo build --workspace --all-features --locked`; `Cargo.toml` / `Cargo.lock` are the source of truth
- Toolchain crates in the flake dev shell: `cargo-nextest`, `cargo-llvm-cov`, `cargo-deny`, `cargo-vet`, `cargo-mutants`, `cargo-semver-checks`, `cargo-audit`, `cargo-fuzz`
- `make` wraps cargo + `scripts/*`; CI runs the same commands via the estate reusable workflow (tier A)

## Commands

- `make build` (`cargo build --workspace --all-features --locked`)
- `make test` (`cargo nextest run --workspace --all-features --locked`)
- `make lint` (`cargo clippy --workspace --all-features --locked -- -D warnings`)
- `make fmt` / `make fmt-check` (`cargo fmt --all` / `cargo fmt --all --check`)
- `make coverage` (`./scripts/coverage.sh`)
- `make mutants` (`./scripts/mutants.sh`)
- `make vet` (`cargo vet check`) / `make semver` (`./scripts/semver-check.sh`)
- `make docs` (`./scripts/docs.sh`)
- `make contract` (`./scripts/check-contract.sh`)

- `make bench` (perf budget vs committed baseline) / `make bench-update`

- `make repro` (build twice, compare artifact hashes)

## Conventions

- Commits: conventional prefixes (`feat:`, `fix:`, `test:`, `docs:`, `chore:`).
- Requirements are REQ-tagged and traced in `REQUIREMENTS.md`.
- Estate-wide standards: [engineering-standards](https://github.com/WyattAu/engineering-standards)
  and [OMNI-CORE.md](https://github.com/WyattAu/engineering-standards/blob/main/OMNI-CORE.md).
- When unsure, read `ARCHITECTURE.md` — it explains *why*, this file
  explains *what*.
