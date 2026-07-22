# Refactoring notes (fork)

This fork tracks incremental DRY and maintainability work on IBM Ansible-OpenShift-Provisioning.

| Doc | Purpose |
|-----|---------|
| [`FORK.md`](FORK.md) | Why this is not IBM upstream |
| [`AGENTS.md`](AGENTS.md) | AI agent + engineering principles for this repo |

Upstream: https://github.com/IBM/Ansible-OpenShift-Provisioning

---

## Phase 1 — complete

Branch: `refactor/phase-1-dry`

| Change | Rationale |
|--------|-----------|
| `roles/hcp_approve_agent` | Shared wait/get/patch for HCP agents |
| `boot_LPAR_hcp`, `boot_zvm_nodes_hcp` | Use shared role; fix quoted `when:` clauses |
| `playbooks/0_setup.yaml` | Loop LPAR `host_vars` checks instead of `lpar1/2/3` copy-paste |
| `boot_LPAR_hcp` shell | Fix trailing whitespace after line-continuation backslash |
| `.github/workflows/syntax-check.yaml` | Run `ansible-playbook --syntax-check` on all playbooks |

---

## Phase 2 — in progress (LPAR)

| Change | Status | Rationale |
|--------|--------|-----------|
| `FORK.md`, `AGENTS.md`, README banner | Done | Obvious fork + agent development context |
| `roles/lpar_hipersockets_bastion` | Done | DRY UPI + HCP LPAR bastion HiperSockets setup |
| `bastion_setup_hipersocket_LPAR` | Done | Delegate to shared role |
| `boot_LPAR_hcp` | Done | Delegate HiperSockets block to shared role |
| `boot_LPAR` shell audit | Planned | Trailing `\` scan; optional boot cmdline extract |
| ABI LPAR disk hints (#475) | Planned | Cherry-pick when on ABI path |

---

## Phase 3+ — deferred

- Parameterized `virt-install` role (KVM-heavy)
- Collapse `*_hcp` roles behind install flavor flags
- Node list instead of `lpar1/2/3` hardcoding
- DRY `vars_files` in `5_setup_bastion.yaml`
- z/VM converged HiperSockets in `install_prereqs_bastion_hcp`

Workspace write-up: `devops/ocp/ibm-z/` in [hhellbusch/my-ai-workspace](https://github.com/hhellbusch/my-ai-workspace).
