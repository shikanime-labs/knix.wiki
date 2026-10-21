<!-- owner: Automata | zone: technical | purpose: Reference of knix NixOS modules and their options -->
# Modules

Everything is imported through `modules/default.nix`, which pulls in the eight
modules below. All options live under `services.knix`.

## Core

- `knix.nix` — the top-level module. `services.knix.enable`, plus:
  - `role` — `server` (default) or `agent`.
  - Networking: `clusterCidr` (`10.244.0.0/16`), `clusterCidrIPv6`
    (`fd00::/56`), `serviceCidr` (`10.96.0.0/12,fd01::/112`),
    `nodeCidrMaskSize` (24), `nodeCidrMaskSizeIPv6` (64), `interface` (WAN
    interface for firewall policy), `nodeIP`.
  - Join settings for non-initial nodes: `serverAddr`, `tokenFile`.
  - `labels` — node labels applied to RKE2 nodes.
  - `charts` — rendered Helm-chart configuration consumed by the addon modules
    (per chart: `name`, `repo`, `version`, `hash`, `values`,
    `createNamespace`, `targetNamespace`, `failurePolicy`, `extraDeploy`).
  - `manifests` — rendered manifest settings.
  - `extraConfig` — extra RKE2 flags as an attrset; merged from all knix
    modules into `services.rke2.extraFlags`.
- `rke2.nix` — the RKE2 server/agent wiring: flag construction
  (`mkExtraFlags`), auto-deploy chart rendering (`mkAutoDeployCharts`, server
  role only, with `failurePolicy` mapped to RKE2 chart failure policy), node
  label plumbing, and host-level tuning (bridge netfilter, overlayfs, BBR,
  conntrack/neighbor-table limits, IPv4/IPv6 forwarding).

## Networking

- `canal.nix` — Canal CNI (default on). `backend`: `host-gw`, `vxlan`, or
  `wireguard` (default).
- `multus.nix` — Multus CNI meta-plugin (default on), with `extraConfig`
  merged into the `HelmChartConfig` values.
- `coredns.nix` — CoreDNS node caching (default on), same `extraConfig`
  pattern.

## Addons

- `flux.nix` — Flux CD GitOps (default on): `version`, `instance` (version +
  `extraConfig`), `operator` (version + `extraConfig`) chart settings.
- `longhorn.nix` — persistent storage (default on): `mountRoot` (scanned for
  extra disks, default `/mnt`),
  `storageReservedPercentageForDefaultDisk` (default 30).
- `prometheus.nix` — monitoring (default on); minimal option surface, just an
  enable switch.
