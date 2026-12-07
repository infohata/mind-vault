# Server Hardening Guide

Reference for hardening a new server before deployment: SSH, firewall, fail2ban, automatic updates. Use with `scripts/harden_server.sh`.

## Quick Start

### 1. Copy script to server
```bash
# From local machine (script lives in mind-vault)
scp skills/deployment/scripts/harden_server.sh user@your-server.com:~/
```

### 2. Run hardening script
```bash
# SSH to server
ssh user@your-server.com

# Make executable and run with sudo
# Pass hostname so the script can show correct ssh/test hints (optional; defaults to localhost)
chmod +x ~/harden_server.sh
sudo ~/harden_server.sh your-server.com
```

### 3. Test new SSH connection
**CRITICAL**: Before closing your current SSH session, test in a NEW terminal:
```bash
# In a NEW terminal window
ssh user@your-server.com
```

If connection works, the hardening is successful!

## What the Script Does

### Security Changes
1. **Disables root login** - `PermitRootLogin no`
2. **Disables password authentication** - SSH keys only
3. **Hardens SSH configuration** - Strong ciphers, limited auth attempts
4. **Installs fail2ban** - Automatic IP banning after failed login attempts
5. **Enables UFW firewall** - Allows only SSH (22), HTTP (80), HTTPS (443)
6. **Automatic security updates** - Unattended upgrades for security patches
7. **Kernel security parameters** - IP spoofing protection, ICMP hardening

### Pre-requisites
- **SSH key authentication must be working** before running this script
- User must have sudo privileges
- Script will check for `~/.ssh/authorized_keys` and warn if missing

## Safety Features

### Backup Before Changes
- Backs up original SSH config to `/root/ssh_backup_YYYYMMDD_HHMMSS/`
- Tests SSH configuration before applying
- Rolls back if configuration is invalid

### Confirmation Prompts
Script asks for confirmation before:
- Starting hardening process
- Restarting SSH service

### Safe Testing
- Your current SSH connection stays active during SSH restart
- You can test new connection before closing current one

## Verification Commands

### Check SSH Configuration
```bash
# View hardening config
sudo cat /etc/ssh/sshd_config.d/99-hardening.conf

# Test SSH config syntax
sudo sshd -t

# Check SSH service status
sudo systemctl status sshd
```

### Check Firewall
```bash
# Firewall status
sudo ufw status verbose

# List all rules
sudo ufw status numbered
```

### Check fail2ban
```bash
# fail2ban status
sudo systemctl status fail2ban

# SSH jail status
sudo fail2ban-client status sshd

# View banned IPs
sudo fail2ban-client status sshd | grep "Banned IP"
```

### Check Automatic Updates
```bash
# View unattended upgrades config
cat /etc/apt/apt.conf.d/50unattended-upgrades

# Check update logs
cat /var/log/unattended-upgrades/unattended-upgrades.log
```

## Rollback Procedure

If something goes wrong:

### 1. Restore SSH Config
```bash
# Find backup
ls -la /root/ssh_backup_*/

# Restore original config
sudo cp /root/ssh_backup_YYYYMMDD_HHMMSS/sshd_config.backup /etc/ssh/sshd_config

# Remove hardening config
sudo rm /etc/ssh/sshd_config.d/99-hardening.conf

# Restart SSH
sudo systemctl restart sshd
```

### 2. Disable Firewall (if needed)
```bash
sudo ufw disable
```

### 3. Stop fail2ban (if needed)
```bash
sudo systemctl stop fail2ban
sudo systemctl disable fail2ban
```

## Additional Hardening (Optional)

### Limit SSH to Specific Users
Edit `/etc/ssh/sshd_config.d/99-hardening.conf`:
```bash
# Uncomment and customize
AllowUsers youruser deploy
```

Then restart SSH:
```bash
sudo systemctl restart sshd
```

### Change SSH Port (if desired)
Add to `/etc/ssh/sshd_config.d/99-hardening.conf`:
```bash
Port 2222  # Or any port above 1024
```

Update firewall:
```bash
sudo ufw allow 2222/tcp
sudo ufw delete allow ssh
sudo systemctl restart sshd
```

### Monitor Failed Login Attempts
```bash
# View auth log
sudo tail -f /var/log/auth.log

# Count failed attempts
sudo grep "Failed password" /var/log/auth.log | wc -l

# Show banned IPs
sudo fail2ban-client status sshd
```

## Troubleshooting

### Can't Connect After Hardening

**Symptom**: SSH connection refused or authentication fails

**Solutions**:
1. Check if you have SSH key in `~/.ssh/authorized_keys` on server
2. From another session (if available), restore SSH config:
   ```bash
   sudo cp /root/ssh_backup_*/sshd_config.backup /etc/ssh/sshd_config
   sudo rm /etc/ssh/sshd_config.d/99-hardening.conf
   sudo systemctl restart sshd
   ```
3. If completely locked out, use server console access (via hosting provider)

### Firewall Blocking Connections

**Symptom**: Can't access web application after hardening

**Check allowed ports**:
```bash
sudo ufw status verbose
```

**Allow additional ports**:
```bash
# Example: Allow custom port
sudo ufw allow 8080/tcp
```

### fail2ban Banning Your IP

**Check if your IP is banned**:
```bash
sudo fail2ban-client status sshd
```

**Unban your IP**:
```bash
sudo fail2ban-client set sshd unbanip YOUR.IP.ADDRESS.HERE
```

**Whitelist your IP** (permanent):
```bash
# Edit fail2ban config
sudo nano /etc/fail2ban/jail.local

# Add under [DEFAULT]
ignoreip = 127.0.0.1/8 YOUR.IP.ADDRESS.HERE

# Restart fail2ban
sudo systemctl restart fail2ban
```

## Server State Checklist

Document your server before and after hardening:

### Before hardening
- [ ] Root login enabled?
- [ ] Password authentication enabled?
- [ ] fail2ban installed?
- [ ] Firewall configured?

### After hardening (target)
- [ ] Root login disabled
- [ ] SSH key authentication only
- [ ] fail2ban protecting SSH
- [ ] UFW firewall (SSH, HTTP, HTTPS)
- [ ] Automatic security updates

## systemd unit sandboxing — gate on the CAPABILITY, never on a proxy for it

Sandbox directives (`ProtectSystem`, `SystemCallFilter`, `RestrictNamespaces`, …) are the cheapest
blast-radius reduction available for a service account. Two traps make them silently harmful.

### `SystemCallFilter=@system-service` requires systemd >= 240 — older systemd does not REJECT it

It **silently** resolves the filter to a ~40-syscall allowlist with **no `openat`/`read`/`mmap`/`socket`**.
`execve` *is* permitted, so the process starts, and then the dynamic loader is denied `openat`. With
`SystemCallErrorNumber=EPERM` set — as hardening drop-ins typically do — the denial returns an errno,
the loader gives up, and the service dies with **`status=127`**. (Default filter action instead kills
with SIGSYS → `signal=SYS` (31), which at least points at seccomp.)

That `status=127` signature is maximally misleading:

- **127 is the LOADER**, not systemd — systemd's own sandbox failures are **226/228/203**, so the
  exit code points away from the sandbox.
- the binary **runs fine by hand** (no seccomp outside the unit),
- the **identical unit works** on a newer box.

Confirm what systemd actually *parsed*, rather than what you wrote:

```bash
systemctl show <unit> -p SystemCallFilter    # a ~40-entry list == the set didn't resolve
```

**Unknown DIRECTIVES degrade gracefully** (systemd warns and skips: `ProtectProc` 247, `ProtectClock`
245, `ProtectKernelLogs` 244, `RestrictSUIDSGID` 242). **An unknown SET inside `SystemCallFilter`
does not.** Check "Added in version" in `systemd.exec(5)` against the **oldest** host in the roster —
not your dev box.

### Gate on the capability, not on the box's flavor

A drop-in gated on `systemd-detect-virt = kvm` is gating on a **proxy** for "modern enough to
sandbox". Proxies break: an estate can span **systemd 229 (Ubuntu 16.04) → 257 (Debian 13)** with virt
type telling you nothing about it. Evaluate the *real* precondition on the target:

```bash
# Capability gate (systemd >= 240) plus this estate's roster policy (KVM guests only —
# its non-KVM nodes are OpenVZ containers where namespace sandboxing fails anyway).
# Anything unmet -> portable baseline, never a crash-loop. Drop the virt term if your
# estate has no such split; the version gate is the non-negotiable part.
sdv="$(systemctl --version 2>/dev/null | awk 'NR==1{print $2}' | tr -cd '0-9')"; [ -n "$sdv" ] || sdv=0
virt="$(systemd-detect-virt 2>/dev/null || echo other)"
if [ "$virt" = kvm ] && [ "$sdv" -ge 240 ]; then
    install_dropin        # a failure here now surfaces — `gate && install || rm` would
                          # both mask the failed install (chain exits 0) AND rm the drop-in
else
    rm -f "$dropin"
fi
```

Fail **safe in both directions**, and make the un-gated path `rm -f` the drop-in — so a re-deploy
*repairs* a host that got it under an older, wronger gate instead of needing manual surgery.

Pick the floor by what actually breaks: `>=240` (the `@system-service` floor) keeps a real sandbox on
242–246 hosts at the cost of one silently-ignored `ProtectProc`; a `>=247` floor would strip the
sandbox from those hosts to dodge one ignored line.

*Provenance: br-docs IDEA-029 — a `virt=kvm`-only gate crash-looped promtail on an Ubuntu 18.04 /
systemd 237 host while the identical config ran on systemd 255.*

## fail2ban behind proxies — never ban what the log merely attributes

A box serving many vhosts sat behind an edge proxy for its API traffic while also serving assets
and public-facing pages directly. Its nginx logged the **forwarded client IP**, and fail2ban's
flood jails acted on those lines. Result, observed end to end: a burst of *application-level
validation 400s* (a dozen rejected PUTs from one browser console loop, arriving via the proxy)
banned the **end user's real IP** — while the proxied path that produced the burst stayed open
(the proxy's own IP was never banned). The user's *direct* traffic died instead: static assets,
an editor bundle, the public pages end users transact on — breakage surfacing far from its
cause, invisible to estate-internal monitoring, on a different "service" than the one that
triggered it.

The checklist for any fail2ban behind a proxy/CDN:

1. **Filters must not act on forwarded-IP log lines.** Either scope the jails to
   direct-connection vhosts, or exclude requests whose TCP peer is an estate proxy. Banning an
   address the log merely *attributes* punishes someone the firewall can't even see.
2. **Application-level 4xx never counts toward a flood.** A validation reply on `/api/*` is a
   user having a bad form day, not an attack; a jail counting them bans your own operators and
   end users first (they generate the most legitimate traffic).
3. **Audit the ban list for CDN / private-relay egress ranges** (Cloudflare, iCloud Private
   Relay): those IPs are shared by crowds of legitimate users — their presence means collateral
   bans are already happening.
4. **Monitor from an outside vantage.** Internal probes ride allowlisted paths and provably
   cannot see a ban; one external check on a directly-served asset names this failure class in
   minutes instead of a night of forensics.
5. Thresholds sized so that **one page load cannot trip them** — a single app boot can
   legitimately fire a dozen requests in 40 ms.

## Retiring a service — REJECT, don't DROP, while clients still call it

Closing a port looks like one decision, but DROP and REJECT fail very differently for a client that
still names the service. **DROP sends nothing back**, so the caller waits out its full connect
timeout (about 30 s for a typical TCP client). **REJECT with a TCP reset** fails in milliseconds. In
the worked case a retired service's port was DROPped while some clients still pointed at it.
Each request hung its PHP worker for ~30 s, and those workers were a pool that live tenants shared,
so a dead service became an outage for services that never used it.

```bash
# iptables
iptables -A INPUT -p tcp --dport <port> -j REJECT --reject-with tcp-reset
# nftables
nft add rule inet filter input tcp dport <port> reject with tcp reset
```

- **REJECT** a service you retired that callers may still name: fast failure, clear error, no
  pile-up of held workers.
- **DROP** what nobody legitimate should ever reach (scan noise on ports never offered), where a
  reply would only confirm the host exists.
- After the change, time a connect from a client host (`time nc -zv <host> <port>`): milliseconds
  means reject, ~30 s means you are still dropping.

## Before a planned reboot: read the kernel log, and know the forced path

A planned reboot of a production VM hung for 28 minutes. The provider panel's reboot did nothing.
The previous boot's kernel log explained it: `task systemd:1 blocked for more than … seconds`,
with PID 1 waiting on a kernel worker that was redrawing the console framebuffer through the
virtual GPU driver (`qxl`). That driver had been logging `[TTM] Buffer eviction failed` about every
15 seconds for **six days**, 33,608 lines that nothing watched. Nothing in normal operation needs
the screen, so the broken driver did no visible harm until a shutdown redrew the console. A
reboot is where a latent fault like this surfaces. Restart policies are another: see
[`ROOTLESS_DOCKER.md`](ROOTLESS_DOCKER.md) on containers that stay down after a restart.

Before any production reboot:

1. **Read the current boot's kernel log** for lines that predict a hung shutdown:
   `journalctl -k -b | grep -cE 'blocked for more than|Buffer eviction failed'`. A non-zero count
   means do not reboot the normal way.
2. **Confirm the provider's console answers for that box**, before the reboot, not after.
3. **Know the forced path.** systemd treats more than 7 Ctrl+Alt+Del presses within 2 seconds as a
   forced reboot that does not wait for stuck units (`CtrlAltDelBurstAction=reboot-force`, the
   default). Send them from the provider's VNC console. If that does nothing, use the provider's
   hard power cycle.
4. **Record the running containers before, and check each one after**, along with the sites
   themselves. A box that answers ping is not a box that is back.

The fix for this driver: on boxes whose console is `qxl` (`cat /sys/class/graphics/fb0/name`
prints `qxldrmfb`), add `modprobe.blacklist=qxl` to the kernel command line (a grub drop-in). Put
it in the new-box build too, and alert on the two kernel lines above. After the fix the same box
rebooted in about 30 seconds.

## Related Files

- **Script**: `scripts/harden_server.sh` (in this skill)
- **Server setup**: `scripts/setup_server.sh`
- **Deployment**: `scripts/deploy.sh`

## References

- [OpenSSH Security Best Practices](https://www.openssh.com/security.html)
- [fail2ban Documentation](https://github.com/fail2ban/fail2ban)
- [UFW Ubuntu Documentation](https://help.ubuntu.com/community/UFW)
