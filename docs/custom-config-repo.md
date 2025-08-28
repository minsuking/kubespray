# Managing Kubespray Custom Configuration in a Separate Repository

## Why?
- Keep upstream Kubespray code clean
- Version control only your cluster-specific configs
- Easier CI/CD integration

## How?
1. Fork `kubespray` repo (or use it as upstream).
2. Create a new repo (e.g., `my-kubespray-config`).
3. Copy only:
   - `inventory/mycluster/`
   - `group_vars/`
   - `extra_playbooks/` (if any)
4. Add `kubespray` as a Git submodule or Git subtree.
   ```bash
   git submodule add https://github.com/kubernetes-sigs/kubespray.git
