# Agent context — Ansible-OpenShift-Provisioning (fork)

> Read [`FORK.md`](FORK.md) first. This is **hhellbusch's private fork** of IBM's Z/LinuxONE OpenShift automation — not upstream.

---

## Identity

| Field | Value |
|-------|--------|
| **Goal** | **CIM-driven ABI on LPAR** — hub runs Assisted Service; AOP boots LPARs via HMC |
| **Upstream** | IBM maintains feature velocity; we maintain **LPAR maintainability** |
| **Not in scope** | Upstream PRs, z/VM-only paths, HCP KubeVirt — unless explicitly requested |

**Before changing code:** read [`REFACTORING.md`](REFACTORING.md) for phase boundaries. Prefer extending completed phases over starting new architectural rewrites.

---

## Repository map

```
playbooks/
  0_setup.yaml … 7_ocp_verification.yaml   # phased pipeline; site.yaml orchestrates
roles/
  boot_LPAR, boot_LPAR_hcp, create_lpar …   # LPAR — our focus
  boot_zvm_*, *_hcp                        # HCP forks — touch only when task requires
inventories/default/
  group_vars/   env.* tree (UPI/ABI)
  host_vars/    per LPAR/KVM host
playbooks/secrets.yaml, group_vars/hcp.yaml   # HCP variable tree (separate from env.*)
```

### Variable trees (do not conflate)

| Tree | Used by | Secrets path |
|------|---------|--------------|
| `env.*` | UPI, ABI, classic LPAR | `inventories/.../group_vars/secrets.yaml` |
| `hcp.*` | Hosted control plane | `playbooks/secrets.yaml` + `hcp.yaml` |

Refactor goal (long-term): one internal spec with adapters — **not** a single giant PR.

### LPAR install paths in this repo

| Method | Key roles |
|--------|-----------|
| **UPI** | `create_lpar`, `boot_LPAR`, `bastion_setup_hipersocket_LPAR` |
| **ABI + CIM** (chosen) | `boot_LPAR`, hub `InfraEnv` / agent registration — **no** bastion assisted-service |
| **HCP** (LPAR workers) | `boot_LPAR_hcp`, `hcp_approve_agent` |

---

## Engineering principles (pragmatic)

Apply as lenses, not a checklist. Name trade-offs when they conflict.

| Principle | Here |
|-----------|------|
| **KISS** | Prefer one extracted role over a framework. Mechanical PRs beat clever abstractions. |
| **SRP** | A role does one phase of LPAR lifecycle (boot, approve agent, HiperSockets bastion). Playbooks orchestrate. |
| **DRY** | Extract when the **same** block appears twice **and** will diverge — not on first coincidence. |
| **YAGNI** | No `ibm.aop` collection, no full `*_hcp` collapse, until the current phase proves insufficient. |
| **Phased** | make it work → make it right → make it fast. Phase 1 before Phase 2. |

### Ansible-specific rules

1. **FQCN** — `ansible.builtin.shell`, not bare `shell`.
2. **`when:`** — boolean expressions **without** wrapping quotes (`when: foo \| lower == 'bar'`, not `when: "{{ foo }}"`).
3. **Roles, not role guts** — use `ansible.builtin.include_role` / `roles:`; avoid `include_tasks: ../roles/foo/tasks/main.yaml` in new code.
4. **Shell** — use modules when available; audit multi-line shell for trailing whitespace after `\`.
5. **Tags** — add tags when touching a role used in long playbooks (enables selective reruns).
6. **Secrets** — never commit `secrets.yaml`; only templates.

### What not to do

- Do not merge upstream `main` blindly — large disconnected PRs may land without notice.
- Do not refactor KVM/z/VM roles while working LPAR tasks.
- Do not rename `env.z.lpar1/2/3` globally until node-list phase is scoped.
- Do not open upstream PRs unless the user explicitly changes strategy.

---

## Refactor phases

| Phase | Status | Focus |
|-------|--------|-------|
| **1** | Done | `hcp_approve_agent`, LPAR host_vars loop, `when:` fixes, syntax-check CI |
| **2** | Done | `lpar_hipersockets_bastion`, `FORK.md`, `AGENTS.md` |
| **3** | **Active** | `acm_abi_boot_lpar.yaml`, `acm_infraenv_artifacts`, `boot_LPAR_acm` |
| **4** | Planned | Cherry-pick #475; optional HCP → shared artifact role |

Details: [`REFACTORING.md`](REFACTORING.md)

---

## Agent workflow

### Starting a session

1. `git status` / `git log -3` — truth anchor.
2. Read `REFACTORING.md` — which phase is active?
3. Confirm install path (UPI / ABI / HCP LPAR) with user if unclear.
4. `ansible-playbook --syntax-check playbooks/<touched>.yaml` when Ansible is available.

### Making changes

- **One concern per commit** — extract role, fix bug, docs: separate commits.
- **Touch ≤5 files** when possible; call out wider scope before proceeding.
- **Leave it slightly better** — if you edit a role, fix quoted `when:` in that file only.
- Update `REFACTORING.md` when a phase item completes.

### Testing (limited)

| Check | Command |
|-------|---------|
| Syntax | `ansible-playbook --syntax-check playbooks/*.yaml` |
| CI | `.github/workflows/syntax-check.yaml` on push |
| Molecule | Not yet — do not add unless requested |

No LPAR hardware in CI — validate logic and syntax; flag unverified runtime behavior inline.

---

## Key extracted roles (fork-specific)

| Role | Purpose |
|------|---------|
| `hcp_approve_agent` | Wait for HCP agent, resolve disk path, patch approval |
| `lpar_hipersockets_bastion` | Bastion HiperSockets enable, IP, forwarding, masquerade |
| `acm_infraenv_artifacts` | Pull kernel/initrd/rootfs from hub `InfraEnv` |
| `boot_LPAR_acm` | HMC LPAR boot for CIM-driven ABI agent registration |

---

## External references

| Resource | URL |
|----------|-----|
| Upstream docs | https://ibm.github.io/Ansible-OpenShift-Provisioning/ |
| Workspace Z domain | `devops/ocp/ibm-z/` in [my-ai-workspace](https://github.com/hhellbusch/my-ai-workspace) |
| CIM ABI LPAR runbook | `devops/ocp/ibm-z/cim-abi-lpar.md` |
| Code review notes | `devops/ocp/ibm-z/ansible-openshift-provisioning-review.md` (workspace) |

---

## Collaboration

Upstream contact (when human outreach is appropriate): Amadeus Podvratnik — `pod@de.ibm.com` (listed on upstream docs site).

This fork is private maintenance until otherwise noted.
