<!-- owner: Automata | zone: technical | purpose: Reference of knix NixOS modules and their options -->
# Modules

Everything is imported through `modules/default.nix`, which pulls in the eight
modules below. All options live under `services.knix`.

## Core

- `knix.nix` — the top-level module. `services.knix.enable`, plus:
  - `role` — `server` by default, or `agent`.
  - Networking: `clusterCidr` at `10.244.0.0/16`, `clusterCidrIPv6`
    at `fd00::/56`, `serviceCidr` at `10.96.0.0/12,fd01::/112`,
    `nodeCidrMaskSize` of 24, `nodeCidrMaskSizeIPv6` of 64, `interface` as the WAN
    interface for firewall policy, and `nodeIP`.
  - Join settings for non-initial nodes: `serverAddr`, `tokenFile`.
  - `labels` — node labels applied to RKE2 nodes.
  - `charts` — rendered Helm-chart configuration consumed by the addon modules.
    Per chart it holds `name`, `repo`, `version`, `hash`, `values`,
    `createNamespace`, `targetNamespace`, `failurePolicy`, and `extraDeploy`.
  - `manifests` — rendered manifest settings.
  - `extraConfig` — extra RKE2 flags as an attrset, merged from all knix
    modules into `services.rke2.extraFlags`.
- `rke2.nix` — the RKE2 server/agent wiring: flag construction through
  `mkExtraFlags`, auto-deploy chart rendering through `mkAutoDeployCharts` on the
  server role only, with `failurePolicy` mapped to RKE2 chart failure policy, plus node
  label plumbing and host-level tuning: bridge netfilter, overlayfs, BBR,
  conntrack/neighbor-table limits, and IPv4/IPv6 forwarding.

## Networking

- `canal.nix` — Canal CNI, on by default. `backend` takes `host-gw`, `vxlan`, or
  `wireguard`, which is the default.
- `multus.nix` — Multus CNI meta-plugin, on by default, with `extraConfig`
  merged into the `HelmChartConfig` values.
- `coredns.nix` — CoreDNS node caching, on by default, with the same `extraConfig`
  pattern.

## Addons

- `flux.nix` — Flux CD GitOps, on by default, with `version`, `instance`,
  and `operator` chart settings, each taking a version plus `extraConfig`.
- `longhorn.nix` — persistent storage, on by default, with `mountRoot`
  scanned for extra disks and defaulting to `/mnt`, and
  `storageReservedPercentageForDefaultDisk` defaulting to 30.
- `prometheus.nix` — monitoring, on by default. Its option surface is minimal, just an
  enable switch.
