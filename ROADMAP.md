# zapret2-probe roadmap

Automated testing of zapret2 DPI bypass strategies against real traffic on a
local test host, with the winning configuration promoted to an OpenWrt router.

Status: planning only. No implementation yet.

## Goals

- Run strategy candidates locally on the test host and check actual YouTube
  playback, not just TLS handshakes.
- Keep normal client traffic and the router configuration untouched while
  tests run.
- Select `last-known-good`, deploy to the router with healthcheck and rollback.

## Non-goals

- Standalone tool for third parties.
- Docker or Xray on the router; Docker is only a CI build environment.
- Automated remote sysupgrade or flashing of the router.

## Topology and isolation

- The ISP router stays the main Wi-Fi gateway. The OpenWrt router connects
  behind it; the client and test host are in the OpenWrt LAN.
- The OpenWrt router runs zapret2 for the client only. Traffic from the test
  host is excluded from NFQUEUE by source IP/MAC on the router.
- The test host runs a separate local zapret2. Only its local config is swapped
  during tests, so router config and client traffic stay untouched.
- Proposed isolation: dedicated system user `zapret-test` for local zapret2,
  Playwright/Chromium and synthetic probes; nftables rules match
  `meta skuid zapret-test`, so none of the other host services enter NFQUEUE.
- Fallback if UID isolation hits nftables or Playwright limits: network
  namespace.
- Safety: systemd unit with timeout, `ExecStopPost` removes rules and
  `nfqws2`, baseline config is restored after the test.
- Probe browser runs directly without proxy (`--no-proxy-server`), otherwise
  it tests the VPS egress instead of the ISP DPI.

## Components

| Component | Role |
|---|---|
| OpenWrt router | Stable zapret2 for the client, accepts deployed candidates, dead-man rollback |
| Test host | Local zapret2, systemd timer, candidate selection, Playwright probe, report, deployment service |
| GitHub Actions | Lint, config checks, `nfqws2 --dry-run`, bundle and manifest in Releases; no access to home LAN |

## Test flow

1. Timers start the check in an agreed night window with a small random delay.
   Only local zapret2 on the test host is switched.
2. Candidates come from a pinned revision of the strategy collection
   (`kartavkun/zapret-discord-youtube`). Candidates rejected by
   `nfqws2 --dry-run` are skipped.
3. Fast synthetic prefilter: `blockcheck2.sh` from zapret2, HTTP/TLS checks,
   DNS. It only filters obviously bad candidates; it does not confirm video
   playback.
4. Main probe: Playwright and headless Chromium, fixed long YouTube videos,
   `--no-proxy-server`, no proxy. Collect `video.currentTime`,
   `video.buffered`, `readyState`, `requestVideoFrameCallback` (stalled frame
   detection), `videoWidth`, dropped frames and real resolution.
5. Pass: playback continues for the required duration without stalling after
   the first seconds, buffer grows, frames keep updating. Bot check, consent
   and age gate are `inconclusive`, not a strategy failure. Quality and bitrate
   are recorded to distinguish a working stream from 144p.
6. Winner becomes `last-known-good`, then deploys to the router through
   staging, `nfqws2 --dry-run`, reload, healthcheck from the test host and
   automatic rollback. Stage one runs in recommendation-only mode.
7. On crash or interrupt the test host restores its baseline config; the
   router returns to the previous config via dead-man timer.

## Milestones

- [x] Repo skeleton: README, AGENTS.md, ROADMAP.md.
- [ ] Test-host harness: systemd unit/timer, dedicated user, nftables rules,
      config swap/restore, cleanup on failure.
- [ ] Candidate pipeline: pinned strategy source, dry-run validation,
      synthetic prefilter.
- [ ] Playwright probe: metrics, pass/fail/inconclusive rules, JSON report.
- [ ] Selection and reporting: last-known-good, logs and report.
- [ ] GitHub Actions: lint, config checks, dry-run, bundle and manifest in
      Releases.
- [ ] Deployment service with staging, healthcheck, dead-man and rollback.
- [ ] First real run on the test host, compare with hand-tested strategy.
- [ ] Auto-promotion and automatic pin updates later.

## Open questions

- Final isolation choice: dedicated user with `meta skuid` or network
  namespace.
- Exact probe pass thresholds (duration, buffer growth, dropped frames).
- Strategy source pin format: commit hash in config or generated manifest.
- Router config format for staging and reload.
