<!-- owner Automata | zone technical | CI un-stick, host rename sweeps, and how automation lands on the fleet. -->

# Operations

Developer-facing ops for [shikanime-labs/machines](https://github.com/shikanime-labs/machines).
Topic guides stay canonical in [docs/](https://github.com/shikanime-labs/machines/tree/main/docs);
this wiki links, never duplicates.

## CI Un-Stick

A stuck or wedged CI run is fixed by retriggering, not by rebase:

1. Cancel the stuck run with `gh run cancel <run-id>` or from the PR checks tab.
2. Push an empty commit onto the PR branch to force a fresh run:

   ```sh
   git commit --allow-empty -m "Retrigger CI"
   git push
   ```

On stacked PRs, prefer the stack tooling. `gh stack` owns the branch pointers — see the repo
[AGENTS.md](https://github.com/shikanime-labs/machines/blob/main/AGENTS.md). `gh stack submit`
refreshes the branches and CI for the whole stack. Never force-push stack branches to retrigger.

For context, the CI shape under `.github/workflows/`:

- `integration.yaml` — entry workflow. It runs the reusable `nix.yaml` for flake check, package
  builds, Cachix push, and the setup-job matrix, then runs `skaffold.yaml` for image build/render
  on non-draft, non-fork PRs
- `nix.yaml` — reusable. It runs `nix flake check --accept-flake-config --no-pure-eval`. CI uses
  these flags because pure eval fails on the comin / Nix access-token wiring.
- `commands.yaml` — `.rebase` / `.backport` / `.close` / `.run` comment commands on PRs
- `release.yaml` — push to `main`, release branches, or tags
- `wakabox.yaml` — daily WakaTime gist cron

## Host Rename Sweeps

Host names appear in far more places than `hosts/<name>/` — a rename is a sweep, not a file move.
When renaming a fleet identifier, touch at least:

- `hosts/<old>/` → `hosts/<new>/` — configuration, plus `facter.json` when present
- `modules/flake/nixos.nix` — the `mk<Host>NixosConfiguration` binding and the
  `nixosConfigurations.<name>` attrset entry
- `secrets/<host>.enc.yaml` — sops file referenced via `sops.defaultSopsFile`
- comin cluster wiring: the node is identified by its hostname on the cluster — see
  [Architecture](Architecture). Renamed nodes re-join under the new name and drop the old one

Before the old name disappears from `nix flake show`, sweep repos beyond this one too. Include
skill/catalog skills keyed on host names and monitoring dashboards.

## Fleet Updates

- **Cluster nodes** pull via comin from the GitHub + Forgejo remote on a 600 s poll and
  auto-switch. `comin.exporter` feeds the metrics pipeline, so a node that stops converging shows
  up in monitoring.
- **Non-cluster hosts** use `system.autoUpgrade` against `github:shikanime-labs/machines`.
  Weekly nix gc/optimise lives in `profiles/minimal.nix`.
- **Workstations** deploy outside the cluster. comin is intentionally absent there.

Remote operation and verification recipes over SSH live in the in-repo
[docs/](https://github.com/shikanime-labs/machines/tree/main/docs) — e.g.
[network-performance-remediation.md](https://github.com/shikanime-labs/machines/blob/main/docs/network-performance-remediation.md)
and [nemishi-nvme-probe.md](https://github.com/shikanime-labs/machines/blob/main/docs/nemishi-nvme-probe.md).
