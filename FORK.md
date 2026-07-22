# Fork notice

**This is not the IBM upstream repository.**

| | |
|---|---|
| **Upstream** | [IBM/Ansible-OpenShift-Provisioning](https://github.com/IBM/Ansible-OpenShift-Provisioning) |
| **This fork** | [hhellbusch/Ansible-OpenShift-Provisioning](https://github.com/hhellbusch/Ansible-OpenShift-Provisioning) |
| **Maintainer** | Henry Hellbusch — private lab / learning fork |
| **Upstream PRs** | Not planned at this time |

## Why this fork exists

1. **LPAR-focused** OpenShift provisioning on IBM Z — our primary install path.
2. **Maintainability** — incremental DRY refactors without waiting on upstream review cycles.
3. **AI-assisted development** — structured for agents; see [`AGENTS.md`](AGENTS.md).

Upstream docs remain authoritative for operator runbooks:  
https://ibm.github.io/Ansible-OpenShift-Provisioning/

## Sync policy

```bash
git fetch upstream
git merge upstream/main    # on your working branch; resolve LPAR conflicts only
```

Cherry-pick from upstream when needed; do not assume this fork tracks `main` automatically.

## Refactor tracking

- [`REFACTORING.md`](REFACTORING.md) — phases and branch notes
- [`AGENTS.md`](AGENTS.md) — how to work on this repo with AI agents

Workspace context (reviews, mental models):  
[hhellbusch/my-ai-workspace — `devops/ocp/ibm-z/`](https://github.com/hhellbusch/my-ai-workspace/tree/main/devops/ocp/ibm-z)
