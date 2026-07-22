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
| `playbooks/0_setup.yaml` | Loop LPAR `host_vars` checks |
| `boot_LPAR_hcp` shell | Fix trailing whitespace after line-continuation backslash |
| `.github/workflows/syntax-check.yaml` | Playbook syntax-check on PR |

---

## Phase 2 — complete

| Change | Rationale |
|--------|-----------|
| `FORK.md`, `AGENTS.md`, README banner | Fork + agent development context |
| `roles/lpar_hipersockets_bastion` | DRY UPI + HCP LPAR HiperSockets bastion setup |

---

## Phase 3 — CIM ABI LPAR (in progress)

| Change | Status | Rationale |
|--------|--------|-----------|
| `roles/acm_infraenv_artifacts` | Done | Fetch kernel/initrd/rootfs from hub `InfraEnv` |
| `roles/acm_lpar_agent_params` | Done | Agent parm files for LPAR (hub rootfs URL) |
| `roles/boot_LPAR_acm` | Done | HMC boot using hub-staged artifacts |
| `playbooks/acm_abi_boot_lpar.yaml` | Done | Orchestrate CIM-driven LPAR agent boot |
| `acm:` inventory vars | Done | `all.yaml.template` section |
| Cherry-pick #475 disk hints | Planned | LPAR `rootDeviceHints` for ABI |
| Refactor HCP roles to use `acm_infraenv_artifacts` | Deferred | DRY with `setup_for_agents_hcp` |

Workspace runbook: `devops/ocp/ibm-z/cim-abi-lpar.md` in [my-ai-workspace](https://github.com/hhellbusch/my-ai-workspace).

---

## Phase 4+ — deferred

- Collapse `*_hcp` roles
- `virt-install` parameterization
- Node list instead of `lpar1/2/3`
- `5_setup_bastion.yaml` vars_files DRY
