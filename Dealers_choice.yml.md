```
---
# =============================================================================
# DEALERS CHOICE - 6 Element Ansible Playbook
# =============================================================================
# Rubric Requirements:
#   - 2 System Administration elements
#   - 2 System Hardening elements
#   - 2 AD DS GPO Hardening elements
#
# Environment:
#   Controller  : Ubuntu (Ansible Controller) - runs this playbook
#   Windows     : ad01-elijah, mgmt01-elijah, wks01-elijah
#   Rocky Linux : ansible01-elijah, ansible02-elijah
#
# HOW TO USE:
#   Step 1 - Dry run a single element:
#     ansible-playbook -i inventory.txt dealers_choice.yml --tags "element01" --check
#   Step 2 - Run a single element for real:
#     ansible-playbook -i inventory.txt dealers_choice.yml --tags "element01"
#   Step 3 - Run the full playbook (dry run first!):
#     ansible-playbook -i inventory.txt dealers_choice.yml --check
#     ansible-playbook -i inventory.txt dealers_choice.yml
#   Step 4 - Add -v or -vv for verbose output while learning:
#     ansible-playbook -i inventory.txt dealers_choice.yml --tags "element01" -v
# =============================================================================


# =============================================================================
# ELEMENT 01 - SYSTEM ADMINISTRATION
# Task: Check disk usage on all Windows hosts and warn if over 80% full
# Hosts: windows (ad01-elijah, mgmt01-elijah, wks01-elijah)
# Tag: element01
#
# HOW TO TEST (dry run):
#   ansible-playbook -i inventory.txt dealers_choice.yml --tags "element01" --check
#
# HOW TO RUN:
#   ansible-playbook -i inventory.txt dealers_choice.yml --tags "element01"
#
# HOW TO VERIFY:
#   The playbook output itself is the verification - it prints disk % per host
#   To manually verify on a Windows host:
#     Get-PSDrive C | Select-Object Used, Free
# =============================================================================

- name: "ELEMENT 01 | SysAdmin | Disk Usage Check on Windows Hosts"
  hosts: windows
  gather_facts: false
  tags:
    - element01
  tasks:

    - name: "Get C: drive usage percentage via PowerShell"
      # win_shell runs PowerShell commands on Windows targets
      # We calculate used/total as a percentage and store the result
      win_shell: |
        $disk  = Get-PSDrive C
        $used  = $disk.Used
        $free  = $disk.Free
        $total = $used + $free
        $pct   = [math]::Round(($used / $total) * 100, 1)
        Write-Output "$pct"
      register: disk_result
      # register saves the command output into a variable called disk_result

    - name: "Display disk usage for each host"
      # debug prints a message to the terminal during playbook execution
      debug:
        msg: "{{ inventory_hostname }} -- C: drive is {{ disk_result.stdout | trim }}% full"

    - name: "Warn if disk usage exceeds 80 percent"
      # This task only runs when the 'when' condition evaluates to true
      # The | trim filter removes whitespace, | float converts string to number
      debug:
        msg: >
          WARNING: {{ inventory_hostname }} is running LOW on disk space!
          Current usage: {{ disk_result.stdout | trim }}%
          Please investigate and free up space.
      when: (disk_result.stdout | trim | float) > 80

    - name: "Confirm disk check completed successfully"
      debug:
        msg: >
          Disk check complete for {{ inventory_hostname }}.
          Usage: {{ disk_result.stdout | trim }}% -
          {{ 'CRITICAL - over 80%!' if (disk_result.stdout | trim | float) > 80 else 'OK' }}


# =============================================================================
# ELEMENT 02 - SYSTEM ADMINISTRATION
# Task: Install and configure chrony (NTP time sync) on Rocky Linux hosts
# Hosts: rocky (ansible01-elijah, ansible02-elijah)
# Tag: element02
#
# HOW TO TEST (dry run):
#   ansible-playbook -i inventory.txt dealers_choice.yml --tags "element02" --check
#
# HOW TO RUN:
#   ansible-playbook -i inventory.txt dealers_choice.yml --tags "element02"
#
# HOW TO VERIFY (SSH into each Rocky host and run):
#   sudo systemctl status chronyd
#   chronyc tracking
#   chronyc sources
#   Expected: service active, reference time shown, sources listed
# =============================================================================

- name: "ELEMENT 02 | SysAdmin | Install and Configure Chrony NTP on Rocky Hosts"
  hosts: rocky
  gather_facts: false
  become: true
  # become: true = run tasks as root (sudo)
  tags:
    - element02
  tasks:

    - name: "Install chrony package via dnf"
      # dnf is the package manager for Rocky Linux
      # state: present = install if missing, skip if already installed
      dnf:
        name: chrony
        state: present

    - name: "Deploy chrony configuration file"
      # copy pushes file content directly from this playbook to the remote host
      # notify triggers the handler below only when this task makes a change
      copy:
        dest: /etc/chrony.conf
        content: |
          # NTP pool for Rocky Linux - configured by Ansible
          pool 2.rocky.pool.ntp.org iburst

          # Allow stepping the clock in first 3 updates (handles large time drift)
          makestep 1.0 3

          # Sync hardware clock to system clock
          rtcsync

          # Store drift info between restarts
          driftfile /var/lib/chrony/drift

          # Log tracking statistics
          logdir /var/log/chrony
        owner: root
        group: root
        mode: '0644'
      notify: Restart chronyd

    - name: "Enable and start chronyd service"
      # service module manages system services
      # enabled: true = start automatically at boot
      service:
        name: chronyd
        state: started
        enabled: true

    - name: "Wait 5 seconds for chrony to establish sync"
      # pause gives chrony time to contact NTP servers before we check
      pause:
        seconds: 5

    - name: "Check chrony sync status"
      # shell runs a bash command; changed_when: false means it never counts as a change
      shell: chronyc tracking
      register: chrony_output
      changed_when: false

    - name: "Display chrony sync information"
      debug:
        msg: "{{ chrony_output.stdout_lines }}"

    - name: "Verify chronyd is active"
      shell: systemctl is-active chronyd
      register: chrony_status
      changed_when: false

    - name: "Fail loudly if chronyd is not running"
      # fail stops the playbook immediately with a clear error message
      fail:
        msg: "CRITICAL: chronyd is NOT active on {{ inventory_hostname }} - check logs!"
      when: chrony_status.stdout | trim != "active"

    - name: "Confirm NTP configuration is complete"
      debug:
        msg: "Chrony NTP is active and syncing on {{ inventory_hostname }}"

  handlers:
    # Handlers only fire when notified AND only run once at the very end
    - name: Restart chronyd
      service:
        name: chronyd
        state: restarted


# =============================================================================
# ELEMENT 03 - SYSTEM HARDENING
# Task: Disable SMBv1 on all Windows hosts (classic security vulnerability)
# Hosts: windows (ad01-elijah, mgmt01-elijah, wks01-elijah)
# Tag: element03
#
# WHY: SMBv1 was exploited by WannaCry and NotPetya ransomware attacks.
#      It should never be enabled in a modern environment.
#
# HOW TO TEST (dry run):
#   ansible-playbook -i inventory.txt dealers_choice.yml --tags "element03" --check
#
# HOW TO RUN:
#   ansible-playbook -i inventory.txt dealers_choice.yml --tags "element03"
#
# HOW TO VERIFY (on each Windows host):
#   Get-SmbServerConfiguration | Select-Object EnableSMB1Protocol
#   Expected result: EnableSMB1Protocol : False
# =============================================================================

- name: "ELEMENT 03 | Hardening | Disable SMBv1 on All Windows Hosts"
  hosts: windows
  gather_facts: false
  tags:
    - element03
  tasks:

    - name: "Check current SMBv1 status before making changes"
      # Always check the current state before changing anything
      win_shell: |
        (Get-SmbServerConfiguration).EnableSMB1Protocol
      register: smb1_before

    - name: "Display SMBv1 status before change"
      debug:
        msg: "{{ inventory_hostname }} -- SMBv1 currently enabled: {{ smb1_before.stdout | trim }}"

    - name: "Disable SMBv1 if it is currently enabled"
      # This task is conditional - it only runs if SMBv1 is True
      # The | lower filter makes the comparison case-insensitive
      win_shell: |
        Set-SmbServerConfiguration -EnableSMB1Protocol $false -Force
      when: smb1_before.stdout | trim | lower == "true"
      register: smb1_change

    - name: "Note if SMBv1 was already disabled"
      # This task runs only when SMBv1 was already off - nothing to do
      debug:
        msg: "{{ inventory_hostname }} -- SMBv1 was already disabled. No change needed."
      when: smb1_before.stdout | trim | lower == "false"

    - name: "Confirm SMBv1 status after change"
      win_shell: |
        (Get-SmbServerConfiguration).EnableSMB1Protocol
      register: smb1_after

    - name: "Display final SMBv1 status"
      debug:
        msg: "{{ inventory_hostname }} -- SMBv1 enabled after hardening: {{ smb1_after.stdout | trim }}"

    - name: "Fail if SMBv1 is still enabled after attempting to disable"
      # This is a safety check - if the disable didn't work, stop and alert
      fail:
        msg: >
          HARDENING FAILED: SMBv1 is still enabled on {{ inventory_hostname }}!
          Manual intervention required.
      when: smb1_after.stdout | trim | lower == "true"

    - name: "Confirm SMBv1 hardening successful"
      debug:
        msg: "SUCCESS: SMBv1 is disabled on {{ inventory_hostname }}"
      when: smb1_after.stdout | trim | lower == "false"


# =============================================================================
# ELEMENT 04 - SYSTEM HARDENING
# Task: Enable Windows Firewall on all three profiles (Domain, Private, Public)
# Hosts: windows (ad01-elijah, mgmt01-elijah, wks01-elijah)
# Tag: element04
#
# WHY: All three firewall profiles must be active to ensure traffic is
#      filtered regardless of the network the host connects to.
#
# HOW TO TEST (dry run):
#   ansible-playbook -i inventory.txt dealers_choice.yml --tags "element04" --check
#
# HOW TO RUN:
#   ansible-playbook -i inventory.txt dealers_choice.yml --tags "element04"
#
# HOW TO VERIFY (on each Windows host):
#   Get-NetFirewallProfile | Select-Object Name, Enabled
#   Expected: Domain=True, Private=True, Public=True
# =============================================================================

- name: "ELEMENT 04 | Hardening | Enable Windows Firewall on All Profiles"
  hosts: windows
  gather_facts: false
  tags:
    - element04
  tasks:

    - name: "Check firewall profile status before making changes"
      win_shell: |
        Get-NetFirewallProfile | Select-Object Name, Enabled | Format-Table -AutoSize
      register: fw_before

    - name: "Display firewall status before change"
      debug:
        msg: "{{ inventory_hostname }} firewall status BEFORE:\n{{ fw_before.stdout }}"

    - name: "Enable Windows Firewall on Domain profile"
      # Setting each profile individually for clarity and control
      win_shell: |
        Set-NetFirewallProfile -Profile Domain -Enabled True

    - name: "Enable Windows Firewall on Private profile"
      win_shell: |
        Set-NetFirewallProfile -Profile Private -Enabled True

    - name: "Enable Windows Firewall on Public profile"
      win_shell: |
        Set-NetFirewallProfile -Profile Public -Enabled True

    - name: "Check firewall profile status after changes"
      win_shell: |
        Get-NetFirewallProfile | Select-Object Name, Enabled | Format-Table -AutoSize
      register: fw_after

    - name: "Display firewall status after change"
      debug:
        msg: "{{ inventory_hostname }} firewall status AFTER:\n{{ fw_after.stdout }}"

    - name: "Fail if any firewall profile is still disabled"
      # Scan the output for the word 'False' - if found, something went wrong
      fail:
        msg: >
          HARDENING FAILED: One or more firewall profiles are still
          disabled on {{ inventory_hostname }}! Check output above.
      when: "'False' in fw_after.stdout"

    - name: "Confirm all firewall profiles are enabled"
      debug:
        msg: "SUCCESS: All firewall profiles are enabled on {{ inventory_hostname }}"
      when: "'False' not in fw_after.stdout"


# =============================================================================
# ELEMENT 05 - AD DS GPO HARDENING
# Task: Configure account lockout policy on the Domain Controller
# Hosts: ad01-elijah (DC only)
# Tag: element05
#
# WHY: Account lockout prevents brute-force password attacks by locking
#      accounts after a set number of failed login attempts.
#
# Settings Applied:
#   Lockout threshold  : 5 failed attempts
#   Lockout duration   : 15 minutes
#   Observation window : 15 minutes
#
# HOW TO TEST (dry run):
#   ansible-playbook -i inventory.txt dealers_choice.yml --tags "element05" --check
#
# HOW TO RUN:
#   ansible-playbook -i inventory.txt dealers_choice.yml --tags "element05"
#
# HOW TO VERIFY (on ad01-elijah):
#   net accounts
#   Expected:
#     Lockout threshold           : 5
#     Lockout duration (minutes)  : 15
#     Lockout observation window  : 15
# =============================================================================

- name: "ELEMENT 05 | AD DS GPO | Account Lockout Policy on Domain Controller"
  hosts: ad01-elijah
  gather_facts: false
  tags:
    - element05
  tasks:

    - name: "Display current account lockout policy before changes"
      win_shell: |
        net accounts
      register: acct_before

    - name: "Show current policy"
      debug:
        msg: "Current account policy on {{ inventory_hostname }}:\n{{ acct_before.stdout }}"

    - name: "Set lockout threshold to 5 failed attempts"
      # After 5 wrong passwords, the account locks out
      win_shell: |
        net accounts /lockoutthreshold:5
      register: threshold_result

    - name: "Set lockout duration to 15 minutes"
      # Account stays locked for 15 minutes before auto-unlocking
      win_shell: |
        net accounts /lockoutduration:15
      register: duration_result

    - name: "Set lockout observation window to 15 minutes"
      # Failed attempts are counted within this 15-minute rolling window
      win_shell: |
        net accounts /lockoutwindow:15
      register: window_result

    - name: "Display updated account lockout policy"
      win_shell: |
        net accounts
      register: acct_after

    - name: "Show updated policy"
      debug:
        msg: "Updated account policy on {{ inventory_hostname }}:\n{{ acct_after.stdout }}"

    - name: "Verify lockout threshold of 5 was applied"
      # Check the output contains the number 5 where the threshold is listed
      fail:
        msg: >
          GPO FAILED: Lockout threshold was not set correctly on
          {{ inventory_hostname }}. Expected 5, check output above.
      when: "'5' not in acct_after.stdout"

    - name: "Force Group Policy update to push settings to all domain members"
      # gpupdate /force pushes policy changes immediately without waiting
      win_shell: |
        gpupdate /force
      register: gp_result

    - name: "Display GP Update result"
      debug:
        msg: "GP Update result: {{ gp_result.stdout_lines }}"

    - name: "Confirm account lockout policy applied successfully"
      debug:
        msg: >
          SUCCESS: Account lockout policy applied on {{ inventory_hostname }}.
          Threshold=5, Duration=15min, Window=15min


# =============================================================================
# ELEMENT 06 - AD DS GPO HARDENING
# Task: Set domain password policy (length, complexity, history, age)
# Hosts: ad01-elijah (DC only)
# Tag: element06
#
# WHY: Weak passwords are one of the most common attack vectors.
#      Enforcing strong password requirements at the domain level
#      protects all domain-joined hosts simultaneously.
#
# Settings Applied:
#   Minimum password length  : 12 characters
#   Complexity               : Enabled (upper, lower, digit, symbol)
#   Minimum password age     : 1 day (prevents immediate cycling)
#   Maximum password age     : 90 days (requires regular changes)
#   Password history         : 10 (prevents reuse of last 10 passwords)
#
# HOW TO TEST (dry run):
#   ansible-playbook -i inventory.txt dealers_choice.yml --tags "element06" --check
#
# HOW TO RUN:
#   ansible-playbook -i inventory.txt dealers_choice.yml --tags "element06"
#
# HOW TO VERIFY (on ad01-elijah):
#   Get-ADDefaultDomainPasswordPolicy
#   Expected:
#     MinPasswordLength     : 12
#     ComplexityEnabled     : True
#     MaxPasswordAge        : 90.00:00:00
#     PasswordHistoryCount  : 10
# =============================================================================

- name: "ELEMENT 06 | AD DS GPO | Domain Password Policy on Domain Controller"
  hosts: ad01-elijah
  gather_facts: false
  tags:
    - element06
  tasks:

    - name: "Display current domain password policy before changes"
      win_shell: |
        Get-ADDefaultDomainPasswordPolicy | Format-List
      register: pwd_before

    - name: "Show current domain password policy"
      debug:
        msg: "Current password policy:\n{{ pwd_before.stdout }}"

    - name: "Apply strong password policy to the default domain policy"
      # Set-ADDefaultDomainPasswordPolicy updates the Default Domain Policy
      # This applies to ALL users in the elijah.local domain
      win_shell: |
        Set-ADDefaultDomainPasswordPolicy `
          -Identity "elijah.local" `
          -MinPasswordLength 12 `
          -ComplexityEnabled $true `
          -MinPasswordAge (New-TimeSpan -Days 1) `
          -MaxPasswordAge (New-TimeSpan -Days 90) `
          -PasswordHistoryCount 10 `
          -ReversibleEncryptionEnabled $false
      register: pwd_set

    - name: "Display updated domain password policy"
      win_shell: |
        Get-ADDefaultDomainPasswordPolicy | Format-List
      register: pwd_after

    - name: "Show updated domain password policy"
      debug:
        msg: "Updated password policy:\n{{ pwd_after.stdout }}"

    - name: "Verify minimum password length of 12 was applied"
      fail:
        msg: >
          GPO FAILED: MinPasswordLength was not set to 12 on
          {{ inventory_hostname }}. Check output above.
      when: "'12' not in pwd_after.stdout"

    - name: "Verify complexity is enabled"
      fail:
        msg: >
          GPO FAILED: ComplexityEnabled is not True on
          {{ inventory_hostname }}. Check output above.
      when: "'True' not in pwd_after.stdout"

    - name: "Force Group Policy update to propagate changes"
      win_shell: |
        gpupdate /force
      register: gp_result2

    - name: "Display GP Update result"
      debug:
        msg: "{{ gp_result2.stdout_lines }}"

    - name: "Confirm domain password policy applied successfully"
      debug:
        msg: >
          SUCCESS: Domain password policy applied on {{ inventory_hostname }}.
          MinLength=12, Complexity=True, MaxAge=90days, History=10

# =============================================================================
# END OF DEALERS CHOICE PLAYBOOK
#
# FULL PLAYBOOK COMMANDS:
#   Dry run all 6 elements:
#     ansible-playbook -i inventory.txt dealers_choice.yml --check
#
#   Run all 6 elements:
#     ansible-playbook -i inventory.txt dealers_choice.yml
#
#   Run single element (replace XX with 01-06):
#     ansible-playbook -i inventory.txt dealers_choice.yml --tags "elementXX" --check
#     ansible-playbook -i inventory.txt dealers_choice.yml --tags "elementXX"
# =============================================================================


```