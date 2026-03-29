# Usage Guide

## Running Apotropaios

```bash
sudo ./apotropaios.sh --interactive                  # Interactive menu (preferred)
sudo ./apotropaios.sh                                # Interactive menu (backward compatible)
sudo ./apotropaios.sh [OPTIONS] COMMAND [ARGS]   # CLI mode
```

### Global Options

| Option | Description |
|--------|-------------|
| `-h`, `--help` | Show help and exit |
| `-v`, `--version` | Show version and exit |
| `--log-level LEVEL` | Set verbosity: trace, debug, info (default), warning, error, critical |
| `--backend NAME` | Set firewall backend: firewalld, ipset, iptables, nftables, ufw |
| `--non-interactive` | Disable interactive prompts |

## Interactive Menu

The menu system provides numbered options with guided wizards for complex operations.

### Main Menu

| # | Menu | Description |
|---|------|-------------|
| 1 | Firewall Management | Select backend, start/stop, status, reload, reset, list rules |
| 2 | Rule Management | Create (with wizard + cancel support), list Apotropaios rules, list system rules, remove, activate/deactivate, import/export, expiry watcher |
| 3 | Quick Actions | Block all traffic, allow all traffic |
| 4 | Backup & Recovery | Create backup, list, restore, immutable snapshots |
| 5 | System Information | OS details, all firewall statuses, framework info |
| 6 | Install & Update | Install or update any supported firewall |
| 7 | Help | In-app reference |
| 8 | Exit | Clean shutdown |

### Rule Creation Wizard (Menu 2 > Option 1)

The wizard walks through 5 steps. **Type `q`, `quit`, `cancel`, or `back` at any prompt to abort without applying the rule.** No partial rules are created — cancellation is clean at every step across all 5 backends.

1. **Select backend** — Choose which firewall tool to use (iptables, nftables, firewalld, ufw, ipset)
2. **Common parameters** — Direction, protocol, source/dest IP, ports, action, interface, connection state, rate limit, log options
3. **Backend-specific options** — Zone (firewalld), set name/type (ipset), table/family (nftables), table/chain (iptables)
4. **Duration** — Permanent or temporary with TTL
5. **Confirmation** — Review summary and apply (or decline)

### Rule Expiry Watcher (Menu 2 > Option 10)

Monitors all temporary rules and displays:
- Time remaining (color-coded: green > 30min, yellow < 30min, red < 10min)
- `** EXPIRING SOON **` alert for rules within 10 minutes
- `** EXPIRED **` for overdue rules

From the watcher you can extend a rule's timer or process all expired rules immediately.

## CLI Commands

### Detection

```bash
sudo ./apotropaios.sh detect          # Show OS + all firewall info
```

### Firewall Control

```bash
sudo ./apotropaios.sh --backend iptables status     # Status of specific backend
sudo ./apotropaios.sh --backend nftables list-rules  # List backend rules
```

### Rule Creation (add-rule)

```bash
sudo ./apotropaios.sh add-rule [OPTIONS]
```

| Option | Description | Default |
|--------|-------------|---------|
| `--direction` | inbound, outbound, forward | inbound |
| `--protocol` | tcp, udp, icmp, icmpv6, sctp, all | tcp |
| `--src-ip` | Source IP or CIDR | any |
| `--dst-ip` | Destination IP or CIDR | any |
| `--src-port` | Source port or range | any |
| `--dst-port` | Destination port or range | any |
| `--action` | accept, drop, reject, log, masquerade | accept |
| `--duration` | permanent, temporary | permanent |
| `--ttl` | Seconds (60–2592000) for temporary rules | — |
| `--description` | Human-readable label | — |
| `--zone` | firewalld zone | public |
| `--interface` | Network interface | any |
| `--chain` | iptables/nftables chain | auto |
| `--table` | iptables/nftables table | filter |

### Rule Lifecycle

```bash
sudo ./apotropaios.sh list-rules                 # Apotropaios-tracked rules
sudo ./apotropaios.sh system-rules               # All native firewall rules
sudo ./apotropaios.sh remove-rule <UUID>
sudo ./apotropaios.sh activate-rule <UUID>
sudo ./apotropaios.sh deactivate-rule <UUID>
```

### Quick Actions

```bash
sudo ./apotropaios.sh block-all    # Drop all traffic (auto restore point)
sudo ./apotropaios.sh allow-all    # Allow all traffic
```

### Import/Export

```bash
sudo ./apotropaios.sh import /path/to/rules.conf
sudo ./apotropaios.sh export /path/to/output.conf
```

### Backup

```bash
sudo ./apotropaios.sh backup my-label
sudo ./apotropaios.sh restore /path/to/backup.tar.gz
```

### Installation

```bash
sudo ./apotropaios.sh install ufw       # Install a firewall
sudo ./apotropaios.sh update iptables   # Update a firewall
```

## Temporary Rules

Temporary rules are automatically deactivated when their TTL expires. In interactive mode, a background monitor checks every 30 seconds and deactivates expired rules without manual intervention. Proactive terminal alerts appear when a rule is within 10 minutes of expiring.

```bash
# Block an IP for 30 minutes
sudo ./apotropaios.sh add-rule \
    --src-ip 192.168.1.100 \
    --action drop \
    --duration temporary \
    --ttl 1800 \
    --description "Temp block suspicious host"
```

TTL range: 60 seconds (1 minute) to 2,592,000 seconds (30 days). Expiry is checked each time Apotropaios starts and can be checked manually via the Rule Expiry Watcher.

## Rule Configuration File Format

```ini
# Comments start with #
direction=inbound action=accept protocol=tcp dst_port=443 description="HTTPS"
direction=inbound action=drop src_ip=10.0.0.0/8 description="Block RFC1918"
direction=outbound action=accept protocol=udp dst_port=53 duration_type=temporary ttl=7200 description="DNS 2h"
```

Exported files include a `.sha256` checksum sidecar for integrity verification.
