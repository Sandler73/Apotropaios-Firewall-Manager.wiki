# Development Guide

Guide for developers contributing to the Apotropaios project.

## Environment Setup

```bash
# Clone
git clone https://github.com/Sandler73/Apotropaios-Firewall-Manager.git
cd apotropaios

# Install BATS (test framework)
git clone --depth 1 https://github.com/bats-core/bats-core.git /tmp/bats
sudo /tmp/bats/install.sh /usr/local

# Install ShellCheck (linter)
sudo apt-get install shellcheck    # Debian/Ubuntu/Kali
sudo dnf install ShellCheck        # RHEL
sudo pacman -S shellcheck          # Arch

# Verify
make test
```

## Development Workflow

1. Create a feature branch from `develop`
2. Implement changes following coding standards
3. Run `make lint` — zero ShellCheck warnings required
4. Run `make test` — all 380 tests must pass
5. Add tests for new functionality
6. Update docs, changelog, and `tasks/sync_function.md`
7. Submit pull request to `develop`

## Coding Standards

### Source Guards
Every module must prevent double-sourcing:
```bash
[[ -n "${_APOTROPAIOS_MODULE_LOADED:-}" ]] && return 0
readonly _APOTROPAIOS_MODULE_LOADED=1
```

Main entry point must have a BATS-compatible source guard:
```bash
if [[ "${BASH_SOURCE[0]}" == "${0}" ]]; then
    main "$@"
fi
```

### Function Design
- Single responsibility per function
- Parameter validation at the top: `local param="${1:?func_name requires param}"`
- Return codes as contracts: 0=success, 1=expected failure, 2=usage error
- Use `return` in library functions, never `exit`
- Document with header: Description, Parameters, Returns

### Input Validation
- Validate at every trust boundary
- Whitelist patterns, never blacklists
- Shell metacharacters rejected explicitly
- Never interpolate raw input into commands or paths

### Arithmetic Safety
Under `set -e`, all `(( ))` arithmetic must append `|| true`:
```bash
((count++)) || true
((retries--)) || true
```

### Variable Quoting
Quote every variable expansion. The only exception is intentional word splitting (rare, must be commented).

### Logging
- Log before and after operations
- Include context in every log call
- Never log sensitive data
- Use structured format: `[timestamp] [LEVEL] [context] [cid:ID] message`

## Testing

### Test Organization
```
tests/
├── helpers/test_helper.bash   # Sources libs at FILE LEVEL
├── unit/                      # Pure function tests (no stubs)
└── integration/               # Multi-function flow tests
```

### Key Rules
1. **Source at file level** — Libraries must be sourced outside of any function in the test helper. Sourcing inside `setup()` causes `declare -A` arrays to lose their `-A` attribute.
2. **Reset with unset+declare** — Clear associative arrays using `unset VAR; declare -gA VAR=()`, never `VAR=()`.
3. **Test the contract** — Don't mock external commands in BATS. Test the grep pattern, the validation logic, the data flow — not the plumbing.
4. **Use `declare -A`** — In BATS test functions, use `declare -A` (not `local -A`) for arrays passed via nameref.
5. **No test interdependence** — Each test starts with fresh state via `setup()`.

### Writing Tests
```bash
@test "validate_port: rejects port above 65535" {
    run validate_port "70000"
    [ "$status" -eq 1 ]
}
```

For functions that modify global state, avoid BATS `run`:
```bash
@test "rule_state: tracks active state" {
    rule_state_set "${test_id}" "active" "permanent" "0"
    local state
    state="$(rule_state_get "${test_id}")"
    [ "${state}" = "active" ]
}
```

### Running Tests
```bash
make test              # Lint + all tests (380 tests)
make test-unit         # Unit tests only (~2s)
make test-integration  # Integration tests (~5s)
make test-sec          # Security/CWE tests
make lint              # ShellCheck only
make security-scan     # Static pattern analysis
```

### Packaging
```bash
make dist              # Runtime distribution tarball
make dist-full         # Full distribution (includes tests, CI, tasks)
make dist-venv         # Portable venv package (activate.sh + bin/ wrapper)
make release           # All 3 packages + unified SHA256SUMS.txt
```

## CI/CD Pipeline

The GitHub Actions pipeline tests across 7 platforms:

| Runner | Method |
|--------|--------|
| Ubuntu 22.04 | Native runner |
| Ubuntu 24.04 | Native runner |
| Debian 12 | Container |
| Kali Linux | Container (kalilinux/kali-rolling) |
| Rocky Linux 9 | Container (--allowerasing) |
| AlmaLinux 9 | Container (--allowerasing) |
| Arch Linux | Container (archlinux:latest) |

Key CI design decisions:
- `fail-fast: false` — all platforms run even if one fails
- `FORCE_JAVASCRIPT_ACTIONS_TO_NODE24: true` — future-proof
- `make` targets as single source of truth
- Test artifacts uploaded on failure

## Adding a New Firewall Backend

1. Create `lib/firewall/newfw.sh`
2. Implement all 12 required functions: `fw_newfw_{add_rule, remove_rule, list_rules, enable, disable, status, block_all, allow_all, reset, save, reload, export_config}`
3. Add to parallel arrays in `constants.sh`: `SUPPORTED_FW_LIST`, `SUPPORTED_FW_BINARIES`, `SUPPORTED_FW_SERVICES`, `SUPPORTED_FW_PACKAGES`
4. Source the module in `apotropaios.sh`
5. Add detection in `fw_detect.sh`: `_fw_get_version`, `_fw_check_running`
6. Add backend-specific fields in the rule creation wizard (`menu_main.sh`)
7. Write tests
8. Update `tasks/sync_function.md`
9. Update docs and changelog

## Release Process

1. Update `APOTROPAIOS_VERSION` in `lib/core/constants.sh`
2. Update `docs/changelog.md` and `docs/wiki/Changelog.md`
3. Run full test suite: `make test`
4. Tag: `git tag v1.x.x`
5. Push: `git push origin v1.x.x`
6. The release workflow automatically builds and publishes
