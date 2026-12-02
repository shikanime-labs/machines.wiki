<!-- owner: Automata | zone: technical | purpose: Fleet layout: hosts vs shared profiles, flake module tree, hardware composition, secrets and deployment wiring. -->

# Architecture

Source: [shikanime-labs/machines](https://github.com/shikanime-labs/machines). The in-repo
[README](https://github.com/shikanime-labs/machines#repository-layout) and
[docs/](https://github.com/shikanime-labs/machines/tree/main/docs) are canonical; this page maps
how the pieces fit.

## Flake Entry Point

`flake.nix` composes everything through [flake-parts](https://github.com/hercules-ci/flake-parts)
It uses `flake-parts.lib.mkFlake` and imports the glue modules under `modules/flake/`:

- `modules/flake/nixos.nix` — defines every `nixosConfigurations.*` host and the `automata`
  containerdisk/eval packages
- `modules/flake/darwin.nix` — defines `darwinConfigurations.telsha`
- `modules/flake/devenv.nix`, `packages.nix` — dev shell and repo tooling outputs

Supported `systems`: `x86_64-linux`, `aarch64-linux`, `aarch64-darwin`.

## Hosts and Profiles

**Hosts are minimal.** `modules/nixos/hosts/<name>/configuration.nix` sets the hostname, static networking, and
imports profiles plus one hardware module. Darwin hosts use
`modules/darwin/hosts/telsha/darwin-configuration.nix`. As an example, `modules/nixos/hosts/kushira/configuration.nix` imports `profiles/agent.nix`, `profiles/nishir.nix`, and
`hardware/minisforum-ms-s1.nix`, then pins its IP.

**Profiles are the shared wiring.** `modules/nixos/profiles/` and `modules/darwin/profiles/` hold
the real configuration, layered by composition:

- `minimal.nix` — home-manager defaults, weekly nix gc/optimise
- `base.nix` — imports `minimal`, Colemak at the OS level, flake features, sops-template nix config
- `server.nix`, `workstation.nix`, `graphical.nix` — role layers
- `nishir.nix` — cluster-node profile: br0 bridge, comin against the GitHub + Forgejo remotes on a
  600 s poll, node_exporter/vmagent metrics, firewall, imports
  `ai`/`distributed`/`forgejo`/`server`/`wifi` and the `builder`/`nishir` users
- `distributed.nix` — remote builders. `workstation.nix` deliberately omits comin because
  workstations deploy outside the cluster
- `ai.nix` / `agent.nix` — hermes-agent and computer-use wiring over `cua-driver`.
  The fleet skills catalog reaches both hermes scopes: `inputs.skills.nixosModules.skills`
  for system-scope services and `inputs.skills.homeModules.skills` in the shared
  home-manager modules for home-manager-scope services (`shikanimedeva` on `telsha`)
  Official plugins ship verbatim from hermes-official-plugins as `pkgs/hermes-plugin-*`
  derivations and reach every hermes profile via `extraPlugins` plus `plugins.enabled`
  (`hermes-security`, `advanced-delegation`, `mcp-serve`, alongside `honcho`)
- `automata.nix` — the KubeVirt containerdisk guest profile. It imports
  `virtualisation/containerdisk.nix` and wires the `honcho` memory plugin onto
  the hermes-agent service via `extraPlugins` / `extraPythonPackages`
  (`ai.nix` supplies `honcho.json`), and ships the Bitwarden CLI (`bw`) via
  `extraPackages` so Hermes can auto-detect the cluster Vaultwarden as a
  vault source. The hermes vault keychain (`vault.key_storage: keychain`)
  needs an OS keyring: `gnome.gnome-keyring.enable = true` provides the
  dbus-activated Secret Service daemon, and `ai.nix` adds the `keychain`
  extra dependency group (`keyring`) to the hermes-agent venv

## Hardware Composition

`modules/flake/nixos.nix` groups hardware modules per machine class, then each
`mk<Host>NixosConfiguration` appends the host file:

- **Beelink cluster**: `ashira`, `manash`, `nalsha` — `nixos-hardware` common-cpu-intel +
  common-pc-ssd, plus AI/base/cluster modules
- **MS-S1 Max / Strix Halo**: `kushira`, `sashina` — common-cpu-amd + common-gpu-amd. Their
  package sets instantiate `rocmSupport = true` beside `allowUnfree`. Module-level
  `nixpkgs.config` would not reach that instance
- **RPi cluster**: `fushi` and `minish` on rpi4, `nemishi` on rpi5
- **Workstation**: `nixtar` — Intel + NVIDIA, imports the workstation module set
- **Darwin**: `telsha` — `nix-darwin` with `modules/darwin/profiles/`

## Secrets

`sops-nix`, files at `secrets/*.enc.yaml`. Hosts point `sops.defaultSopsFile` at their own file;
there is no repo-owned secret schema. Never commit plaintext — see
[docs/bitwarden-biometric.md](https://github.com/shikanime-labs/machines/blob/main/docs/bitwarden-biometric.md)
for the graphical-host unlock wiring.

## Deployment

- **comin** is the sole fleet deployer: it pulls the flake on cluster nodes from GitHub and the
  Forgejo mirror and switches automatically. Workstations deploy manually — comin is intentionally
  absent there. Rename implications live in [Operations](Operations).
- **automata** ships as a NixOS qcow2 wrapped in an OCI image,
  `packages.<system>.automata-oci-image`, and runs as a KubeVirt VM.
- **hermes-agent** ships as `packages.<system>.hermes-agent-oci-image`, a
  dockerTools image (entrypoint `hermes gateway`, `HERMES_HOME=/var/lib/hermes`,
  port 8644) built from the shared `pkgs/hermes-agent` derivation that the host
  service also consumes, so fleet host and brain image build one package.
  Consumed by manifests `apps/hermes-agent`.

Related in-repo docs: [network-interfaces.md](https://github.com/shikanime-labs/machines/blob/main/docs/network-interfaces.md),
[rpi5-nixos.md](https://github.com/shikanime-labs/machines/blob/main/docs/rpi5-nixos.md),
[inference.md](https://github.com/shikanime-labs/machines/blob/main/docs/inference.md).
