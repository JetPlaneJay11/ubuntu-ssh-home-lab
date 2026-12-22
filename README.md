# Ubuntu home lab and SSH hardening

I built a two-machine VirtualBox lab to answer a practical question. Could I turn off SSH password login and still administer my server from a separate workstation? I confirmed the server accepted my Ed25519 key, rejected a password-only attempt and let me open a fresh session.

[Read the three-page case study](Ubuntu-SSH-Case-Study.pdf) · [See the password-only test](evidence/31-ssh-password-rejected.png) · [See the new session](evidence/32-ssh-login-after-hardening.png)

![Two Ubuntu VMs use separate NAT adapters for updates and a shared internal network for SSH from 10.10.10.10 to 10.10.10.20](topology.png)

## Rebuild the lab

| Ubuntu 24.04 LTS VM | vCPUs | RAM | Dynamic VDI | Internal IPv4 |
|---|---:|---:|---:|---|
| Desktop | 2 | 4 GB | 30 GB | 10.10.10.10/24 |
| Server | 2 | 2 GB | 20 GB | 10.10.10.20/24 |

1. Create both VMs. Set adapter 1 to NAT with DHCP and adapter 2 to [Internal Network](evidence/16-server-internal-network.png) named `Freelance-Lab` on both. Connect both virtual cables.
2. Install Desktop and Server. On Server, select OpenSSH Server. I used guided LVM and [set the root volume to 16 GB](evidence/21-server-root-volume-edit.png).
3. Assign the internal addresses above. In the [server installer](evidence/18-server-manual-ipv4.png), use subnet `10.10.10.0/24` and address `10.10.10.20`. Leave the gateway and DNS fields empty for adapter 2. On Desktop, check profile names with `nmcli connection show` before using my example.

```bash
sudo nmcli connection modify "Wired connection 2" \
  connection.interface-name enp0s8 ipv4.method manual \
  ipv4.addresses 10.10.10.10/24 ipv4.never-default yes \
  connection.autoconnect yes
sudo nmcli connection up "Wired connection 2"
```

Run `ip -br addr` and `ip route` on each VM. The default route should use enp0s3. The lab subnet should use enp0s8. Each VM received 10.0.2.15 behind its own NAT instance, so I used the distinct internal addresses for communication. Both VMs retained outbound internet access.

Update each VM with `sudo apt update && sudo apt upgrade`. Reboot when required and check the addresses again. [Server reboot and kernel check](evidence/26-server-post-reboot-ssh.png).

## Establish key access

Use your own server account in place of `jayadmin`. Keep the VirtualBox server console available and an existing session open until both tests pass. Compare the host fingerprint against `ssh-keygen -lf /etc/ssh/ssh_host_ed25519_key.pub` on the server console when accepting an Ed25519 host key.

On Desktop, use an existing key or generate one with a passphrase. Never overwrite a key you still use. Copy only the public key.

```bash
ssh-keygen -t ed25519 -C "jay@freelance-lab"
ssh-copy-id -i ~/.ssh/id_ed25519.pub jayadmin@10.10.10.20
ssh -o PreferredAuthentications=publickey jayadmin@10.10.10.20
```

On Server, confirm [Accepted publickey](evidence/29-ssh-public-key-verification.png) for the expected account before proceeding.

```bash
sudo journalctl -u ssh --no-pager | grep 'Accepted publickey' | tail -5
```

## Apply the SSH policy

On Server, create `/etc/ssh/sshd_config.d/00-freelance-lab.conf` with `sudoedit`. Review any existing file first.

```text
PubkeyAuthentication yes
PermitRootLogin no
PasswordAuthentication no
KbdInteractiveAuthentication no
```

Check syntax and [effective settings](evidence/30-sshd-settings-before-reload.png). Resolve errors or unexpected values before reloading.

```bash
sudo sshd -t
sudo sshd -T | grep -E '^(pubkeyauthentication|permitrootlogin|passwordauthentication|kbdinteractiveauthentication) '
```

When the values match, run `sudo sshd -t && sudo systemctl reload ssh` on Server.

## Test from a new Desktop terminal

First force a password-only attempt. I got `Permission denied (publickey)` without a password prompt.

```bash
ssh -o PubkeyAuthentication=no -o PreferredAuthentications=password jayadmin@10.10.10.20
```

Then reconnect normally. My new session reached the server prompt.

```bash
ssh jayadmin@10.10.10.20
```

If that fails, use the original session or VM console to correct the new file, validate again and reload. Keep access open until a fresh login succeeds.

## Snapshot record

I powered down both machines and saved [02-SSH-Configured-Workstation](evidence/33-workstation-snapshots.png) and [01-Hardened-Server-Baseline](evidence/34-server-snapshot.png). The earlier clean desktop snapshot predates the key pair. Keep VM disks and snapshots private because the configured workstation contains the private key.

I verified snapshot creation and the effective root-login setting. I did not test snapshot restoration or attempt a root login. Firewall configuration is a separate project.

The ten screenshots are cropped excerpts from my lab. Original evidence numbers are preserved.

[Ubuntu OpenSSH configuration reference](https://ubuntu.com/server/docs/how-to/security/openssh-server/)
