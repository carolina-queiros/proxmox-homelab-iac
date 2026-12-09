# proxmox-homelab-iac

[![iac-validate](https://github.com/carolina-queiros/proxmox-homelab-iac/actions/workflows/iac-validate.yml/badge.svg)](https://github.com/carolina-queiros/proxmox-homelab-iac/actions/workflows/iac-validate.yml)

This is how I set up the Debian 12 VMs for my homelab: OpenTofu creates them on Proxmox, Ansible configures them.

I started it because I kept rebuilding lab VMs by hand and every one ended up a bit different from the last. Now a new VM is a few lines in `variables.tf` and they all get the same base setup.

## What's in here

~~~
terraform/   creates the VMs on Proxmox from a Debian 12 cloud-init template
ansible/     configures them once they're up
~~~

On the Terraform side I use the `Telmate/proxmox` provider. Each entry in `vm_nodes` is a full clone of the template with its own VMID, CPU, RAM, disk and static IP, and my SSH key goes in through cloud-init.

The playbook (`ansible/site.yml`) does the same thing on every VM:

- installs docker, fail2ban, ufw and qemu-guest-agent and keeps them running
- puts in my own `sshd_config`: no root login, keys only, only the ansible user can log in, max 3 tries. It gets checked with `sshd -t` before it replaces the old one
- points the fail2ban sshd jail at journald (I explain why further down)
- opens the SSH port and turns ufw on, deny everything else

## How I tested it

I don't have a Proxmox box at the moment. My laptop is an M-series MacBook and Proxmox needs x86, so I couldn't test everything end to end:

- the Terraform code is only checked by CI (`tofu fmt` and `tofu validate`). I haven't run it against a real Proxmox node yet
- the Ansible part I did test for real, on a clean Debian 12.15 arm64 VM in UTM, with `ansible/inventory/utm.ini`

I copied my key to the VM with `ssh-copy-id` and checked Ansible could reach it:

![ssh into the test VM](docs/screenshots/01-ssh-into-vm.png)
![ansible ping](docs/screenshots/02-ansible-ping.png)

First run on the clean VM:

![first playbook run](docs/screenshots/03-playbook-first-run.png)

The run after I fixed fail2ban (see below):

![fail2ban fix applied](docs/screenshots/04-playbook-fail2ban-fix.png)

And running it again doesn't change anything, which is what I wanted:

![second run, changed=0](docs/screenshots/05-playbook-idempotent.png)

Trying to log in with a password gets refused straight away:

![password login refused](docs/screenshots/06-password-login-refused.png)

What the VM looks like after the playbook (sshd settings, ufw, fail2ban, services):

![security status on the VM](docs/screenshots/07-vm-security-status.png)

## Things that went wrong

CI was green the whole time and the real VM still found three problems, so this section is probably the most useful part of the repo.

**My sshd template was empty.** I messed up a shell command, it overwrote `sshd_config.j2` with nothing, and I committed it without looking at the diff. `sshd -t` didn't complain because an empty file is valid config, so Ansible happily deployed it. That meant password login was still on, and the sftp subsystem was gone. The next Ansible run failed with "Incorrect sudo password", which sent me in the wrong direction for a bit. What actually helped was `journalctl -u ssh`, which said `subsystem request for sftp ... subsystem not found`. From there I found the empty file. What I took from it: `validate` only tells you the syntax is fine, not that your settings are actually there. I also check `git diff --stat` before committing now, and the playbook runs `sshd -T` after the deploy and fails if password or root login is still allowed.

**fail2ban kept dying on Debian 12.** It showed up as `changed` on every single run, which made no sense for a service that should already be running. The logs said `Have not found any log file for sshd jail`. Debian 12 logs to journald and there's no `/var/log/auth.log` anymore, so the default jail has nothing to read and fail2ban quits right after it starts. The fix was a small `jail.d/sshd.local` with `backend = systemd`.

**`ansible_managed` doesn't work in `copy`.** I put it in the new fail2ban task and got `'ansible_managed' is undefined`. It only exists inside `template`. CI didn't catch this one either, because lint and syntax checks don't resolve variables.

## Running it

For Proxmox you need an API token and a Debian 12 cloud-init template on the node (mine is `debian-12-cloudinit-template`).

~~~bash
cd terraform
cp terraform.tfvars.example terraform.tfvars   # API token and SSH key go here
tofu init
tofu apply
~~~

Then when the VMs are up:

~~~bash
cd ../ansible
ansible-galaxy collection install -r requirements.yml
ansible-playbook site.yml -K
~~~

The IPs in `ansible/inventory/hosts.ini` need to match the ones in `vm_nodes` (`tofu output vm_ips` prints them). For a local VM use `-i inventory/utm.ini` and change the IP to yours.

## CI

`.github/workflows/iac-validate.yml` runs on every push: `tofu fmt -check`, `tofu validate`, `ansible-playbook --syntax-check` and `ansible-lint`. It only looks at the code and never touches a real machine. As you can see above, that's not the same as testing.

## Notes

- `pm_tls_insecure` defaults to `true` because Proxmox comes with a self-signed cert.
- Terraform state is local and ignored by git. Fine for a lab with one person, not for anything shared.
- The `Include /etc/ssh/sshd_config.d/*.conf` line is at the bottom of the sshd template on purpose. Debian cloud images ship a `50-cloud-init.conf` that turns password login back on, and sshd uses the first value it reads, so if the include was at the top that file would win.

## TODO

- [x] check `sshd -T` after the restart and fail if password login is still on, so an empty template can't get through again
- [ ] run the Terraform part on a real Proxmox node
- [ ] build the Ansible inventory from `tofu output` so the IPs aren't in two places
- [ ] move to Debian 13 (Debian 12 left regular support in July 2026)
- [ ] keep Terraform state in a MinIO bucket
