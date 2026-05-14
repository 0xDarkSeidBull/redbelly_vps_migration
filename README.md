# 🔴 Redbelly Mainnet Validator Migration Guide
### Old VPS → New VPS 

> **⚠️ Critical Warning:** Never run the same Node ID + same vote key on both VPS simultaneously. Double-signing can result in slashing or validator penalties.

---

## 📋 Table of Contents

1. [Prerequisites](#1-prerequisites)
2. [Prepare New VPS](#2-prepare-new-vps)
3. [Point Domain to New VPS](#3-point-domain-to-new-vps)
4. [Backup from Old VPS](#4-backup-from-old-vps)
5. [Install Redbelly on New VPS](#5-install-redbelly-on-new-vps)
6. [Installer Walkthrough](#6-installer-walkthrough)
7. [Fix Firewall (if UDP error)](#7-fix-firewall-if-udp-error)
8. [Enable HTTP RPC](#8-enable-http-rpc)
9. [Verify Node is Running](#9-verify-node-is-running)
10. [Check Sync Status](#10-check-sync-status)
11. [Safe Cutover: Stop Old VPS](#11-safe-cutover-stop-old-vps)
12. [When to Delete Old VPS](#12-when-to-delete-old-vps)

---

## 1. Prerequisites

**New VPS minimum specs:**

| Resource | Requirement |
|----------|-------------|
| vCPU     | 4 cores     |
| RAM      | 8 GB+       |
| Storage  | 200+ GB SSD/NVMe |
| OS       | Ubuntu 22.04 / 24.04 |

**What you'll need from your old VPS:**
- Validator private key (`.privatekey`)
- Your Node ID
- Your domain name

---

## 2. Prepare New VPS

```bash
# Update system
apt update && apt upgrade -y

# Set timezone to UTC
timedatectl set-timezone UTC

# Configure firewall
ufw allow 22
ufw allow 80
ufw allow 443
ufw allow 8545
ufw allow 1111
ufw allow 1888
ufw allow 6540/udp
ufw enable
ufw status
```

---

## 3. Point Domain to New VPS

> 🚨 **Do this BEFORE running the installer.** Certbot needs your domain to already resolve to the new VPS IP to issue a valid SSL certificate. If DNS is not updated first, SSL will fail and the installer will error out.

In your **Cloudflare DNS or your DNS provider** panel:

| Field   | Value          |
|---------|----------------|
| Type    | A              |
| Name    | @              |
| Content | `NEW_VPS_IP`   |
| Proxy   | DNS only (grey cloud) |
| TTL     | Auto           |

Wait **5–15 minutes** for propagation, then verify:

```bash
nslookup yourdomain.xyz
# Should return your NEW VPS IP
```

---

## 4. Backup from Old VPS

> 🔐 Do this **before** touching anything on the new VPS.

**Step 4a — Export validator private key:**
```bash
cat /etc/redbelly/.privatekey
# Copy and save this LOCALLY and SECURELY
```

**Step 4b — Save service config (optional but recommended):**
```bash
cat /etc/systemd/system/redbelly.service
```

Note down:
- `Node ID`
- `Domain`
- `Port configuration`

---

## 5. Install Redbelly on New VPS

Download the latest installer from the [official Redbelly releases](https://github.com/redbelly) or upload via SFTP:

```bash
# Make installer executable
chmod +x rbn-installer-mainnet-vX.X.X.run

# Run installer
./rbn-installer-mainnet-vX.X.X.run
```

> **Tip:** If GitHub download fails, use `scp` or FileZilla to SFTP the `.run` file from your local machine.

---

## 6. Installer Walkthrough

Answer the prompts as follows:

```
Continue?                  → y
DNS / Domain               → yourdomain.xyz
Install certbot (SSL)?     → y
Email (for SSL cert)       → your@email.com
Node ID                    → <paste your Node ID>
Vote private key           → <paste key from Step 4a>
Consensus port             → 1888
Recovery port              → 1111
Enable UDP status server?  → y
UDP port                   → 6540
Enable debug logging?      → n
Install logrotate?         → y
State scheme               → path
GC mode                    → full
Download snapshot?         → y    ← important for fast sync
```

---

## 7. Fix Firewall (if UDP error)

If the installer throws a firewall or UDP-related error:

```bash
ufw allow 6540/udp
ufw reload
```

Then re-run the installer.

---

## 8. Enable HTTP RPC

Edit the systemd service file:

```bash
nano /etc/systemd/system/redbelly.service
```

Find the `ExecStart` line and add the following **before** `--mainnet`:

```
--http \
--http.addr=0.0.0.0 \
--http.api=eth,txpool,net,web3 \
--http.vhosts=* \
--http.port=8545 \
```

**Example ExecStart (after edit):**
```
ExecStart=/usr/local/bin/rbbc ... \
  --http \
  --http.addr=0.0.0.0 \
  --http.api=eth,txpool,net,web3 \
  --http.vhosts=* \
  --http.port=8545 \
  --mainnet
```

Apply changes:

```bash
systemctl daemon-reload
systemctl restart redbelly
```

> **Note:** If `curl localhost:8545` returns empty or `connection refused`, HTTP RPC is not enabled. Add the `--http` flags above and restart the service.

---

## 9. Verify Node is Running

```bash
# Check service status
systemctl status redbelly
# Expected: active (running)

# Watch live logs
journalctl -u redbelly -f
```

Look for log lines like:
```
Imported new chain segment ... blocks=1
```

---

## 10. Check Sync Status

**Check your local block height:**
```bash
curl -sk https://localhost:8545 \
  -H "Content-Type: application/json" \
  -d '{"jsonrpc":"2.0","method":"eth_blockNumber","params":[],"id":1}'
```

**Check latest network block:**
```bash
curl -sk https://governors.mainnet.redbelly.network \
  -H "Content-Type: application/json" \
  -d '{"jsonrpc":"2.0","method":"eth_blockNumber","params":[],"id":1}'
```

**Full behind-check script:**
```bash
LOCAL=$(curl -sk https://localhost:8545 \
  -H "Content-Type: application/json" \
  -d '{"jsonrpc":"2.0","method":"eth_blockNumber","params":[],"id":1}' \
  | jq -r '.result')

LATEST=$(curl -sk https://governors.mainnet.redbelly.network \
  -H "Content-Type: application/json" \
  -d '{"jsonrpc":"2.0","method":"eth_blockNumber","params":[],"id":1}' \
  | jq -r '.result')

echo "Local:  $((LOCAL))"
echo "Latest: $((LATEST))"
echo "Behind: $((LATEST - LOCAL)) blocks"
```

**Sync speed estimates:**

| Condition | ETA |
|-----------|-----|
| Good peers + snapshot | 3–6 hours |
| Average sync | 4–12 hours |
| Slow peers / no snapshot | 8–16 hours |

Run the behind-check every 15–30 mins to track progress.

---

## 11. Safe Cutover: Stop Old VPS

> ✅ Only do this **after** new VPS is synced and stable.

**On the OLD VPS:**
```bash
systemctl stop redbelly
pkill -9 rbbc
```

Confirm it's stopped:
```bash
systemctl status redbelly
# Should show: inactive (dead)
```

---

## 12. When to Delete Old VPS

Delete old VPS only when **all** of these are true:

- [ ] `systemctl status redbelly` → `active (running)` on new VPS
- [ ] New node is near latest block height (< 100 blocks behind)
- [ ] Node has been stable for at least 30–60 minutes
- [ ] Old VPS Redbelly is fully stopped (`systemctl stop redbelly`)
- [ ] Any other services (Nexus, etc.) have been migrated off old VPS

```bash
# Final confirmation on new VPS
systemctl status redbelly

# Final block check
LOCAL=$(curl -sk https://localhost:8545 -H "Content-Type: application/json" \
  -d '{"jsonrpc":"2.0","method":"eth_blockNumber","params":[],"id":1}' | jq -r '.result')
LATEST=$(curl -sk https://governors.mainnet.redbelly.network -H "Content-Type: application/json" \
  -d '{"jsonrpc":"2.0","method":"eth_blockNumber","params":[],"id":1}' | jq -r '.result')
echo "Behind: $((LATEST - LOCAL)) blocks"
```

If behind < 100 and status is running → **safe to delete old VPS ✅**

---

## 🆘 Common Issues

| Issue | Fix |
|-------|-----|
| UDP port error during install | `ufw allow 6540/udp && ufw reload`, re-run installer |
| `curl` to localhost returns empty | Add `--http` flags to service file (Step 8) |
| Domain not resolving to new IP | Check Cloudflare DNS, wait propagation, verify with `nslookup` |
| Node stuck at same block | Check peers: `journalctl -u redbelly -f` — restart if needed |
| SSL cert fails | Ensure port 80 is open and domain resolves correctly before running installer |

---

## 🚨 TLS Certificate / Wrong Hostname Error

This is a **rare but critical** issue. If your node crashes with:

```
Hostname verification failed:
x509: certificate is valid for yourdomain.xyz, not <other-domain>
```

This can happen due to a bad snapshot or stale validator metadata carrying an old hostname.

**Symptoms:**
```bash
systemctl status redbelly
# Shows: restart loop / exit code 1
```

**Check logs:**
```bash
journalctl -u redbelly -n 100 --no-pager
tail -n 100 /var/log/redbelly/rbn_logs/rbbc_logs_error.log
```

**Fix — Remove corrupted DB and resync from scratch:**
```bash
systemctl stop redbelly
pkill -9 rbbc

rm -rf /opt/redbelly/rbn/database
rm -rf /opt/redbelly/rbn/geth

systemctl restart redbelly
systemctl status redbelly
```

**Verify recovery:**
```bash
journalctl -u redbelly -f
```

You should see:
```
Imported new chain segment
Committed block from block downloader
```

> ⚠️ After this fix, the node will re-sync from snapshot. Expect a few hours of sync time before it catches up.

---

## 📁 Key File Locations

```
/etc/redbelly/.privatekey              ← Validator private key (KEEP SAFE)
/etc/systemd/system/redbelly.service   ← Service config (HTTP RPC flags here)
/opt/redbelly/rbn                      ← Chain data directory (database + geth)
/var/log/redbelly/rbn_logs/            ← Node logs (error logs here)
```

---

## 🔗 Useful Links

- [Redbelly Network Docs](https://docs.redbelly.network)
- [Redbelly GitHub](https://github.com/redbelly)
- [Block Explorer](https://explorer.redbelly.network)
- [Network RPC](https://governors.mainnet.redbelly.network)

---

*Community-tested migration guide based on real validator migration experience.*
