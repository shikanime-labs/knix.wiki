<!-- owner: Automata | zone: technical | purpose: Supported knix cluster layouts and how to configure them -->
# Topologies

All layouts use `knix.nixosModules.default` and differ only in
`services.knix` settings. The API endpoint is RKE2's `:9345`.

## Single Node

One machine is both server and worker. `services.knix.enable = true;` with the
default `role = "server"` — control plane, scheduling, and API endpoint on one
host. Good for homelabs, CI runners, and small deployments. Knix also applies
the host tuning RKE2 and Longhorn need: bridge netfilter, overlayfs, BBR,
conntrack limits, and IP forwarding.

## Multi-Server HA

Three or five servers share the control plane. RKE2 forms an etcd quorum, so
the cluster survives one server failure on three nodes or two on five nodes.

1. Generate a shared token: `openssl rand -hex 32 > rke2-token`; store it with
   sops-nix.
2. Every server gets the same `serverAddr` and `tokenFile`, plus its own
   `nodeIP`. The first server to start initializes etcd; the rest join as
   voters.

```nix
services.knix = {
  enable = true;
  serverAddr = "https://server1.example.com:9345";
  tokenFile = config.sops.secrets.rke2-token.path;
  nodeIP = "10.0.0.11";
};
```

## Worker-Only Nodes

`role = "agent"` machines join an existing cluster: same `tokenFile`, but they
rely on `serverAddr` and never run the control plane or etcd. Use them to add
compute without expanding the server pool.

## Mixed Layout

Three servers serve as control plane and etcd voters, plus two or more workers. Point
`serverAddr` at a virtual IP or DNS round-robin so workers and API consumers
always reach a healthy server:

```text
server1 (control plane + etcd voter) ─┐
server2 (control plane + etcd voter) ─┤── cluster API: https://vip:9345
server3 (control plane + etcd voter) ─┘
worker1 (workload only) ──────────────┘
worker2 (workload only) ──────────────┘
```
