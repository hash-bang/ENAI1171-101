Anisble Playbook for ENAI11/71-101 (>=271 Semester)
===================================================
This repository contains the Anisble Playbook for the ENAI11/71-101 "Cybersecurity, Networks and OS" held from Semester 1 of 2027.


Usage
-----

### 1. Bootstrap a fresh VM over SSH
From your own machine, run the `bootstrap` script with the SSH login for a fresh Ubuntu 26.04 VM. Use the admin account created during install (one that can `sudo`):

```sh
./bootstrap <admin-user>@<vm-address>
```

Any extra SSH options go before the destination:

```sh
./bootstrap -p 2222 admin@lab-vm.local            # Non-standard SSH port
./bootstrap -i ~/.ssh/lab_key admin@lab-vm.local  # Specific SSH key
```

The script installs Ansible and git on the VM, then runs `ansible-pull`. `ansible-pull` clones this repo and applies `local.yml`, which installs the hourly cron job, so the VM keeps itself up to date from then on. You'll be asked for the admin user's `sudo` password once.

The first run takes several minutes (Chrome, Firefox and the 8GB swap file are the slow parts). To bootstrap from a fork, set `REPO`, e.g. `REPO=https://github.com/<you>/ENAI1171-101 ./bootstrap admin@lab-vm.local`.


### 2. Reapply on the VM
After the bootstrap the VM pulls this repo from root's crontab at the top of every hour from 06:00 to 18:00. Each role only runs until it succeeds once at its current version (see [Run-once roles](#run-once-roles)), so these runs only pick up new roles, roles whose version was bumped, and roles that haven't succeeded yet.

To pull and run immediately, run this on the VM itself:

```sh
sudo flock /run/ansible-pull.lock ansible-pull -U https://github.com/hash-bang/ENAI1171-101 -d /var/lib/ansible-pull local.yml
```

* `flock` waits for any cron run already in progress, so two runs never overlap
* `-d /var/lib/ansible-pull` reuses the checkout the cron job uses

To re-run roles on this VM even though their version is already applied, add `-e provision_force=<roles>`. (To re-run a role on *every* VM, bump its version instead; see [Changing an existing action](#changing-an-existing-action).)

```sh
# Reapply Fail2Ban and swap even though they already ran
sudo flock /run/ansible-pull.lock ansible-pull -U https://github.com/hash-bang/ENAI1171-101 -d /var/lib/ansible-pull local.yml -e provision_force=fail2ban,swap
```

Other options:

* `-e provision_only=<roles>` - only consider these roles this run, e.g. `-e provision_only=google_chrome`
* `--check --diff` - dry run showing what would change, without changing anything. On a VM that isn't fully provisioned, later roles may report errors because the earlier roles they depend on (e.g. adding an APT source) didn't actually run

Deleting a role's marker has the same effect as `provision_force`, but lasts: the role runs on the next scheduled pull.

```sh
ls /etc/ansible/facts.d/                                  # What has been provisioned
sudo rm /etc/ansible/facts.d/provisioned_fail2ban.fact    # Re-run fail2ban on the next pull
```

To see what the scheduled runs did:

```sh
sudo tail -n 100 /var/log/ansible-pull.log    # Output of recent runs
sudo crontab -l                               # The schedule itself
```


### Pushing from a workstation instead
If you have Ansible on your own machine and a local copy of this repo, you can apply it over SSH without `ansible-pull`:

```sh
ansible-playbook local.yml -i <vm-address>, -u <admin-user> --ask-become-pass
```

A push uses the same version markers as `ansible-pull` (they live on the VM), and accepts the same `-e provision_force=…` / `-e provision_only=…` options. Two differences to be aware of:

* **A push applies your local copy, including uncommitted changes**, and marks those roles done at the versions in your local `local.yml`. If the code on GitHub differs at the same version, scheduled pulls won't apply it. Only push code that is also pushed to GitHub, or bump the version when it is
* **A push doesn't use the `flock` lock**, so it can overlap with a scheduled pull. The overlap is harmless (a role that fails on a busy APT lock simply isn't marked and is retried), but it's cleaner to push outside 06:00-18:00


Run-once roles
--------------
Every role is listed in `provision_roles` in `local.yml` with a version number:

```yaml
provision_roles:
  base: 1
  student_user: 1
  fail2ban: 3        # Bumped twice since first release
  ...
```

Each role is applied **until it succeeds once at its current version, and then not again**. Students can change their VM afterwards (e.g. uninstall Chrome) without the next hourly pull reverting it.

How it works:

1. When a role finishes successfully (including any service restarts it triggered), `tasks/run_role_once.yml` writes a marker to `/etc/ansible/facts.d/provisioned_<role>.fact` recording the version it applied:
   ```json
   { "role": "fail2ban", "version": 3, "completed": "2026-12-17T03:48:51" }
   ```
2. At the start of each run Ansible loads those files as local facts (`ansible_local.provisioned_<role>`)
3. `local.yml` runs only the roles whose marker is missing or records a **different** version from `provision_roles`. When nothing is left, the run does nothing at all (not even an APT refresh)

If a task in a role fails, no marker is written and the whole role is retried on the next pull. The roles after it wait until it succeeds.


### Adding a new action
1. Create `roles/<name>/tasks/main.yml` (plus `defaults/`, `handlers/`, `templates/` as needed)
2. Add `<name>: 1` to `provision_roles` in `local.yml`, at the point in the order where it should run
3. Push. Every VM runs only the new role on its next hourly pull, then marks it done


### Example: install `foobar` via APT as a one-off
1. Create the role's task file, `roles/foobar/tasks/main.yml`:
   ```yaml
   # Install the foobar package (runs once per version, see local.yml)

   - name: Install foobar
     ansible.builtin.apt:
       name: foobar
       state: present
   ```
   The package list is already refreshed before any role runs, so the role doesn't need to do it.

2. Add the role to the end of `provision_roles` in `local.yml`, at version `1`:
   ```yaml
   provision_roles:
     base: 1
     # ...existing roles...
     swap: 1
     # Install foobar
     foobar: 1
   ```

3. Commit and push to GitHub:
   ```sh
   git add roles/foobar local.yml
   git commit -m 'feat: Install foobar'
   git push
   ```

4. Wait for the next hourly pull (06:00-18:00). Each VM installs `foobar` once, then records it as done. To apply it straight away instead, run this on the VM:
   ```sh
   sudo flock /run/ansible-pull.lock ansible-pull -U https://github.com/hash-bang/ENAI1171-101 -d /var/lib/ansible-pull local.yml
   ```

5. Check it was recorded on the VM:
   ```sh
   cat /etc/ansible/facts.d/provisioned_foobar.fact
   ```

If a student later removes `foobar`, it stays removed. To install it again on every VM, bump `foobar: 1` to `foobar: 2` and push.


### Changing an existing action
1. Edit the role
2. **Bump its version** in `provision_roles` (e.g. `fail2ban: 1` → `fail2ban: 2`)
3. Push. Every VM re-runs only that role on its next hourly pull

Notes:

* Without a bump, edits never reach VMs that have already completed the role. This includes changes to its settings in `defaults/main.yml`. Small fixes (comments, typos) don't need a bump
* A re-run applies the whole role, so it reverts any student changes in that role's area
* A bump only applies what the role now does. To undo something an older version did, add a task that removes it (e.g. `state: absent`)
* Any mismatch triggers a re-run, so rolling a version *back* (e.g. after reverting a bad change) also re-runs the role
* To re-run a role on a single VM without bumping it for everyone, use `provision_force` or delete its marker (see [Reapply on the VM](#2-reapply-on-the-vm))


Repository Layout
-----------------
| Path                        | Purpose                                                                                               |
|-----------------------------|-------------------------------------------------------------------------------------------------------|
| `bootstrap`                 | Script that installs Ansible on a fresh VM over SSH and runs the first `ansible-pull`                 |
| `ansible.cfg`               | Repo defaults (inventory, roles path, become)                                                         |
| `local.yml`                 | Main playbook (the default name `ansible-pull` looks for) and versioned `provision_roles`             |
| `tasks/run_role_once.yml`   | Applies one role, then writes its `provisioned_<role>` marker with the version applied                |
| `inventory/hosts.yml`       | localhost, for running the playbook from another machine                                              |
| `roles/base`                | Prerequisite packages for the other roles (the Ubuntu check and APT refresh run every pass)           |
| `roles/student_user`        | `student` account, `/home/student`, sudo without a password                                           |
| `roles/ansible_pull`        | `ansible-pull` plus a cron job at the top of each hour 06:00-18:00                                    |
| `roles/telemetry`           | Removes popularity-contest, zeitgeist, apport/whoopsie, ubuntu-report/insights, Ubuntu One, MOTD news |
| `roles/snap_removal`        | Removes the Firefox snap, then snapd and its folders, then blocks snapd in APT                        |
| `roles/google_chrome`       | Google's APT source + `google-chrome-stable`                                                          |
| `roles/firefox`             | Mozilla's APT source, set to take priority + `firefox`                                                |
| `roles/fail2ban`            | SSH jail with `131.244.245.0/24` (Bond University) whitelisted                                        |
| `roles/unattended_upgrades` | Automatic security updates                                                                            |
| `roles/swap`                | 8GB swap file at `/var/swap-8gb`                                                                      |

Tunable settings live in each role's `defaults/main.yml` (where it has one). Changing one is a change to the role, so bump its version in `provision_roles`.
