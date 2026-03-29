# Developer Guide

Complete reference catalog of all code components, modules, functions, and their relationships.

## Module Reference

### Layer 1: Core Foundation

#### constants.sh
Readonly constants, version info, exit codes, validation patterns, terminal colors. Must be sourced first. No dependencies.

**Key exports:** `APOTROPAIOS_VERSION`, `SUPPORTED_OS_LIST[]`, `SUPPORTED_FW_LIST[]`, `SUPPORTED_FW_BINARIES[]`, `E_*` exit codes, `LOG_LEVEL_*` constants, `PATTERN_*` regex patterns, `RULE_ACTIONS[]`, `RULE_DIRECTIONS[]`, `COLOR_*` terminal colors.

#### logging.sh
Structured logging with file + console dual output, file descriptor tracking, log rotation, and automatic sensitive data masking.

**Public API:**
| Function | Description |
|----------|-------------|
| `log_init(dir, level)` | Initialize logging, create timestamped file |
| `log_shutdown()` | Flush and close file descriptor |
| `log_set_level(level)` | Change log level at runtime |
| `log_trace/debug/info/warning/error/critical(ctx, msg)` | Level-specific loggers |
| `log_get_file()` | Return current log file path |
| `log_get_level()` | Return current log level name |

#### errors.sh
Signal traps (EXIT, SIGTERM, SIGINT, SIGHUP, ERR), LIFO cleanup stack, retry with exponential backoff, try/fallback pattern.

**Public API:**
| Function | Description |
|----------|-------------|
| `error_init()` | Register all signal traps |
| `error_register_cleanup(func)` | Register cleanup handler (LIFO order) |
| `error_retry(max, delay, cmd...)` | Retry with exponential backoff |
| `error_with_fallback(primary, fallback, ctx)` | Try primary, fall back on failure |
| `error_die(msg, code)` | Log critical + exit |
| `error_safe_exec(var, cmd...)` | Execute without triggering set -e |

#### validation.sh
25+ whitelist validators for all user-supplied data types. Returns 0 (valid) or 1 (invalid).

**Public API:** `validate_port()`, `validate_port_range()`, `validate_ipv4()`, `validate_ipv6()`, `validate_ip()`, `validate_cidr()`, `validate_protocol()`, `validate_hostname()`, `validate_interface()`, `validate_file_path()`, `validate_zone()`, `validate_chain()`, `validate_table()`, `validate_table_family()`, `validate_ipset_name()`, `validate_rule_id()`, `validate_rule_action()`, `validate_rule_direction()`, `validate_duration_type()`, `validate_ttl()`, `validate_log_level()`, `validate_numeric()`, `validate_description()`, `sanitize_input()`

#### security.sh
Security controls: UUID generation, SHA-256 checksums, advisory locking, temp file management, sensitive variable scrubbing.

**Public API:** `security_init(base_dir)`, `security_check_root()`, `security_create_temp_file(prefix)`, `security_create_temp_dir(prefix)`, `security_register_sensitive_var(name)`, `security_scrub_vars()`, `security_file_checksum(file)`, `security_verify_checksum(file, expected)`, `security_acquire_lock(file, timeout)`, `security_release_lock(file)`, `security_secure_dir(dir)`, `security_secure_file(file)`, `security_validate_binary(name)`, `security_generate_uuid()`

#### utils.sh
Common helpers: timestamps, string manipulation, arrays, key-value file I/O, parallel execution, terminal formatting.

**Public API:** `util_timestamp()`, `util_timestamp_epoch()`, `util_to_lower()`, `util_to_upper()`, `util_trim()`, `util_is_command_available()`, `util_array_contains()`, `util_array_index()`, `util_confirm(msg)`, `util_human_duration(seconds)`, `util_human_bytes(bytes)`, `util_parallel_exec(max, cmds...)`, `util_print_banner()`, `util_print_separator()`, `util_print_kv(key, value)`, `util_read_kv_file(file, array)`, `util_write_kv_file(file, array)`

### Layer 2: Detection

#### os_detect.sh
Multi-method OS identification with 4 fallback methods. Results in global `OS_DETECTED_*` variables.

#### fw_detect.sh
Firewall discovery for all 5 backends. Results in global `FW_DETECTED_*` associative arrays.

### Layer 3: Firewall Backends

#### common.sh
Unified dispatch layer. Routes `fw_add_rule()`, `fw_remove_rule()`, etc. to `fw_{backend}_add_rule()` functions.

#### iptables.sh / nftables.sh / firewalld.sh / ufw.sh / ipset.sh
Each implements: `add_rule`, `remove_rule`, `list_rules`, `enable`, `disable`, `status`, `block_all`, `allow_all`, `reset`, `save`, `reload`, `export_config`

### Layer 4: Orchestration

#### rule_engine.sh
Rule lifecycle: `rule_create()`, `rule_remove()`, `rule_activate()`, `rule_deactivate()`, `rule_block_all_traffic()`, `rule_allow_all_traffic()`, `rule_check_expired()`

#### rule_index.sh
Persistent pipe-delimited storage: `rule_index_init()`, `rule_index_add()`, `rule_index_get()`, `rule_index_remove()`, `rule_index_update_field()`, `rule_index_list_ids()`, `rule_index_count()`, `rule_index_list_formatted()`

#### rule_state.sh
TTL tracking: `rule_state_set()`, `rule_state_get()`, `rule_state_remove()`, `rule_state_is_expired()`, `rule_state_time_remaining()`

#### rule_import.sh
Config file I/O: `rule_import_file(path, dry_run)`, `rule_export_file(path)`

#### backup.sh / restore.sh / immutable.sh
Backup lifecycle: `backup_create()`, `backup_list()`, `backup_create_restore_point()`, `backup_restore()`, `immutable_create()`, `immutable_verify()`, `immutable_list()`

#### installer.sh
Package management: `install_firewall(name)`, `update_firewall(name)`, `install_configure_firewall(name)`

### Layer 5: UI

#### menu_main.sh
Interactive menus with guided wizards and background expiry monitoring. Includes `_wizard_read()` cancel-aware input helper (all 29 prompts across 5 backends), `_firewalld_select_zone()` reusable zone picker (nameref), background expiry monitor (`_expiry_monitor_loop`, 30s interval), inline expiry alerts (`_menu_check_expiry_alerts`), the rule expiry watcher, and system rules audit.

## Global Variable Naming

| Prefix | Scope | Example |
|--------|-------|---------|
| `APOTROPAIOS_*` | Framework config/state | `APOTROPAIOS_VERSION` |
| `OS_DETECTED_*` | OS detection results | `OS_DETECTED_ID` |
| `FW_DETECTED_*` | Firewall detection (assoc arrays) | `FW_DETECTED_INSTALLED["iptables"]` |
| `FW_ACTIVE_BACKEND` | Current backend | `"iptables"` |
| `RULE_CREATE_ID` | Last created rule UUID | `"abc-def-123"` |
| `E_*` | Exit codes (readonly) | `E_SUCCESS` |
| `LOG_LEVEL_*` | Log constants (readonly) | `LOG_LEVEL_INFO` |
| `PATTERN_*` | Validation regexes (readonly) | `PATTERN_IPV4` |
| `COLOR_*` | Terminal colors (readonly) | `COLOR_RED` |
| `_*` | Internal/private | `_CLEANUP_STACK` |
