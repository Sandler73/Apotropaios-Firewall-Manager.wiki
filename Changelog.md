# Changelog

All notable changes to Apotropaios are documented here. This project adheres to [Semantic Versioning](https://semver.org/).

## [1.1.10] - 2026-03-29

### Automatic Rule Expiry + Proactive Alerts
- **Background expiry monitor:** Runs every 30s, auto-deactivates expired temporary rules, writes terminal alerts for rules within 10 minutes of expiring.
- **Inline menu alerts:** Main menu shows color-coded warnings for near-expiry and expired rules on every display.
- **Clean lifecycle:** Monitor registered with cleanup stack for signal-safe termination.

---

## [1.1.9] - 2026-03-29

### Bug Fixes
- **Firewalld status:** Shows all zones now (was default zone only).
- **Zone selector rewritten:** Nameref instead of `$()` subshell eliminates hang. Cancel keywords supported.
- **UFW port-less rules:** Forces extended syntax when no port given (simple path requires a port).
- **Error logging:** firewalld and ufw now capture actual stderr on failure instead of suppressing it.

---

## [1.1.8] - 2026-03-28

### Firewalld Full Zone Support + iptables Table Selection
- **Firewalld:** Dynamic zone selection in rule wizard and config submenu. Reset cleans all zones. Config expanded to 8 options with `_firewalld_select_zone()` reusable helper. New option: Change default zone.
- **iptables:** Config option 5 rewritten with table selector (filter/nat/mangle/raw/security). New option 7: full view of all tables.

---

## [1.1.7] - 2026-03-28

### Bug Fixes + Rule Wizard Cancel Support
- **Immutable verify false positive:** Returns 2 when no snapshots exist (was 0 = success).
- **Rule creation confirmation invisible:** `util_confirm()` wrote to stderr; replaced with `_wizard_read()` on stdout.
- **Firewalld rich rule protocol:** Added `protocol value=` element for tcp/udp/sctp when no port specified.
- **Expired rules message:** "Done" → "No expired rules." (green) when none found.
- **`_wizard_read()` cancel helper:** 29 prompts across all 5 backends support q/quit/cancel/back/b.

---

## [1.1.6] - 2026-03-28

### Interactive Mode + ShellCheck + Packaging
- **`--interactive` flag:** Explicit separation between interactive menu and CLI modes (mutually exclusive with commands and `--non-interactive`)
- **ShellCheck compliance:** 7 findings resolved (SC2015, SC2261, SC2155, SC1125, SC2120, SC2183, SC1091)
- **CI Node.js 24:** checkout@v6, upload-artifact@v6, download-artifact@v6
- **Security scan:** Refined CI pattern scan with file-based eval exclusions and context-aware filtering
- **Packaging:** `make dist-venv` (portable venv), `make release` (all 3 packages + unified SHA256SUMS.txt)
- **Documentation:** README 1,070+ lines, CODE_OF_CONDUCT 441 lines, LICENSE 412 lines (12 sections)
- **380 tests** (234 unit + 98 integration + 48 security)

---

## [1.1.5] - 2026-03-27

### Security Audit Fixes (4 Critical, 6 High)
- **C1:** Compound action removal now removes both LOG + terminal iptables rules (prevents orphaned LOG rules)
- **C2:** Security tests fixed from false passes (_log_sanitize → _log_sanitize_message)
- **C3:** Added `validate_table_family()` for nftables (inet/ip/ip6/arp/bridge/netdev)
- **C4:** Removed nft -f file fallback (command injection vector via semicolons in file mode)
- **H1:** Eliminated all `eval` from logging — literal `exec 3>>` instead
- **H2:** Lock acquisition uses `flock(1)` when available (atomic, no TOCTOU race)
- **H3:** `sanitize_input()` rewritten from blacklist to whitelist (`tr -cd 'safe_chars'`)
- **H5:** `make security-scan` false positives fixed (pipe exit code handling)
- **H6:** Log sanitization expanded: JSON, quoted values, HTTP Authorization headers
- **380 tests** (234 unit + 98 integration + 48 security)

---

## [1.1.4] - 2026-03-25

### Bug Fixes
- **BUG-009:** Fixed critical startup crash on Kali 2026.1 — PATTERN_SHELL_META regex version-dependent across bash ERE engines. 3-layer fix: whitelist PATTERN_SAFE_DIR, portable glob-based _contains_shell_meta(), expanded PATTERN_SAFE_PATH. Error messages now show rejected path.

### Security Testing
- New `tests/security/injection.bats`: **45 CWE-mapped tests** — CWE-78 (12), CWE-22 (5), CWE-20 (14), CWE-117/532 (3), CWE-732 (4), CWE-377 (2), CWE-200 (1), integrity (2), locking (2).

### CI/CD
- CI rewritten: 6 stages with security scan, multi-distro containers (5 distros), GitHub Step Summary. Release pipeline with security gate.

### Community Files
- Issue templates (4): bug report (174 lines), feature request (108), security vulnerability (116), documentation (99) + config.
- FUNDING.yml (92 lines), CONTRIBUTING.md (270 lines), CODE_OF_CONDUCT.md (104 lines).
- LICENSE expanded: MIT + 11 sections (208 lines) — warranty, liability, indemnification, firewall disclaimer.
- README.md: 372 lines, 35 shields, 15 sections, platform/firewall tables, back-to-top links.

### Makefile
- 40 targets: `dist-venv`, `release`, `dist-full`, `uninstall`, `dev-setup`, `check-deps`, `info`, `metrics`, `test-count`, `test-list`, `clean-all`, `security-scan`, `test-sec`, `test-sec-injection`, `test-help-system`.

### Testing: 353 total (215 unit + 98 integration + 45 security)

---

## [1.1.3] - 2026-03-23

### Features
- **Compound Actions:** Rules support comma-separated actions (e.g., `log,drop`, `log,accept`). Each backend handles this natively: iptables creates separate LOG + terminal rules; nftables combines in one expression; firewalld uses rich rule log clause; ufw enables logging separately.
- **Connection Tracking:** `--conn-state` flag for conntrack states (new, established, related, invalid, untracked). Comma-separated for multiple. iptables uses `-m conntrack --ctstate`; nftables uses `ct state`.
- **Log Options:** `--log-prefix` (max 29 chars), `--log-level` (syslog severity) for rules with log action.
- **Rate Limiting:** `--limit` (N/second|minute|hour|day), `--limit-burst` for traffic rate control.
- **UFW Backend Config Expansion:** Enable/disable application profiles with auto-detection of installed apps, set logging level (off/low/medium/high/full) with descriptions, set default policies (incoming/outgoing/routed).
- **Validation:** `validate_rule_action` supports compound actions with terminal count enforcement; new `validate_conn_state`, `validate_log_prefix`, `validate_rate_limit` functions.
- **Testing:** 308 total tests (22 new validation tests for compound actions, connection states, log prefix, rate limits).

---

## [1.1.2] - 2026-03-23

### Bug Fixes
- **BUG-008:** Fixed framework crash/exit on invalid input in Rule Management options 4–8. Menu functions now validate UUID format and file paths before calling engine functions, preventing bash `${1:?}` exit behavior. All errors display red descriptive messages and return to menu gracefully.

### Enhancements
- **ENH-007:** Firewall Management option 1 renamed to "Select active firewall backend"
- **ENH-008:** New Firewall Management option 8 "Backend configuration" with per-backend submenus:
  - **ipset:** Check/view/save/load config (`/etc/ipset.conf`), list active sets, create new set, flush sets
  - **iptables:** Check/view/save/restore rules, table summary, chain policies
  - **nftables:** Check/view/save config (`/etc/nftables.conf`), list tables/chains
  - **firewalld:** Default zone, list/active zones, services, rich rules, runtime vs permanent comparison
  - **ufw:** Check/view defaults (`/etc/default/ufw`), app profiles, logging, config files
- **ENH-009:** Import rules file scanner — browse `.conf/.rules/.txt` files from directory with size/date
- **ENH-010:** Export rules default path with timestamped filename, auto-create directory, overwrite protection

---

## [1.1.1] - 2026-03-23

### Features
- **Progressive Help System:** 3-tier layered help architecture
  - Tier 1: Enhanced global `--help` with categorized commands, color output, and pointer to Tier 2
  - Tier 2: Per-command `COMMAND --help` for all 17 commands — each with Synopsis, Description, Options/Arguments, Examples, Tips, and Related Commands
  - Tier 3: In-app interactive menu help (existing)
- Per-command help bypasses framework initialization for instant response
- New module: `lib/menu/help_system.sh` with `help_dispatch()` routing

### Testing & CI/CD
- **286 total tests** across 12 test files (from 97 in v1.0.0)
- New test files: os_detect (20), fw_detect (18), security (23), errors (24), rule_engine (19), backup (14), import_export (10), cli (29), help_system (32)
- Test fixtures: sample_rules.conf, invalid_rules.conf
- Expanded Makefile: 18 targets with per-suite execution and test-report
- Enhanced CI pipeline: 5-stage with multi-distro matrix (7 platforms)
- Comprehensive .gitignore

---

## [1.1.0] - 2026-03-22

### Bug Fixes
- **BUG-001:** Fixed ASCII banner displaying "Apptropaios" instead of "Apotropaios" (incorrect figlet output)
- **BUG-002:** Firewall detection now displays all 5 supported backends with installed/not-installed status, fixing incomplete detection display on systems with partial firewall installations (tested on Kali Linux 2026.1)
- **BUG-003:** Fixed rule creation failing on ipset backend due to missing required `set_name` parameter — rule creation wizard now prompts for all backend-specific fields
- **BUG-004:** Fixed "Firewall status" menu option failing with unhelpful errors — added permission error detection and user-friendly messages for iptables, nftables, and ipset backends
- **BUG-005:** Fixed "List current rules" menu option failing — same root cause and fix as BUG-004
- **BUG-006:** Fixed exit showing debug cleanup messages — changed default log level from DEBUG to INFO
- **BUG-007:** Fixed System Information (menu option 5) showing incomplete data — now re-detects firewall status on each display

### Enhancements
- **ENH-001:** Rule creation wizard now includes backend selection (Step 1) and backend-specific configuration fields (Step 3) for all 5 backends: firewalld (zone, permanent flag), ipset (set name, set type, entry, iptables integration), nftables (table, family), iptables (table, chain), ufw (auto-configured)
- **ENH-002:** Renamed Rule Management option 2 from "List all rules" to "List all Apotropaios rules" for clarity
- **ENH-003:** Added Rule Management option 3 "List existing System rules" — audits and displays all active rules across all installed firewall backends (iptables, nftables, firewalld, ufw, ipset) with formatted per-backend output
- **ENH-004:** Added Rule Expiry Watcher (Rule Management option 10) — displays all temporary rules with color-coded time remaining (green > 30min, yellow < 30min, red < 10min), `** EXPIRING SOON **` alerts for rules within 10 minutes of expiry, and ability to extend rule timers or process expired rules immediately
- **ENH-005:** Expired rule cleanup verified to use UUID comment tags (`apotropaios:<UUID>`) for targeted removal without affecting other rules
- **ENH-006:** Added comprehensive GitHub wiki documentation (15 pages) with mermaid architecture diagrams

### Documentation
- Added wiki pages: Home, Sidebar, Footer, Architecture and Design (with 8 mermaid diagrams), Changelog, Configuration References, Contributing, Developer Guide, Development Guide, FAQ, Operational Scenarios (8 real-world examples), Quick Start Guide, Security Policy, Troubleshooting Guide, Usage Guide

### Testing & CI/CD (254 tests across 11 files)
- **Unit tests (193):** validation (47), logging/utils (28), os_detect (20), fw_detect (18), security (23), errors (24), rule_engine (19), backup (14)
- **Integration tests (61):** lifecycle (22), import_export (10), cli (29)
- **Test fixtures:** sample_rules.conf (valid rules), invalid_rules.conf (negative testing)
- **Makefile expansion:** 15 individual test targets, test-report with per-file breakdown, syntax-check stage
- **CI/CD:** Enhanced pipeline with TAP output, artifact upload on failure, per-distro test isolation
- **Comprehensive .gitignore:** runtime data, build artifacts, editor files, OS files, security-sensitive files

---

## [1.0.0] - 2026-03-21

### Added
- **Core Infrastructure:** Constants (270+ readonly values), structured logging (FD tracking, rotation, sanitization), error handling (signal traps, LIFO cleanup stack, retry/fallback), input validation (25+ whitelist validators), security controls (UUID, SHA-256, locking, variable scrubbing), common utilities
- **OS Detection:** Multi-method detection for Ubuntu, Kali, Debian 12, Rocky 9, AlmaLinux 9, Arch Linux with 4 fallback methods (os-release, lsb-release, redhat-release, uname)
- **Firewall Detection:** Version extraction and status checking for firewalld, ipset, iptables, nftables, ufw
- **Firewall Backends:** Full implementations for iptables, nftables, firewalld, ufw, ipset with unified dispatch interface (adapter pattern)
- **Rule Engine:** Rule creation/removal/activation/deactivation with UUID tracking, persistent pipe-delimited index, TTL-based temporary rules with automatic expiry detection
- **Rule Import/Export:** Configuration file import with per-line validation and dry-run support, export with SHA-256 checksum sidecar
- **Backup System:** Timestamped compressed archives with manifest, automatic restore points before destructive operations, retention management (max 20), immutable snapshots with `chattr +i` and integrity verification
- **Installer:** Package installation and update via apt/dnf/pacman with automatic OS detection and restore points
- **Interactive Menu:** Full menu-driven interface with 8 submenus
- **CLI Interface:** Complete command-line interface with 15+ sub-commands
- **Testing:** BATS test suite with 97 tests (47 validation + 28 logging/security + 22 integration)
- **CI/CD:** GitHub Actions pipeline with 7-platform matrix, release automation with version verification
- **Documentation:** README, Usage Guide, Setup Guide, Developer Guide, Development Guide, Changelog

### Security
- Whitelist input validation on all user-supplied data (OWASP CRG, CWE-20)
- Shell metacharacter injection protection (CWE-78)
- Path traversal detection and rejection
- Secure file permissions (600/700) on all data files
- Advisory locking with stale lock detection and timeout
- Sensitive variable scrubbing on exit
- Log message sanitization (passwords, tokens automatically masked)
- SHA-256 integrity verification on backups and imports
- Immutable filesystem attributes on critical snapshots
- Command construction via arrays (never string interpolation)
