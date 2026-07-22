# acm_infraenv_artifacts

Fetch kernel, initrd, and rootfs from an ACM hub `InfraEnv` and stage them on the bastion for LPAR PXE/HTTP boot.

Used by CIM-driven ABI LPAR installs — Assisted Service runs on the hub, not on the bastion.

## Variables

See `defaults/main.yaml`. Requires `acm.kubeconfig`, `acm.cluster_namespace`, and `acm.infraenv_name` in inventory.

## Fork note

Private fork extension — not upstream IBM.
