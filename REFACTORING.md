# Refactoring notes (fork)

This fork tracks incremental DRY and maintainability work on IBM Ansible-OpenShift-Provisioning.
Upstream: https://github.com/IBM/Ansible-OpenShift-Provisioning

## Branch `refactor/phase-1-dry`

| Change | Rationale |
|--------|-----------|
| `roles/hcp_approve_agent` | Shared wait/get/patch for HCP agent approval |
| `boot_LPAR_hcp`, `boot_zvm_nodes_hcp` | Use shared role; fix quoted `when:` clauses |
| `playbooks/0_setup.yaml` | Loop LPAR `host_vars` checks instead of `lpar1/2/3` copy-paste |
| `boot_LPAR_hcp` shell | Fix trailing whitespace after line-continuation backslash |
| `.github/workflows/syntax-check.yaml` | Run `ansible-playbook --syntax-check` on all playbooks |

## Planned (Phase 2+)

- Parameterized `virt-install` role
- Collapse `*_hcp` roles behind install flavor flags
- Node list instead of `lpar1/2/3` hardcoding
- DRY `vars_files` in `5_setup_bastion.yaml`

See workspace write-up: `devops/ocp/ibm-z/ansible-openshift-provisioning-review.md` in [hhellbusch/my-ai-workspace](https://github.com/hhellbusch/my-ai-workspace).
