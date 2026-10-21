<!-- owner: Automata | zone: technical | purpose: Index of the knix wiki -->
# Knix

Opinionated NixOS module set for bootstrapping an RKE2 cluster: a solid default
cluster layout with a small public option surface under `services.knix.*`,
shipped as a NixOS module, `knix.nixosModules.default`, from a flake.

- Upstream: <https://github.com/shikanime-labs/knix>
- Language: Nix
- License: Apache-2.0

## Pages

### Reference

- [Modules](Modules.md) — every module under `modules/`, what each enables, and its key options.

### Operations

- [Topologies](Topologies.md) — single-node, multi-server HA, worker-only, and mixed cluster layouts.
