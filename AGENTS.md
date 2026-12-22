# AGENTS.md

Guide for agents working on `zapret2-probe`, a local service for testing
zapret2 DPI bypass strategies and promoting the winner to an OpenWrt router.

Status: planning. Implementation has not started; see `ROADMAP.md`.

Docs, code comments and commit messages are in English. Never add secrets,
SSH keys, internal IPs, domains or hostnames to this public repo.

## Ownership and workflow

- The author builds the project step by step with the agent, not by generated
  code dumps.
- Explain every step before and after: config, systemd unit, commands,
  nftables, nfqws2, Playwright, git, GitHub Actions.
- Keep readable sources without hidden generation; it must be possible to
  trace what runs, where data comes from and what changes.
- Verify understanding with questions and a manual run: timer -> report and
  push -> deploy flows explained end to end.

## Constraints

- Python for automation scripts: deployer, healthcheck, probes, notifications.
- GitHub Actions for lint, config checks, `nfqws2 --dry-run`, bundle and
  manifest in Releases. Hosted runners have no access to the home LAN.
- The test host runs its own local zapret2; only its local config is switched
  during tests. Router config and client traffic stay untouched.
- The probe browser runs without proxy (`--no-proxy-server`), otherwise it
  tests the wrong egress.
- The router runs local zapret2; no Docker or Xray on the router.
- Deployment: staging, `nfqws2 --dry-run`, reload, healthcheck, automatic
  rollback. No automatic remote sysupgrade.
- Public repo: no secrets, internal IPs, domains or hostnames; read them from
  ignored config or environment files.

## Verification

- Run lint and tests after edits.
- Validate zapret2 configs with `nfqws2 --dry-run`.
- Before calling a service change done, run one real test cycle and inspect
  the JSON report and service logs.
- Check that rules and `nfqws2` are removed and the baseline config is
  restored after both success and failure.
- For GitHub Actions changes, verify the workflow locally where possible and
  check the produced bundle and manifest.
