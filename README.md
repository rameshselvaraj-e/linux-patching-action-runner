# linux-patching-action-runner
linux-patching-action-runner
This error occurs because Ansible cannot find the variable minimum_root_free_mb when executing pre-patch.yml.

In our earlier setup, we created group_vars/all.yml in the repository root. However, Ansible may not automatically load that file when your inventory is located in a separate inventory/ directory.

Let's fix this properly.

Step 1: Verify your directory structure

Your current structure is likely:

linux-patching-automation/
│
├── inventory/
│   ├── production.ini
│   └── staging.ini
│
├── group_vars/
│   └── all.yml
│
├── playbooks/
│   ├── pre-patch.yml
│   ├── patch.yml
│   └── post-patch.yml
│
└── ansible.cfg
Step 2: Move group_vars under inventory

Run these commands from your repository root:

mkdir -p inventory/group_vars

mv group_vars/all.yml inventory/group_vars/all.yml

Your updated structure should be:

linux-patching-automation/
│
├── inventory/
│   ├── production.ini
│   ├── staging.ini
│   └── group_vars/
│       └── all.yml
│
├── playbooks/
│   ├── pre-patch.yml
│   ├── patch.yml
│   └── post-patch.yml
│
├── roles/
│   └── patching/
│
├── .github/
│   └── workflows/
│       └── linux-patching.yml
│
└── ansible.cfg

Ansible automatically loads group_vars/all.yml relative to the inventory directory.

Step 3: Verify the contents of all.yml

Open:

vi inventory/group_vars/all.yml

Make sure it contains:

---
# Patching configuration

patch_reboot_enabled: true

patch_reboot_timeout: 900

patch_serial: 1

patch_exclude_packages: []

# Disk space thresholds in MB

minimum_root_free_mb: 2048

minimum_boot_free_mb: 200

# Report configuration

patch_report_dir: /var/log/ansible-patching

# Critical services

critical_services:
  - ssh

Important: Make sure the file uses valid YAML indentation and that the variable names match those referenced in the playbooks.

Step 4: Verify that Ansible loads the variables

Run:

ansible-inventory \
  -i inventory/production.ini \
  --list

Look for the all group and confirm that it contains:

"minimum_root_free_mb": 2048,
"minimum_boot_free_mb": 200,
"patch_reboot_enabled": true

You can also test the variable directly:

ansible linux_clients \
  -i inventory/production.ini \
  -m debug \
  -a "var=minimum_root_free_mb"

Expected output:

192.168.1.21 | SUCCESS => {
    "minimum_root_free_mb": 2048
}
Step 5: Run the pre-patch playbook again
ansible-playbook \
  -i inventory/production.ini \
  playbooks/pre-patch.yml

The undefined-variable error should now be resolved.

Alternative: Define the variables directly in the playbook

If you prefer not to use group_vars, you can define the values under vars: in pre-patch.yml:

- name: Linux pre-patching validation
  hosts: linux_clients
  become: true
  gather_facts: true

  vars:
    minimum_root_free_mb: 2048
    minimum_boot_free_mb: 200
    patch_report_dir: /var/log/ansible-patching
    critical_services:
      - ssh

  tasks:
    # Existing tasks

However, I recommend keeping shared configuration in inventory/group_vars/all.yml because the same variables are needed by all three playbooks.

One more thing: After fixing this on the Ansible Master, commit and push the change to GitHub so that your GitHub Actions pipeline uses the corrected configuration:

git add .
git commit -m "Fix Ansible group_vars variable loading"
git push origin main

Your next pipeline execution will then use the updated configuration.

for pre-path report should be save in local ansible node for all client servers

Yes. You can save the pre-patch reports on the Ansible Master (control node) instead of saving them on individual client servers.

For example, if you patch 10 Linux servers, the Ansible Master will maintain 10 separate pre-patch reports in a centralized directory.

1. Recommended directory structure

On the Ansible Master:

/home/ansible/linux-patching-automation/
│
├── reports/
│   ├── pre-patch/
│   │   ├── linux01_2026-09-29.txt
│   │   ├── linux02_2026-09-29.txt
│   │   └── linux03_2026-09-29.txt
│   │
│   ├── patch/
│   └── post-patch/
│
├── inventory/
├── playbooks/
│   ├── pre-patch.yml
│   ├── patch.yml
│   └── post-patch.yml
│
└── ansible.cfg

This approach provides centralized reporting and makes it easier to review the status of all client servers before patching.

2. Modify pre-patch.yml

In your existing pre-patch.yml, replace the current report-generation tasks with the following code.


    - name: Create pre-patch report directory on Ansible Master
      ansible.builtin.file:
        path: "{{ playbook_dir }}/../reports/pre-patch"
        state: directory
        mode: '0755'
      delegate_to: localhost
      become: false
      run_once: true

    - name: Save pre-patch report on Ansible Master
      ansible.builtin.copy:
        dest: "{{ playbook_dir }}/../reports/pre-patch/{{ inventory_hostname }}_{{ ansible_date_time.date }}.txt"
        mode: '0644'
        content: |
          ==========================================
                  LINUX PRE-PATCH REPORT
          ==========================================

          Hostname          : {{ inventory_hostname }}
          IP Address        : {{ ansible_host | default(inventory_hostname) }}
          Operating System  : {{ ansible_distribution }} {{ ansible_distribution_version }}
          Kernel Version    : {{ ansible_kernel }}
          Architecture      : {{ ansible_architecture }}

          ==========================================
                  SYSTEM RESOURCE DETAILS
          ==========================================

          Root Free Space   : {{ root_free.stdout }} MB
          Boot Free Space   : {{ boot_free.stdout | default('N/A') }} MB
          Available Memory  : {{ ansible_memfree_mb }} MB

          ==========================================
                  PATCHING INFORMATION
          ==========================================

          Patch Date        : {{ ansible_date_time.date }}
          Patch Time        : {{ ansible_date_time.time }}
          Reboot Required   : {{ 'YES' if (ubuntu_reboot.stat.exists | default(false) or (rhel_reboot.rc | default(0) == 1)) else 'NO' }}

          ==========================================
                  VALIDATION STATUS
          ==========================================

          Pre-Patch Status  : PASSED

          ==========================================
      delegate_to: localhost
      become: false

    - name: Display report location
      ansible.builtin.debug:
        msg: "Pre-patch report saved on Ansible Master for {{ inventory_hostname }}"
How this works

The important configuration is:

delegate_to: localhost

This tells Ansible to execute the report-generation task on the Ansible Master rather than on the client server.

become: false

This ensures the report is created using the local Ansible execution account rather than requiring root privileges on the controller.

{{ playbook_dir }}/../reports/pre-patch/

This resolves the report directory relative to the playbook location, so the report is stored in the repository's reports/pre-patch directory.

Each client gets a separate report using its inventory hostname and date.

Note: The example assumes the existing pre-patch tasks have already registered root_free, boot_free, ubuntu_reboot, and rhel_reboot. Keep those tasks before the report-generation task.

3. Execute the playbook

Run:

ansible-playbook \
  -i inventory/production.ini \
  playbooks/pre-patch.yml

After successful execution, verify the reports on the Ansible Master:

ls -lh reports/pre-patch/

Example output:

-rw-r--r-- 1 ansible ansible  850 Sep 29 22:00 linux01_2026-09-29.txt
-rw-r--r-- 1 ansible ansible  850 Sep 29 22:00 linux02_2026-09-29.txt
-rw-r--r-- 1 ansible ansible  850 Sep 29 22:00 linux03_2026-09-29.txt

View a report:

cat reports/pre-patch/linux01_2026-09-29.txt
4. Important: Keep reports out of GitHub version control

Since the reports are generated dynamically, you should not commit them to GitHub.

Add the following to .gitignore:

# Ansible execution reports
reports/pre-patch/*
reports/patch/*
reports/post-patch/*
!reports/.gitkeep

This allows GitHub to maintain your Ansible code while the Ansible Master retains the execution reports locally.

5. Recommended reporting workflow

For your complete Linux patching automation, I recommend using the same centralized reporting approach for all three playbooks.

Playbook

	

Report location on Ansible Master




pre-patch.yml

	

reports/pre-patch/




patch.yml

	

reports/patch/




post-patch.yml

	

reports/post-patch/

This gives you a centralized record of the patching lifecycle for every client server.

Additional recommendation: Include a unique execution ID or timestamp in the report filenames if you expect to run patching multiple times on the same day. This prevents a subsequent run from overwriting an earlier report.

how to save post path report in local ansible master node and check the validation for pre and post valiadation report

You can configure both pre-patch and post-patch reports to be saved locally on the Ansible Master, with a separate report for every client server. You can also add validation logic to compare the pre-patch and post-patch results and identify whether the server is healthy after patching.

I recommend implementing this with three features:

Centralized reports: Save all reports under the Ansible Master repository's reports/ directory.

Validation status: Record PASSED or FAILED for each check, including disk space, memory, critical services, and reboot status.

Pre/post comparison: Generate a summary showing the kernel version before and after patching, service status, and overall validation result.

1. Recommended directory structure

On your Ansible Master:

linux-patching-automation/
│
├── inventory/
│   ├── production.ini
│   ├── staging.ini
│   └── group_vars/
│       └── all.yml
│
├── playbooks/
│   ├── pre-patch.yml
│   ├── patch.yml
│   └── post-patch.yml
│
├── reports/
│   ├── pre-patch/
│   │   ├── linux01_2026-09-29.txt
│   │   ├── linux02_2026-09-29.txt
│   │   └── linux03_2026-09-29.txt
│   │
│   ├── patch/
│   │   ├── linux01_2026-09-29.txt
│   │   └── linux02_2026-09-29.txt
│   │
│   ├── post-patch/
│   │   ├── linux01_2026-09-29.txt
│   │   ├── linux02_2026-09-29.txt
│   │   └── linux03_2026-09-29.txt
│   │
│   └── summary/
│       └── patch-summary-2026-09-29.txt
│
└── .github/
    └── workflows/
        └── linux-patching.yml
2. Update the pre-patch playbook

Before patching, we need to capture the original system state so that we can compare it with the post-patch state.

The following checks will be recorded:

Validation

	

Expected result




SSH connectivity

	

Successful




Root filesystem

	

At least 2048 MB free




Boot filesystem

	

At least 200 MB free, when mounted




Available memory

	

At least 256 MB




Critical services

	

Running




Kernel version

	

Captured




Operating system

	

Captured




Reboot requirement

	

Recorded




Overall pre-patch status

	

PASSED or FAILED

Add the following tasks to pre-patch.yml

Place these tasks after the existing pre-check tasks.


    # Capture original system state

    - name: Capture pre-patch kernel
      ansible.builtin.command: uname -r
      register: pre_kernel
      changed_when: false

    - name: Capture pre-patch hostname
      ansible.builtin.command: hostname
      register: pre_hostname
      changed_when: false

    - name: Set pre-patch validation status
      ansible.builtin.set_fact:
        pre_patch_status: "PASSED"

    # Create report directory on Ansible Master

    - name: Create pre-patch report directory
      ansible.builtin.file:
        path: "{{ playbook_dir }}/../reports/pre-patch"
        state: directory
        mode: '0755'
      delegate_to: localhost
      become: false
      run_once: true

    # Save report locally on Ansible Master

    - name: Save pre-patch validation report
      ansible.builtin.copy:
        dest: "{{ playbook_dir }}/../reports/pre-patch/{{ inventory_hostname }}_{{ ansible_date_time.date }}.txt"
        mode: '0644'
        content: |
          ==================================================
                    LINUX PRE-PATCH REPORT
          ==================================================

          Hostname          : {{ pre_hostname.stdout }}
          IP Address        : {{ ansible_host | default(inventory_hostname) }}
          Operating System  : {{ ansible_distribution }} {{ ansible_distribution_version }}
          Kernel Version    : {{ pre_kernel.stdout }}
          Architecture      : {{ ansible_architecture }}

          ==================================================
                    SYSTEM RESOURCE VALIDATION
          ==================================================

          Root Free Space   : {{ root_free.stdout }} MB
          Root Validation   : {{ 'PASSED' if root_free.stdout | int >= minimum_root_free_mb else 'FAILED' }}

          Boot Free Space   : {{ boot_free.stdout | default('N/A') }} MB
          Boot Validation   : {{ 'PASSED' if boot_free.rc == 0 and boot_free.stdout | int >= minimum_boot_free_mb else ('SKIPPED' if boot_free.rc != 0 else 'FAILED') }}

          Available Memory  : {{ ansible_memfree_mb }} MB
          Memory Validation : {{ 'PASSED' if ansible_memfree_mb | int >= 256 else 'FAILED' }}

          ==================================================
                    SERVICE VALIDATION
          ==================================================

          {% for service in critical_services %}
          {{ service }} : {{ ansible_facts.services[service + '.service'].state | default('NOT FOUND') }}
          {% endfor %}

          ==================================================
                    PATCHING INFORMATION
          ==================================================

          Patch Date        : {{ ansible_date_time.date }}
          Patch Time        : {{ ansible_date_time.time }}
          Reboot Required   : {{ 'YES' if (ubuntu_reboot.stat.exists | default(false) or (rhel_reboot.rc | default(0) == 1)) else 'NO' }}

          ==================================================
                    OVERALL PRE-PATCH STATUS
          ==================================================

          {{ pre_patch_status }}

          ==================================================
        delegate_to: localhost
        become: false

    - name: Display pre-patch report location
      ansible.builtin.debug:
        msg: "Pre-patch report saved locally for {{ inventory_hostname }}"

Important: This report task assumes the pre-checks have passed. If a task fails before the report-generation step, Ansible stops that host's execution and the report may not be written. For production, use a block/rescue/always structure to capture failed pre-checks as well.

Also, the pre_patch_status fact above is set to PASSED only after successful completion of the preceding checks. It is not a substitute for capturing failures in a rescue block.

3. Update the post-patch playbook

The post-patch playbook should verify the server after updates and reboot.

The most important validations are:

Server responds to Ansible.

Kernel version is captured.

Critical services are running.

Filesystem capacity is sufficient.

No reboot is pending.

Application services are healthy.

Post-patch report is saved on the Ansible Master.

Complete post-patch report tasks

Add the following after your existing post-patch validation tasks in post-patch.yml.


    # Capture post-patch system information

    - name: Capture post-patch kernel
      ansible.builtin.command: uname -r
      register: post_kernel
      changed_when: false

    - name: Capture post-patch hostname
      ansible.builtin.command: hostname
      register: post_hostname
      changed_when: false

    - name: Capture post-patch uptime
      ansible.builtin.command: uptime
      register: post_uptime
      changed_when: false

    # Check root filesystem

    - name: Capture post-patch root filesystem
      ansible.builtin.shell: |
        df -Pm / | awk 'NR==2 {print $4}'
      register: post_root_free
      changed_when: false

    # Verify critical services

    - name: Collect post-patch service facts
      ansible.builtin.service_facts:

    - name: Validate critical services after patching
      ansible.builtin.assert:
        that:
          - ansible_facts.services[item + '.service'] is defined
          - ansible_facts.services[item + '.service'].state == 'running'
        fail_msg: "Post-patch service validation failed: {{ item }}"
        success_msg: "{{ item }} is running"
      loop: "{{ critical_services }}"

    # Verify reboot status

    - name: Check pending reboot on Ubuntu
      ansible.builtin.stat:
        path: /var/run/reboot-required
      register: post_ubuntu_reboot
      when: ansible_os_family == "Debian"

    - name: Check pending reboot on RHEL
      ansible.builtin.command: needs-restarting -r
      register: post_rhel_reboot
      changed_when: false
      failed_when: post_rhel_reboot.rc not in [0, 1]
      when: ansible_os_family == "RedHat"

    # Set overall status

    - name: Set post-patch validation status
      ansible.builtin.set_fact:
        post_patch_status: >-
          {{
            'PASSED'
            if (
              post_root_free.stdout | int >= minimum_root_free_mb
              and
              (
                not (post_ubuntu_reboot.stat.exists | default(false))
                if ansible_os_family == 'Debian'
                else post_rhel_reboot.rc == 0
              )
            )
            else 'FAILED'
          }}

    # Create report directory on Ansible Master

    - name: Create post-patch report directory
      ansible.builtin.file:
        path: "{{ playbook_dir }}/../reports/post-patch"
        state: directory
        mode: '0755'
      delegate_to: localhost
      become: false
      run_once: true

    # Save post-patch report locally

    - name: Save post-patch validation report
      ansible.builtin.copy:
        dest: "{{ playbook_dir }}/../reports/post-patch/{{ inventory_hostname }}_{{ ansible_date_time.date }}.txt"
        mode: '0644'
        content: |
          ==================================================
                    LINUX POST-PATCH REPORT
          ==================================================

          Hostname          : {{ post_hostname.stdout }}
          IP Address        : {{ ansible_host | default(inventory_hostname) }}
          Operating System  : {{ ansible_distribution }} {{ ansible_distribution_version }}
          Kernel Version    : {{ post_kernel.stdout }}
          Uptime            : {{ post_uptime.stdout }}

          ==================================================
                    SYSTEM RESOURCE VALIDATION
          ==================================================

          Root Free Space   : {{ post_root_free.stdout }} MB
          Root Validation   : {{ 'PASSED' if post_root_free.stdout | int >= minimum_root_free_mb else 'FAILED' }}

          ==================================================
                    SERVICE VALIDATION
          ==================================================

          {% for service in critical_services %}
          {{ service }} : {{ ansible_facts.services[service + '.service'].state | default('NOT FOUND') }}
          {% endfor %}

          ==================================================
                    REBOOT VALIDATION
          ==================================================

          Reboot Pending    : {{ 'YES' if (post_ubuntu_reboot.stat.exists | default(false) or (post_rhel_reboot.rc | default(0) == 1)) else 'NO' }}

          ==================================================
                    OVERALL POST-PATCH STATUS
          ==================================================

          {{ post_patch_status }}

          ==================================================
        delegate_to: localhost
        become: false

    - name: Display post-patch report location
      ansible.builtin.debug:
        msg: "Post-patch report saved locally for {{ inventory_hostname }}"

Note: The post-patch status calculation above covers root disk space and reboot status. The preceding service assertions stop the play on a failed service check, but the report will not be written for that host if an assertion fails. To capture all failures in a report, the more complete production approach is to collect check results without immediately failing, write the report in an always section, and then fail the play if any check did not pass.

4. Compare pre-patch and post-patch reports

You can use a separate validation script on the Ansible Master to compare the reports.

For example:

Validation

	

Pre-patch

	

Post-patch

	

Expected




Server connectivity

	

PASSED

	

PASSED

	

Both passed




Kernel version

	

5.15.0-100

	

5.15.0-150

	

Capture change




Root free space

	

8000 MB

	

6500 MB

	

Above threshold




SSH service

	

Running

	

Running

	

Both running




Reboot pending

	

No

	

No

	

No pending reboot




Overall status

	

PASSED

	

PASSED

	

Both passed

A kernel version change is not mandatory for every successful patch run. Some updates do not require a kernel upgrade.

Create a comparison script

Save as scripts/compare-patch-reports.sh:

#!/bin/bash

set -euo pipefail

REPORT_DIR="$(dirname "$0")/../reports"
DATE="$(date +%F)"

PRE_DIR="$REPORT_DIR/pre-patch"
POST_DIR="$REPORT_DIR/post-patch"
SUMMARY_DIR="$REPORT_DIR/summary"

mkdir -p "$SUMMARY_DIR"

SUMMARY="$SUMMARY_DIR/patch-summary-$DATE.txt"

echo "LINUX PATCHING VALIDATION SUMMARY" > "$SUMMARY"
echo "Date: $DATE" >> "$SUMMARY"
echo "========================================" >> "$SUMMARY"

for PRE_REPORT in "$PRE_DIR"/*_"$DATE".txt; do

    [ -f "$PRE_REPORT" ] || continue

    HOST=$(basename "$PRE_REPORT" "_$DATE.txt")
    POST_REPORT="$POST_DIR/${HOST}_$DATE.txt"

    echo "" >> "$SUMMARY"
    echo "HOST: $HOST" >> "$SUMMARY"

    if [ ! -f "$POST_REPORT" ]; then
        echo "STATUS: POST-PATCH REPORT MISSING" >> "$SUMMARY"
        continue
    fi

    PRE_KERNEL=$(grep "Kernel Version" "$PRE_REPORT" | head -1 | awk -F: '{print $2}' | xargs)
    POST_KERNEL=$(grep "Kernel Version" "$POST_REPORT" | head -1 | awk -F: '{print $2}' | xargs)

    PRE_STATUS=$(tail -n 4 "$PRE_REPORT" | grep -E 'PASSED|FAILED' | tail -1 | xargs)
    POST_STATUS=$(tail -n 4 "$POST_REPORT" | grep -E 'PASSED|FAILED' | tail -1 | xargs)

    echo "Pre-patch status: $PRE_STATUS" >> "$SUMMARY"
    echo "Post-patch status: $POST_STATUS" >> "$SUMMARY"
    echo "Kernel before: $PRE_KERNEL" >> "$SUMMARY"
    echo "Kernel after: $POST_KERNEL" >> "$SUMMARY"

    if [ "$PRE_STATUS" = "PASSED" ] && [ "$POST_STATUS" = "PASSED" ]; then
        echo "FINAL VALIDATION: PASSED" >> "$SUMMARY"
    else
        echo "FINAL VALIDATION: FAILED" >> "$SUMMARY"
    fi

    echo "----------------------------------------" >> "$SUMMARY"

done

cat "$SUMMARY"

Make it executable:

chmod +x scripts/compare-patch-reports.sh

Run it:

./scripts/compare-patch-reports.sh

The resulting summary will be saved in:

reports/summary/patch-summary-2026-09-29.txt

This script is a basic text-report comparison. For a more robust implementation, I recommend generating structured JSON reports directly from Ansible and comparing their validation fields rather than parsing human-readable text.

5. Configure GitHub Actions to save reports locally

Since your GitHub Actions runner is installed on the Ansible Master, the report files generated by delegate_to: localhost will be written to the runner's local filesystem.

Add the following step at the end of your GitHub Actions patch job:

      - name: Generate patch validation summary
        if: always()
        run: |
          chmod +x scripts/compare-patch-reports.sh
          ./scripts/compare-patch-reports.sh

However, remember that GitHub Actions checks out the repository into its own workspace. Therefore, the reports will be stored in that workspace, not necessarily in your permanent repository directory.

For persistent local reports, configure an explicit report directory outside the runner's temporary workspace, for example:

      - name: Create permanent report directory
        run: |
          mkdir -p /var/log/ansible-patching/reports

Then set the report path in your Ansible configuration:

patch_report_dir: /var/log/ansible-patching/reports

Use this path in your report tasks instead of {{ playbook_dir }}/../reports/.

Ensure the runner account has permission to write to this directory.

6. Final recommended workflow

GitHub Actions — Start Patching

Pre-patch validation

Check disk, memory, services, connectivity, and reboot state

Save pre-patch reports on Ansible Master

Apply OS patches and reboot if required

Post-patch validation

Check connectivity, kernel, services, disk space, and reboot state

Save post-patch reports on Ansible Master

Compare results and generate final summary

Expected final report
LINUX PATCHING VALIDATION SUMMARY
Date: 2026-09-29
========================================

HOST: linux01

Pre-patch status: PASSED
Post-patch status: PASSED

Kernel before: 5.15.0-100-generic
Kernel after:  5.15.0-150-generic

FINAL VALIDATION: PASSED

----------------------------------------

HOST: linux02

Pre-patch status: PASSED
Post-patch status: FAILED

Kernel before: 5.15.0-100-generic
Kernel after:  5.15.0-150-generic

FINAL VALIDATION: FAILED

----------------------------------------

This gives you a centralized audit trail and makes it possible to identify which client servers passed or failed validation after patching.

My recommendation: For your GitHub Actions implementation, use a unique execution ID for each patching run and generate reports under that ID. This will prevent reports from different patching runs on the same day from overwriting each other and will make troubleshooting much easier.
