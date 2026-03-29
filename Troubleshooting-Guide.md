# Troubleshooting Guide

## Common Issues

### "Root privileges required"

**Symptom:** Operations fail with permission errors.

**Cause:** Firewall operations require root access.

**Fix:** Run with `sudo`:
```bash
sudo ./apotropaios.sh [command]
```

### "No firewalls installed"

**Symptom:** Detection finds no firewall backends.

**Cause:** No supported firewall packages are installed on the system.

**Fix:** Install one via Apotropaios:
```bash
sudo ./apotropaios.sh install iptables   # or nftables, ufw, firewalld
```

Or via your package manager:
```bash
# Debian/Ubuntu/Kali
sudo apt-get install iptables nftables

# Rocky/AlmaLinux
sudo dnf install iptables nftables

# Arch
sudo pacman -S iptables nftables
```

### "No firewall backend selected"

**Symptom:** Rule operations fail with "No firewall backend selected."

**Cause:** Auto-detection couldn't find an installed firewall, or none was specified.

**Fix:** Either install a firewall or specify one explicitly:
```bash
sudo ./apotropaios.sh --backend iptables [command]
```

Or in interactive mode: Firewall Management > Select active backend.

### Rule Creation Fails for ipset

**Symptom:** `Set name is required` error.

**Cause:** ipset requires a set name to operate. Unlike other backends, ipset manages named sets of IPs rather than individual rules.

**Fix:** Use the interactive wizard (Rule Management > Create new rule) which prompts for all ipset-specific fields, or specify `--set-name` in CLI mode.

### "Bash version too old"

**Symptom:** Framework fails at startup with version error.

**Cause:** Bash 4.0+ is required for associative arrays and other features.

**Fix:** Check your version:
```bash
bash --version
```
Upgrade if below 4.0. On older systems:
```bash
# Ubuntu/Debian
sudo apt-get install bash

# CentOS/RHEL (may need EPEL)
sudo dnf install bash
```

### Firewall Status Shows "stopped" for Running Service

**Symptom:** A firewall is running but Apotropaios shows it as "stopped."

**Cause:** Detection checks `systemctl is-active` and `/proc` entries. Some environments (containers, WSL) lack systemd or the proc filesystem entries.

**Fix:** This is a detection limitation in non-standard environments. The firewall still works — status is cosmetic. The framework will still route commands correctly.

### Log File Growing Too Large

**Symptom:** Disk space consumed by log files.

**Cause:** Default log level is INFO. High-traffic operations produce many log entries.

**Fix:**
1. Change log level: `sudo ./apotropaios.sh --log-level warning [command]`
2. Logs auto-rotate at 100MB (configurable in `conf/apotropaios.conf`)
3. Only the last 10 log files are retained

### Import Fails: "Checksum mismatch"

**Symptom:** Rule import rejects the file.

**Cause:** The `.sha256` sidecar file doesn't match the configuration file contents. The file may have been modified after export.

**Fix:**
1. Remove the `.sha256` file to skip integrity check: `rm rules.conf.sha256`
2. Or re-export from the source system

### Backup Restore: "Integrity check failed"

**Symptom:** Restore refuses to proceed.

**Cause:** The backup archive's checksum doesn't match. The archive may be corrupted.

**Fix:**
1. Try another backup: `sudo ./apotropaios.sh` > Backup & Recovery > List backups
2. If the only backup is corrupted, proceed with manual firewall reconfiguration

## Diagnostic Commands

```bash
# Check bash version
bash --version

# Check what firewalls are available
which iptables nft firewall-cmd ufw ipset 2>/dev/null

# Check systemd service status
systemctl status iptables nftables firewalld ufw 2>/dev/null

# Check kernel modules
lsmod | grep -E "ip_tables|nf_tables|ip_set"

# View Apotropaios logs
ls -la data/logs/
tail -50 data/logs/apotropaios-*.log

# Run with maximum verbosity
sudo ./apotropaios.sh --log-level trace detect
```

## Getting Help

1. Check this troubleshooting guide
2. Review the [FAQ](Frequently-Asked-Questions)
3. Check the log file: `data/logs/apotropaios-*.log`
4. Run with `--log-level trace` for maximum detail
5. Open a GitHub issue with:
   - OS and version (`cat /etc/os-release`)
   - Bash version (`bash --version`)
   - Full error output
   - Relevant log entries

---

## Recently Resolved Issues

### Rule creation "hangs" after summary (fixed in v1.1.7)

**Symptom:** After completing all 5 steps of the rule wizard, the summary displays but the framework appears to hang. Pressing Enter results in "Rule creation cancelled."

**Cause:** The confirmation prompt (`util_confirm`) wrote to stderr while all wizard prompts wrote to stdout. In the menu context, the stderr prompt was invisible.

**Resolution:** Fixed in v1.1.7. All prompts now use `_wizard_read()` which writes consistently to stdout.

### Firewalld config submenu hangs / "INVALID_ZONE: q" (fixed in v1.1.9)

**Symptom:** Selecting options 4-8 in the firewalld Configuration submenu causes a long hang. Pressing q produces "Error: INVALID_ZONE: q".

**Cause:** The zone selector ran inside `$()` command substitution, creating a subshell where `/dev/tty` reads had I/O issues. Also, cancel keywords were not detected.

**Resolution:** Fixed in v1.1.9. Zone selector rewritten with nameref parameter (no subshell). Cancel keywords (q/quit/cancel/back/b) now supported.

### Temporary rules not auto-deactivated on expiry (fixed in v1.1.10)

**Symptom:** Rule timer counts down but the rule remains active after TTL expires. No warning appears at the 10-minute mark.

**Cause:** The framework only checked for expired rules at startup and on manual trigger (menu option 9). No background monitoring existed.

**Resolution:** Fixed in v1.1.10. A background expiry monitor runs every 30 seconds in interactive mode, auto-deactivating expired rules and displaying proactive terminal alerts at the 10-minute mark.
