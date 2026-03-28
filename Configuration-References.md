# Configuration References

## Configuration File

Default configuration is in `conf/apotropaios.conf`. For system-wide installation, copy to `/etc/apotropaios/apotropaios.conf`.

```ini
# ==============================================================================
# Apotropaios Configuration
# ==============================================================================

# Logging
LOG_LEVEL=INFO                  # TRACE|DEBUG|INFO|WARNING|ERROR|CRITICAL
LOG_DIR=data/logs               # Relative to install directory
LOG_MAX_SIZE_MB=100             # Max log file size before rotation
LOG_MAX_FILES=10                # Number of rotated logs to retain

# Default firewall backend (auto-detected if empty)
DEFAULT_BACKEND=                # firewalld|ipset|iptables|nftables|ufw

# Backup settings
BACKUP_DIR=data/backups
BACKUP_MAX_RETAINED=20          # Max backup archives to keep

# Rule settings
RULES_DIR=data/rules
RULE_DEFAULT_DURATION=permanent # permanent|temporary

# Security
LOCK_TIMEOUT=30                 # Lock acquisition timeout in seconds
```

## Log Levels

| Level | Numeric | Description |
|-------|---------|-------------|
| TRACE | 0 | Function entry/exit, variable values, loop iterations |
| DEBUG | 1 | Diagnostic detail for troubleshooting |
| INFO | 2 | Normal operations (default) |
| WARNING | 3 | Recoverable issues, fallback activations |
| ERROR | 4 | Failed operations that don't halt execution |
| CRITICAL | 5 | Fatal errors requiring immediate attention |

## Exit Codes

| Code | Constant | Meaning |
|------|----------|---------|
| 0 | `E_SUCCESS` | Operation succeeded |
| 1 | `E_GENERAL` | General/unspecified error |
| 2 | `E_USAGE` | Invalid arguments or usage |
| 3 | `E_PERMISSION` | Insufficient privileges |
| 10 | `E_OS_UNSUPPORTED` | OS not in supported list |
| 11 | `E_FW_NOT_FOUND` | Firewall backend not installed |
| 12 | `E_FW_NOT_RUNNING` | Firewall not active |
| 13 | `E_FW_INSTALL_FAIL` | Package installation failed |
| 20 | `E_RULE_INVALID` | Rule parameter validation failed |
| 21 | `E_RULE_EXISTS` | Duplicate rule ID |
| 22 | `E_RULE_NOT_FOUND` | Rule not in index |
| 23 | `E_RULE_APPLY_FAIL` | Backend failed to apply rule |
| 24 | `E_RULE_REMOVE_FAIL` | Backend failed to remove rule |
| 25 | `E_RULE_IMPORT_FAIL` | Import file processing failed |
| 30 | `E_BACKUP_FAIL` | Backup creation failed |
| 31 | `E_RESTORE_FAIL` | Restoration failed |
| 40 | `E_VALIDATION_FAIL` | Input validation rejected |
| 50 | `E_LOG_FAIL` | Logging subsystem failure |
| 51 | `E_LOG_HANDLE_LOST` | Log file descriptor lost |
| 60 | `E_LOCK_FAIL` | Lock file acquisition failed |
| 70 | `E_INTEGRITY_FAIL` | SHA-256 checksum mismatch |

## Validation Patterns

All user input is validated against these whitelist patterns before use:

| Pattern | Validates | Regex |
|---------|-----------|-------|
| `PATTERN_IPV4` | IPv4 address | `^([0-9]{1,3}\.){3}[0-9]{1,3}$` |
| `PATTERN_IPV6` | IPv6 address | `^([0-9a-fA-F]{0,4}:){2,7}[0-9a-fA-F]{0,4}$` |
| `PATTERN_PORT` | Port number | `^[0-9]{1,5}$` |
| `PATTERN_PORT_RANGE` | Port range | `^[0-9]{1,5}[-:][0-9]{1,5}$` |
| `PATTERN_PROTOCOL` | Protocol name | `^(tcp\|udp\|icmp\|icmpv6\|sctp\|all)$` |
| `PATTERN_HOSTNAME` | RFC 1123 hostname | `^[a-zA-Z0-9]([a-zA-Z0-9-]{0,61}...)*$` |
| `PATTERN_INTERFACE` | Network interface | `^[a-zA-Z][a-zA-Z0-9._-]{0,14}$` |
| `PATTERN_RULE_ID` | UUID v4 | `^[a-f0-9]{8}-[a-f0-9]{4}-...-[a-f0-9]{12}$` |
| `PATTERN_SAFE_PATH` | File path | `^[a-zA-Z0-9/_.-]+$` |
| `PATTERN_SHELL_META` | Shell injection | `[;\|&\`$(){}\\<>!#]` (rejection list) |

## Security Constants

| Constant | Value | Purpose |
|----------|-------|---------|
| `SECURE_UMASK` | 077 | Default umask for all operations |
| `SECURE_DIR_PERMS` | 700 | Directory permissions |
| `SECURE_FILE_PERMS` | 600 | File permissions |
| `MAX_INPUT_LENGTH` | 4096 | Maximum input string length |
| `MAX_PATH_LENGTH` | 4096 | Maximum file path length |
| `MAX_LOG_FILE_SIZE_BYTES` | 104857600 | Log rotation threshold (100MB) |
| `LOCK_TIMEOUT_SECONDS` | 30 | Lock acquisition timeout |
| `BACKUP_MAX_RETAINED` | 20 | Maximum backup archives |

## Rule Duration Limits

| Constant | Value | Duration |
|----------|-------|----------|
| `RULE_MIN_TTL_SECONDS` | 60 | 1 minute |
| `RULE_MAX_TTL_SECONDS` | 2592000 | 30 days |

## Supported Firewall Backends

| Backend | Binary | Service Name | Package (apt/dnf/pacman) |
|---------|--------|-------------|--------------------------|
| firewalld | `firewall-cmd` | `firewalld` | firewalld / firewalld / firewalld |
| ipset | `ipset` | — (kernel) | ipset / ipset / ipset |
| iptables | `iptables` | `iptables` | iptables / iptables / iptables |
| nftables | `nft` | `nftables` | nftables / nftables / nftables |
| ufw | `ufw` | `ufw` | ufw / ufw / ufw |
