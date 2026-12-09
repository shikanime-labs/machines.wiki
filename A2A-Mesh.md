<!-- owner: Automata | zone: technical | purpose: Summary of how fleet hermes-agent A2A peers find, authenticate and reach each other. -->
# A2A Mesh

Canonical source: [docs/a2a-mesh.md](https://github.com/shikanime-labs/machines/blob/main/docs/a2a-mesh.md).

The fleet's `hermes-agent` nodes expose A2A listeners on port `9900` and dial each other over the tailnet. Two modules share one peer table: `modules/nixos/profiles/ai.nix` for NixOS nodes and `modules/home/ai.nix` for the darwin workstation telsha (launchd serve shim in `modules/darwin/profiles/workstation.nix`).

## Key points

- Peers publish local `:9900` through Tailscale serve and are dialed at `https://<host>.taila659a.ts.net:9900`; the hub automata is the exception, dialed at `https://a2a.automata.i.shikanime.studio` (ingress owned by `manifests`).
- Each node derives its dial list from the table and always excludes itself (`mkSelfExcludedPeers`). The hub never dials a workstation and no workstation dials a cluster peer; #1810 made the workstation set a full mesh.
- Two independent enforcement layers gate every call: the tailnet ACL (`shikanime-labs/tailnet` `policy.hujson`, with a `tag:machine` deny on `tag:workstation:9900` as network backstop) and the application layer (`A2A_TRUSTED_PEERS` / `A2A_PEER_TOKENS` rendered into the `hermes-agent-a2a-env` sops template: no token `401`, untrusted name `403`).
- Peer tokens are symmetric secrets `hermes-agent-a2a-token-<name>` in `secrets/machine.enc.yaml`; a new node joins by entering the peer lists and shipping its token to every peer.
