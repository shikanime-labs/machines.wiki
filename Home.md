<!-- owner Automata | zone technical | Categorized index of every wiki page with a one-line description. -->

# machines wiki

Technical documentation for [shikanime-labs/machines](https://github.com/shikanime-labs/machines) —
the Nix flake that configures the whole fleet (NixOS, nix-darwin, WSL targets) with flake-parts,
sops-nix secrets, comin deployment, and shared Home Manager modules.

In-repo [docs/](https://github.com/shikanime-labs/machines/tree/main/docs) stays canonical for
topic guides; this wiki links them and carries only developer-facing process.

## Architecture

- [Architecture](Architecture) — Fleet layout: hosts vs shared profiles, flake module tree, hardware composition, secrets and deployment wiring.

## Operations

- [Operations](Operations) — CI un-stick (cancel the run, push an empty commit), host rename sweeps, and how automation lands on the fleet.

## Process

- [Process](Process) — Merge process: reviewer ruleset gates, squash-with-admin after maintainer LGTM, PR command workflow.
