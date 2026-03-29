# Operational Scenarios

Real-world usage examples for common firewall management tasks.

## Scenario 1: Securing a Web Server

**Goal:** Allow HTTP/HTTPS inbound, SSH from a management subnet, block everything else.

```bash
# Start with a baseline backup
sudo ./apotropaios.sh backup pre-webserver-lockdown

# Select iptables as the backend
sudo ./apotropaios.sh --backend iptables add-rule \
    --direction inbound --protocol tcp --dst-port 80 \
    --action accept --description "Allow HTTP"

sudo ./apotropaios.sh --backend iptables add-rule \
    --direction inbound --protocol tcp --dst-port 443 \
    --action accept --description "Allow HTTPS"

sudo ./apotropaios.sh --backend iptables add-rule \
    --direction inbound --protocol tcp --dst-port 22 \
    --src-ip 10.0.1.0/24 --action accept \
    --description "Allow SSH from management subnet"

# Allow established connections
sudo ./apotropaios.sh --backend iptables add-rule \
    --direction outbound --action accept \
    --description "Allow outbound traffic"

# Verify
sudo ./apotropaios.sh list-rules
```

## Scenario 2: Temporary Block During Investigation

**Goal:** Block a suspicious IP for 2 hours while investigating.

```bash
# Block for 7200 seconds (2 hours)
sudo ./apotropaios.sh --backend iptables add-rule \
    --src-ip 203.0.113.50 \
    --action drop \
    --duration temporary \
    --ttl 7200 \
    --description "Suspicious activity investigation"

# Monitor the timer
sudo ./apotropaios.sh --interactive
# Navigate to: Rule Management > Rule expiry watcher

# Extend if investigation takes longer
# From the watcher menu: select "Extend a rule timer"
```

## Scenario 3: Bulk IP Blocking with ipset

**Goal:** Block a list of known malicious IPs efficiently.

```bash
# Use the interactive wizard for ipset
sudo ./apotropaios.sh --interactive
# Rule Management > Create new rule
# Step 1: Select "ipset"
# Step 2: direction=inbound, action=drop
# Step 3: set_name=blocklist, set_type=hash:net, entry=203.0.113.0/24
# Step 4: permanent

# Add more IPs to the same set via CLI
# (Future: import from threat feed file)
```

## Scenario 4: Pre-Deployment Firewall Audit

**Goal:** Audit current firewall state before deploying new application.

```bash
# Full system audit
sudo ./apotropaios.sh detect

# View ALL rules across all backends
sudo ./apotropaios.sh --interactive
# Rule Management > List existing System rules

# Create backup of current state
sudo ./apotropaios.sh backup pre-deployment-audit

# Create immutable snapshot (cannot be modified)
sudo ./apotropaios.sh --interactive
# Backup & Recovery > Create immutable snapshot
```

## Scenario 5: Migration Between Firewall Backends

**Goal:** Move from iptables to nftables.

```bash
# 1. Export current Apotropaios rules
sudo ./apotropaios.sh export /tmp/current-rules.conf

# 2. Backup everything
sudo ./apotropaios.sh backup pre-migration

# 3. Install nftables if needed
sudo ./apotropaios.sh install nftables

# 4. Import rules with nftables as the backend
sudo ./apotropaios.sh --backend nftables import /tmp/current-rules.conf

# 5. Verify
sudo ./apotropaios.sh --backend nftables status
sudo ./apotropaios.sh list-rules
```

## Scenario 6: Emergency Network Lockdown

**Goal:** Immediately block all network traffic during a security incident.

```bash
# This creates a restore point automatically
sudo ./apotropaios.sh block-all

# When the incident is resolved, restore
sudo ./apotropaios.sh allow-all

# Or restore from the auto-created backup
sudo ./apotropaios.sh restore data/backups/apotropaios_backup_restore_pre_block_all_*.tar.gz
```

## Scenario 7: Multi-Backend Management

**Goal:** Use nftables for general rules and ipset for IP blocklists.

```bash
# General rules via nftables
sudo ./apotropaios.sh --backend nftables add-rule \
    --direction inbound --protocol tcp --dst-port 22 \
    --action accept --description "SSH access"

# Blocklist via ipset (use interactive wizard)
sudo ./apotropaios.sh --interactive
# Rule Management > Create new rule > select ipset
# Configure: set_name=threat-feed, set_type=hash:net

# Both backends' rules are tracked in the unified index
sudo ./apotropaios.sh list-rules
```

## Scenario 8: Scheduled Maintenance Window

**Goal:** Temporarily allow extra ports for maintenance, auto-close after.

```bash
# Allow management ports for 4 hours (14400 seconds)
sudo ./apotropaios.sh --backend iptables add-rule \
    --protocol tcp --dst-port 8080 \
    --action accept \
    --duration temporary --ttl 14400 \
    --description "Maintenance: admin panel"

sudo ./apotropaios.sh --backend iptables add-rule \
    --protocol tcp --dst-port 9090 \
    --action accept \
    --duration temporary --ttl 14400 \
    --description "Maintenance: monitoring"

# Rules will auto-expire after 4 hours
# Monitor via: Rule Management > Rule expiry watcher
```
