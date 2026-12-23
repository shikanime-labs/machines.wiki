<!-- owner: Automata | zone: technical | purpose: Local llama.cpp RPC inference setup on the Strix Halo nodes. -->
# Local Inference on Strix Halo Nodes

## llama.cpp RPC Rationale

Target model: **DeepSeek V4 Flash 0731** — 284B total parameters, 13B active with a sparse MoE,
1M context window. GGUF weights: IQ3_S ≈ 103 GB, IQ4_XS ≈ 130 GB.

- A single Strix Halo has 128 GB unified memory and cannot hold the model at
  usable quality. Two nodes with 256 GB each run IQ4_XS with KV-cache headroom.
- **Ollama** has no multi-node story — cannot shard across the two nodes.
- **vLLM** has no GGUF path because it wants BF16, roughly 568 GB for this model. It assumes
  InfiniBand-class fabric for multi-node, and the 10 GbE bond is the wall. It is still unstable
  on gfx1151, the Radeon 8060S, per current issue trackers.
- **llama.cpp RPC** is the AMD-blessed two-Halo clustering topology. Only 13B is
  active per token, so cross-node traffic is activations, not weights. The 10 GbE link at
  ~65 µs per hop is adequate.

## Topology

- `sashina` — `role = "server"`: runs `llama-server`, offloads the rest to the
  rpc peer. Exposes the OpenAI-compatible API in-pod on `:47149` over net1 at
  `10.66.1.100`, fronted by the gateway plane.
- `kushira` — `role = "rpc"`: runs `ggml-rpc-server` only, exposing its GPU to
  sashina over `:50052` on net1 at `10.66.1.1`.

The model loads locally on each node for its layer slice. Both nodes must have the same GGUF
present locally before the inference service starts.

## UM880 Plus Nodes

`krensha` (`192.168.1.92`), `kirvesh` (`192.168.1.93`) and `tulvash` (`192.168.1.94`) are
Minisforum UM880 Plus hosts: Ryzen 7 8845HS with a Radeon 780M (gfx1103) and up to 96 GiB of
DDR5. They are declared on the same path as the Halo nodes, with the hardware differences in
`modules/nixos/hardware/minisforum-um880-plus.nix`:

- One 2.5GbE NIC (`r8169`) renamed to `lan0` and bridged as `br0`; no bond, no Thunderbolt
  peer link, no NIC tuning service.
- `boot.kernelParams = [ "amdgpu.gttsize=98304" "ttm.pages_limit=25165824" "iommu=pt" ]` —
  a 96 GiB GTT ceiling for the smaller unified memory.

They hold no inference role yet. The secrets and rosters that join them to the mesh follow
in #2088.

## Configuration

GPU/ROCm acceleration lives entirely in
`modules/nixos/hardware/minisforum-ms-s1.nix`, which both hosts import:

- `hardware.enableRedistributableFirmware = true` — Radeon 8060S microcode for gfx1151, so the
  compute stack reaches `/dev/dri/renderD128`.
- `hardware.graphics.enable = true` + `enable32Bit`, inherited from
  nixos-hardware `common-gpu-amd` — Mesa/ROCm userspace with RADV as the default.
- `hardware.amdgpu.opencl.enable = true` — OpenCL via the ROCm runtime ICD.
- `rocminfo`, `rocm-smi` in `environment.systemPackages` for verification and
  observability.
- `boot.kernelParams = [ "amdgpu.gttsize=131072" "ttm.pages_limit=33554432" ]` —
  full 128 GiB GTT ceiling for the unified-memory iGPU.

Global `rocmSupport` is set on the two hosts' package sets in
`modules/flake/nixos.nix`. `mkSashina`/`mkKushira` instantiate `pkgs`
explicitly, so module-level `nixpkgs.config` would not reach them. Every
package exposing the knob builds against ROCm/HIP.

The llama.cpp inference _service_ now runs as the `shikanime/llama-cpp` server
and the `shikanime/llama-cpp-worker` `ggml-rpc-server --cache` statefulsets on the
nishir cluster. The RPC plane rides the Thunderbolt link via macvlan `net1`
`10.66.1.0/24` NADs, pinned to the Halo nodes. When migrating to a NixOS
module, the ROCm package is
`pkgs.llama-cpp.override { rocmSupport = true; rpcSupport = true; }`.
Set `ngl = 999` to offload all layers to the iGPU. Set `flash-attn = "on"`. Keep `ctx-size`
at 128k.

## Performance Tuning

- The 10 GbE bond is adequate for MoE activations. Community measurements show ~8 µs per hop on
  USB4 against ~65 µs on 10 GbE. If per-token latency proves RPC-bound, move to a USB4 ring
  first, before any other tuning.
- `ctx-size` is intentionally conservative at 128k. Raise toward 1M only with measured
  VRAM/KV headroom. The 128 GiB GTT cap on Strix Halo bounds it.
- The model file is not fetched by the module. Stage it manually, for example with
  `hf download unsloth/DeepSeek-V4-Flash-0731-GGUF --include "*UD-IQ4_XS*"`.
