<!-- owner: Automata | zone: technical | purpose: Fleet troubleshooting: diagnostics per failure class, and how to report a bug so it is actionable. -->

# Troubleshooting

How to diagnose the fleet's recurring failure classes and turn a failure into an
actionable bug report. Reporting uses the repo's existing issue flow: open an
issue, label it `bug`, set type `Bug`, assign `yorha-operator` — no template
exists and none is added; the checklist below is what makes a report complete.

## Failure Classes

| Class | Signature | First diagnostics |
| --- | --- | --- |
| Node offline | comin logs `repository not found` or deploy lag; host unreachable over Tailscale | `systemctl status comin` on the host; check which deploy path the host uses (comin vs bootstrap) — a GitHub push alone does not reach comin-managed hosts |
| Service crashloop | pod `CrashLoopBackOff` / restarts climbing | `kubectl get pods -n shikanime`, `kubectl logs --previous`; check Longhorn volume pressure (`ENOSPC` is the recurring cause) |
| Build break | `nix flake check` / host build failure | eval error vs fetch error first: pure-eval failures are token wiring, fetch timeouts are flakes/network; rerun with `-L` for the real log |
| Observability gap | scrape targets down, series merged or missing | vmagent/unit relabel config; confirm the port serves metrics before touching dashboards |

## Reporting a Bug

An actionable report has five things — collect before opening the issue:

1. **What you expected and what happened** — one sentence each.
2. **The failing unit and host** — service name, node name, pod name.
3. **Evidence** — the actual log lines or command output (not a paraphrase); for
   crashloops include `logs --previous`, for CI the failed step log.
4. **Recent changes** — the commit, Renovate bump, or deploy that plausibly
   triggered it.
5. **Reproduction** — the exact command that shows it on demand.

Then open the issue with label `bug` and type `Bug`; triage assigns it. When a
failure needs more than diagnosis — data loss risk, fleet-wide outage — mark it
in the first line; those jump the queue.
