# lpar_hipersockets_bastion

Configure bastion HiperSockets forwarding for LPAR OpenShift installs.

Used by:

- `bastion_setup_hipersocket_LPAR` (UPI / ABI)
- `boot_LPAR_hcp` (HCP LPAR workers)

## Variables

See `defaults/main.yaml`. Callers pass subchannels, internal IP, interface names, and egress interface.

## Fork note

Extracted in Phase 2 of [hhellbusch's fork](https://github.com/hhellbusch/Ansible-OpenShift-Provisioning); not upstream IBM.
