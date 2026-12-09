# proxmox-gitops-iac

[![iac-validate](https://github.com/carolina-queiros/proxmox-gitops-iac/actions/workflows/iac-validate.yml/badge.svg)](https://github.com/carolina-queiros/proxmox-gitops-iac/actions/workflows/iac-validate.yml)

OpenTofu + Ansible setup for the Debian 12 VMs in my homelab.

I got tired of building lab VMs by hand every time I broke something, and of ending up with machines that were all configured slightly differently. With this repo a VM is a few lines in `variables.tf`, and the base config (packages, SSH, firewall, fail2ban) is always the same.

## How it works

~~~
terraform/   clones a Debian 12 cloud-init template on Proxmox and creates the VMs
ansible/     configures them after they boot
~~~

**terraform/** uses the `Telmate/proxmox` provider. Each entry in `vm_nodes` becomes a full clone of the template, with its own VMID, CPU, RAM, disk size and static IP. My SSH public key goes in through cloud-init, so the VM is reachable as soon as it boots.

**ansible/** (`site.yml`) does the baseline on every node:

- installs docker, fail2ban, ufw and qemu-guest-agent and makes sure the services are running
- replaces `sshd_config` with a template: no root login, key-only auth, only the ansible user allowed, 3 auth tries. The new file is checked with `sshd -t` before it replaces the old one
- configures the fail2ban `sshd` jail to read from journald (see below why)
- turns on ufw with deny by default, after opening the SSH port

## Testing it

I don't have a Proxmox host right now (my laptop is a MacBook with Apple Silicon, and Proxmox needs x86), so I tested the two halves separately:

- **Terraform** is checked by CI only (`tofu fmt` + `tofu validate`). It has not been applied against a real Proxmox node yet.
- **Ansible** was tested for real on a fresh Debian 12.15 arm64 VM in UTM, using `ansible/inventory/utm.ini`.

The SSH key was copied to the VM with `ssh-copy-id`, and Ansible reaches it over the UTM shared network:

![ssh into the test VM](docs/screenshots/01-ssh-into-vm.png)
![ansible ping](docs/screenshots/02-ansible-ping.png)

First run on the fresh VM:

![first playbook run](docs/screenshots/03-playbook-first-run.png)

Run after fixing fail2ban (more on that below):

![fail2ban fix applied](docs/screenshots/04-playbook-fail2ban-fix.png)

Running it again changes nothing:

![second run, changed=0](docs/screenshots/05-playbook-idempotent.png)

Password login is refused, only keys work:

![password login refused](docs/screenshots/06-password-login-refused.png)

Effective sshd settings, ufw, fail2ban and services on the VM after the playbook:

![security status on the VM](docs/screenshots/07-vm-security-status.png)

## What broke while testing

CI was green the whole time, and the real VM still found three problems.

**The sshd template was empty.** A shell mistake on my side wrote an empty `sshd_config.j2` and I committed it without checking the diff. `sshd -t` accepted it, because an empty file is a valid config, so Ansible deployed it. sshd fell back to its defaults: password login was still on and the `sftp` subsystem was gone, which is what made Ansible fail on the next run (it couldn't copy files and reported a misleading "Incorrect sudo password"). The journal showed `subsystem request for sftp ... subsystem not found`, and that led to the empty file. Lesson: `validate` only checks syntax, it doesn't check that the settings you expect are actually there.

**fail2ban never stayed up on Debian 12.** It was reported as `changed` on every run. The logs showed `Have not found any log file for sshd jail`: Debian 12 logs to journald and doesn't have `/var/log/auth.log`, so the default jail has nothing to read and fail2ban exits right after starting. The playbook now writes `/etc/fail2ban/jail.d/sshd.local` with `backend = systemd`.

**`ansible_managed` in a `copy` task.** I used it in the new fail2ban task and the run failed with `'ansible_managed' is undefined`. That variable only exists inside the `template` module. CI didn't catch it because lint and syntax checks don't resolve variables.

## Usage

On Proxmox you need an API token and a Debian 12 cloud-init template on the node (mine is called `debian-12-cloudinit-template`).

~~~bash
cd terraform
cp terraform.tfvars.example terraform.tfvars   # API token and SSH key go here
tofu init
tofu apply
~~~

Then, once the VMs are up:

~~~bash
cd ../ansible
ansible-galaxy collection install -r requirements.yml
ansible-playbook site.yml -K
~~~

The IPs in `ansible/inventory/hosts.ini` have to match the ones in `vm_nodes`. `tofu output vm_ips` prints them. For a local VM, use `-i inventory/utm.ini` with that VM's IP instead.

## CI

`.github/workflows/iac-validate.yml` runs on every push: `tofu fmt -check` and `tofu validate`, and `ansible-playbook --syntax-check` and `ansible-lint`. It only checks the code and never talks to Proxmox. As the section above shows, that's not the same as testing it.

## Things to know

- `pm_tls_insecure` is `true` by default because Proxmox ships with a self-signed certificate.
- State is local (`terraform.tfstate`, ignored by git). Fine for a one-person lab, not for anything shared.
- The `Include /etc/ssh/sshd_config.d/*.conf` line is at the end of the sshd template on purpose. Debian cloud images ship a `50-cloud-init.conf` that turns password login back on, and since sshd keeps the first value it reads, that file would win if it was included first.

## TODO

- [ ] add a task that checks `sshd -T` after the restart and fails if password login is still on, so an empty template can't pass again
- [ ] apply the Terraform side on a real Proxmox node
- [ ] generate the Ansible inventory from `tofu output` instead of keeping IPs in two places
- [ ] move to Debian 13 (Debian 12 left regular support in July 2026)
- [ ] remote state in a MinIO bucket
