# Linux patching automation (Ubuntu and RHEL)

This project is intended to live at:

`/data/linux-patching-action-runner`

The GitHub Actions self-hosted runner remains installed separately at:

`/home/itadmin/actions-runner`

The workflow deliberately does **not** use `actions/checkout`. It updates the existing Git clone at `PROJECT_DIR` and runs every Ansible command with that directory as its working directory. Reports are written on the Ansible control node under the absolute path:

`/data/linux-patching-action-runner/reports/<run_id>/<phase>/<hostname>.json`

## Files

- `ansible.cfg`: Ansible defaults, inventory, SSH key and log path.
- `inventory/hosts.ini`: put real Ubuntu and RHEL hostnames/IP addresses here.
- `group_vars/all/main.yml`: shared variables.
- `playbooks/prepatch.yml`: connectivity, disk space and available update checks.
- `playbooks/patch.yml`: package updates, reboot detection and reboot.
- `playbooks/postpatch.yml`: disk, reboot and failed-service validation.
- `.github/workflows/patch-linux.yml`: manual workflow with full/prepatch/patch/postpatch choices.

## Before use

1. Replace example inventory entries and addresses with your actual servers.
2. Confirm `ansible_user` is the SSH login account on target servers. This is not necessarily `itadmin`.
3. Confirm `/home/itadmin/.ssh/id_rsa` is the correct private key and `itadmin` can read it.
4. Ensure the target SSH account has the required sudo privileges.
5. Install Ansible on the runner host and verify connectivity:
   `ansible linux -i inventory/hosts.ini -m ping`
6. Ensure the runner service runs as `itadmin`, and that `itadmin` can write to `/data/linux-patching-action-runner`.
7. Configure Git authentication for `git pull --ff-only origin main` under the runner service account. For a private repository, use an appropriately scoped deploy key or credential.
8. Commit and push the workflow and project files to the repository's `main` branch.

## Run manually

From the project directory:

```bash
cd /data/linux-patching-action-runner

ansible-playbook -i inventory/hosts.ini playbooks/prepatch.yml \
  --limit linux -e "run_id=manual-001" \
  -e "report_base_dir=/data/linux-patching-action-runner/reports"

ansible-playbook -i inventory/hosts.ini playbooks/patch.yml \
  --limit linux -e "run_id=manual-001" \
  -e "report_base_dir=/data/linux-patching-action-runner/reports"

ansible-playbook -i inventory/hosts.ini playbooks/postpatch.yml \
  --limit linux -e "run_id=manual-001" \
  -e "report_base_dir=/data/linux-patching-action-runner/reports"
```

Use the same run ID for all phases.

## Important notes

- The inventory examples use documentation-only IP addresses. Replace them.
- The default remote SSH user is `ansible`; change it if your target servers use another account.
- Ubuntu prepatch runs `apt update` to refresh metadata; it does not upgrade packages.
- RHEL reboot detection uses `needs-restarting -r`. The patch playbook installs `dnf-plugins-core` on RHEL 8+ or `yum-utils` on RHEL 7.
- Postpatch reports failed systemd services. By default, failed services are reported but do not fail validation. Set `fail_on_failed_services: true` after establishing an acceptable baseline if you want them to fail the play.
- Test against non-production hosts first and use an approved maintenance window.
- The workflow's typed `PATCH` input is a confirmation check, not a substitute for GitHub Environment reviewer protection.
- If your Git default branch is not `main`, update the `git pull` command in the workflow.

