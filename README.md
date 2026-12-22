# zapret2-probe

Automated zapret2 DPI bypass strategy testing against real traffic.

The service runs on a local test host: it validates strategy candidates with
synthetic checks and a real YouTube playback probe in headless Chromium, picks
the winner and hands it to the router deployment service.

Status: planning. Implementation has not started yet.

- [ROADMAP.md](ROADMAP.md): plan, test flow, milestones and open questions.
- [AGENTS.md](AGENTS.md): rules for agents working on the repository.
