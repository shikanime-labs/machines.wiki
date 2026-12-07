<!-- owner: Automata | zone: technical | purpose: Summary of the hermes-agent/cua build pins and local overrides, linking to the canonical doc. -->

# Hermes-Agent Build Pins

`hermes-agent` and `cua` are built from source inputs and occasionally break
against nixpkgs. The fleet fixes them with pins and `overrideAttrs` instead of
forks: `hermes-agent` is pinned to the last upstream rev before a broken
`patchelf` overlay (nixpkgs ships patchelf 0.15.2; the upstream fetchpatch
needs post-0.18 master), the plugin wrapper injects the fleet's plugins and a
conditional absolute `libopus` path into the Discord adapter, and the
cua-driver build gains `zstd` locally because nixpkgs stopped propagating
`zstd.pc` through pipewire's dev output. Renovate `ignoreVersions` rules keep
the known-broken revs from being proposed back.

Canonical detail, including the unpin criterion:
[docs/hermes-agent-build-pins.md](https://github.com/shikanime-labs/machines/blob/main/docs/hermes-agent-build-pins.md).
