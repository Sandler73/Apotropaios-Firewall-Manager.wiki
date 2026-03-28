# Security Policy

## Security Model

Apotropaios is a security tool that manages critical network infrastructure. Its security model follows defense-in-depth principles derived from OWASP CRG, NIST SP 800-218 (SSDF), CWE/SANS Top 25, and Microsoft SDL.

### Trust Boundaries

```
Untrusted │ Validated │ Internal Processing │ System Commands
──────────┼───────────┼─────────────────────┼────────────────
User CLI  → validate_ → rule_engine         → iptables/nft/...
Menu input→ sanitize_ → build cmd args[]    → execute array
Config    → parse+val → rule_import         → fw_add_rule()
Backup    → checksum  → tar extract         → restore config
```

All data crossing a trust boundary is validated before use.

### Input Security (CWE-20, CWE-78)

Every user-supplied value is validated using whitelist patterns before any use:

- **Ports** — Numeric only, range 1–65535
- **IP addresses** — Octet validation, IPv4/IPv6 format check, CIDR prefix bounds
- **Protocols** — Allowlist: tcp, udp, icmp, icmpv6, sctp, all
- **Hostnames** — RFC 1123 pattern match
- **File paths** — No `..` traversal, no shell metacharacters, no null bytes
- **Firewall names** — Restricted character set, bounded length
- **Rule IDs** — UUID v4 format only
- **Descriptions** — Length-bounded, metacharacter-free

Shell metacharacters (`;|&\`$(){}\\<>!#`) are explicitly rejected in all inputs.

### Command Construction Security

Firewall commands are built using **bash arrays**, never string interpolation:

```bash
# SAFE: Array-based command construction
local -a cmd_args=("-A" "INPUT" "-p" "${protocol}" "--dport" "${port}" "-j" "ACCEPT")
iptables "${cmd_args[@]}"

# NEVER: String interpolation (injection risk)
# iptables -A INPUT -p ${protocol} --dport ${port} -j ACCEPT
```

### File Security

- All data files created with permissions `600` (owner read/write only)
- All data directories created with permissions `700` (owner only)
- Umask set to `077` at initialization
- Temporary files use `mktemp` with secure permissions
- File writes use temp + atomic rename pattern
- Lock files use `set -o noclobber` for atomic creation

### Cryptographic Integrity

- Backup archives include SHA-256 checksums
- Import files can have `.sha256` sidecar for verification
- Immutable snapshots verified against stored checksums
- Hash computation uses `sha256sum`, `shasum -a 256`, or `openssl dgst -sha256` (fallback chain)

### Memory Security

- Sensitive variables registered via `security_register_sensitive_var()`
- On exit, all registered variables are overwritten with junk data then unset
- Cleanup handlers fire on EXIT, SIGTERM, SIGINT, SIGHUP

### Logging Security

- Passwords, tokens, API keys, and secrets are automatically masked in all log output
- Pattern: `password=***MASKED***`, `token=***MASKED***`
- Control characters stripped from log messages
- Log files written with `600` permissions

### Advisory Locking

- Lock files prevent concurrent Apotropaios instances from corrupting state
- Stale lock detection: if the PID in the lock file is dead, the lock is removed
- Configurable timeout (default: 30 seconds)

## Reporting Vulnerabilities

If you discover a security vulnerability in Apotropaios, please report it responsibly:

1. **Do not** create a public GitHub issue for security vulnerabilities
2. Email security concerns to the maintainers with the subject line: `[SECURITY] Apotropaios vulnerability report`
3. Include:
   - Description of the vulnerability
   - Steps to reproduce
   - Potential impact assessment
   - Suggested fix (if any)

We aim to acknowledge reports within 48 hours and provide a fix within 7 days for critical issues.

## Supported Versions

| Version | Security Support |
|---------|-----------------|
| 1.1.x | Active |
| 1.0.x | Critical fixes only |
| < 1.0 | Not supported |

## Security Checklist for Contributors

Before submitting code, verify:

- [ ] All user input validated via `validate_*` functions
- [ ] No raw input interpolated into commands or paths
- [ ] File operations use secure permissions
- [ ] Sensitive data never written to logs
- [ ] Error messages don't leak internal paths or system details
- [ ] Temporary files cleaned up in all exit paths
- [ ] ShellCheck passes with zero warnings
