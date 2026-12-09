<!-- owner: Automata | zone: technical | purpose: Categorized index of every wiki page with a one-line description. -->

# Machines Wiki

Technical documentation for [shikanime-labs/machines](https://github.com/shikanime-labs/machines) —
the Nix flake that configures the whole fleet with flake-parts, sops-nix secrets, comin
deployment, and shared Home Manager modules. Fleet targets are NixOS, nix-darwin, and WSL.

## Architecture

- [Architecture](Architecture) — Fleet layout: hosts vs shared profiles, flake module tree, hardware composition, secrets and deployment wiring.

## Operations

- [Operations](Operations) — CI un-stick through run cancellation and an empty commit, host rename sweeps, and how automation lands on the fleet.
- [Network Interface Configuration](network-interfaces) — Network interface configuration across the fleet.
- [Network Performance Remediation](network-performance-remediation) — Switching Flannel to host-gw to fix network performance.
- [Nishir Audit Policy](nishir-audit-policy) — Declared apiserver audit policy replacing the CIS seed that dropped every event.
- [Local Inference](inference) — Local llama.cpp RPC inference setup on the Strix Halo nodes.
- [Automation: Cron and Webhook Flow](Automation) — How cron jobs, webhook routes, alerts, and metrics flow to implemented, landed code on the automata receiver, with the human-in-the-loop gates and the record schemas.

## Process

- [Troubleshooting](Troubleshooting) — Diagnostics per fleet failure class (node offline, crashloop, build break, observability) and the bug-report checklist.

- [Process](Process) — Merge process: reviewer ruleset gates, squash-with-admin after maintainer LGTM, PR command workflow.

## Reference

- [Bitwarden Biometric Unlock](bitwarden-biometric) — How the Bitwarden desktop fingerprint-unlock path is wired on NixOS.
- [Noctalia Plugins](noctalia-plugins) — Noctalia plugin usage and API for repo-wired plugins.
- [nemishi NVMe Probe Timeout](nemishi-nvme-probe) — Root cause and fix for the nemishi NVMe probe timeout.
- [Stopping the raspberrypi-firmware spam](nemishi-firmware-spam) — Silencing the raspberrypi-firmware download spam on nemishi.
- [Raspberry Pi 5 NixOS Boot](rpi5-nixos) — Raspberry Pi 5 NixOS boot research and solution.
- [Nix Build Dirs on RPi Peers](nix-build-dirs) — tmpfiles `d` + `L+` redirect of the Nix build dir to external disks.
- [Rootless Docker on automata](automata-rootless-docker) — why the `hermes` user needs subuid/subgid ranges.
- [The automata vault workflow](automata-vault) — key storage, seeding logins and TOTP seeds, headless limits.
- [Hermes-Agent Build Pins](Hermes-Agent-Build-Pins) — why hermes-agent is pinned, the fork-free plugin override wrapper, and the Renovate ignore rules.
- [A2A Mesh](A2A-Mesh) — how fleet hermes-agent A2A peers find, authenticate and reach each other: shared peer table, directional boundary, ACL + app-layer enforcement.

## Contribution

Blank issues are disabled (`.github/ISSUE_TEMPLATE/config.yml`). Usage
questions go to
[manifests Discussions](https://github.com/shikanime-labs/manifests/discussions)
via the Question contact link.
