<!-- owner: Automata | zone: technical | purpose: Reference of knix NixOS modules and their options -->
# Modules

Everything is imported through `modules/default.nix`, which pulls in the eight
modules below. All options live under `services.knix`.

## Core

- `knix.nix` — the top-level module. `services.knix.enable`, plus:
  - `role` — `server` by default, or `agent`.
  - `auditPolicy` — the kube-apiserver audit policy as an attrset, `null` by
    default; when set on the server role, `rke2.nix` renders it and hands it
    to RKE2.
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
  conntrack/neighbor-table limits, IPv4/IPv6 forwarding, and the IPv6 egress
  firewall — ULA/link-local allowed, global IPv6 rejected on the cluster
  interface with a UDP/53 carve-out so resolvers learned via RA/DHCPv6 stay
  reachable (hostNetwork DNS depends on it). When `auditPolicy` is set on the
  server role it is rendered as JSON (valid YAML) to
  `/etc/rancher/rke2/audit-policy.yaml` through `environment.etc` and added to
  the `rke2-server` unit's `restartTriggers`, so policy edits restart the
  apiserver.

## Networking

- `canal.nix` — Canal CNI, on by default. `backend` takes `host-gw`, `vxlan`, or
  `wireguard`, which is the default.
- `multus.nix` — Multus CNI meta-plugin, on by default, with `extraConfig`
  merged into the `HelmChartConfig` values.
- `coredns.nix` — CoreDNS node caching, on by default, with the same `extraConfig`
  pattern. It also exposes CoreDNS metrics: the rendered `HelmChartConfig` sets
  `prometheus.service.enabled = true`, and a `node-local-dns` scrape job
  targeting `scrapeAddress` (default `127.0.0.1:9253`, the node-local DNS
  metrics served over loopback on every node) is contributed through
  `services.knix.prometheus.extraScrapeConfigs`. Like the `kube-etcd` and
  `kube-proxy` jobs, a relabel rule rewrites `instance` to the hostname, so
  each node's cache/forward stats are attributed to that node rather than
  merged behind one ClusterIP target.

## Addons

- `flux.nix` — Flux CD GitOps, on by default, with `version`, `instance`,
  and `operator` chart settings, each taking a version plus `extraConfig`.
- `longhorn.nix` — persistent storage, on by default, with `mountRoot`
  scanned for extra disks and defaulting to `/mnt`, and
  `storageReservedPercentageForDefaultDisk` defaulting to 30.
- `prometheus.nix` — monitoring, on by default. On the server role it exposes the
  control plane for scraping (controller-manager and scheduler
  `bind-address=0.0.0.0`, RKE2 supervisor metrics) and feeds the built-in
  `kube-etcd` (`127.0.0.1:2381`) and `kube-proxy` (`127.0.0.1:10249`) jobs to
  prometheus and vmagent. Both loopback jobs carry a `relabel_configs` rule that
  rewrites `instance` to `config.networking.hostName`, so the etcd and kube-proxy
  series are attributed to the node rather than to `127.0.0.1`.
  `extraScrapeConfigs` — a list of raw scrape configs — is appended to those
  built-in jobs; other modules such as `coredns.nix` contribute their jobs
  through it.
