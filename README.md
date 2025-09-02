# Home Network Optimization: Rogers ➜ TP‑Link Wi‑Fi 7 (Bridge Mode, DNS, Wi‑Fi 6E/7)

![Status](https://img.shields.io/badge/status-active-brightgreen)
![Type](https://img.shields.io/badge/type-case--study-blue)
![License](https://img.shields.io/badge/license-MIT-informational)

A practical, reproducible guide to replacing an ISP gateway (Rogers) with a TP‑Link Wi‑Fi 7 router, eliminating Double NAT, restoring full throughput, and tuning modern Wi‑Fi (2.4/5/6 GHz, WPA3, OFDMA/MU‑MIMO, MLO).

---

## Table of Contents
- [Overview](#overview)
- [Architecture](#architecture)
- [Prereqs](#prereqs)
- [Steps](#steps)
- [Verification](#verification)
- [Troubleshooting](#troubleshooting)
- [What I Learned](#what-i-learned)
- [References](#references)
- [License](#license)

---

## Overview
**Problem:** Double NAT + QoS misconfig caused poor speeds; unstable Wi‑Fi upstairs despite a Wi‑Fi 6E client (Intel AX210).  
**Goal:** Make the ISP box a pure modem (bridge), hand routing to TP‑Link, and optimize Wi‑Fi + DNS privacy.

---

## Architecture
```
[Internet]
     |
[Rogers Gateway] --(Bridge Mode ON)--> [TP‑Link BE Router]
                                           |  |  |
                                        2.4G 5G 6G
                                           |  |  |
                                    PCs / Phones / TVs
```

> Tip: Keep SSIDs separate during testing: `Home_2G`, `Home_5G`, `Home_6G`.

If you add a diagram under `images/network-diagram.png`, embed with:
```md
![Network Diagram](./images/network-diagram.png)
```

---

## Prereqs
- Rogers gateway with bridge mode support (10.0.0.1).
- TP‑Link Wi‑Fi 7 router (e.g., Archer BE series).
- Admin access to both devices.
- A client with Wi‑Fi 6E (AX210) or Wi‑Fi 7 (phone) for testing.

---

## Steps

### 1) Enable Bridge Mode on Rogers
- Visit `http://10.0.0.1` (or `http://192.168.0.1`).
- Login (often `cusadmin` + device password on sticker).
- **Gateway → At a Glance → Bridge Mode: Enable**.
- Use LAN Port 1 to connect to TP‑Link WAN.

### 2) Fix Throughput (QoS)
- TP‑Link UI → **Advanced → QoS**.
- Disable or reconfigure any bandwidth limits.
- Re‑test speed (Speedtest, fast.com).

### 3) Wi‑Fi Band Tuning
- Disable **Smart Connect** (temporarily).
- Set unique SSIDs for 2.4/5/6 GHz; use **WPA3** where supported.
- Enable **OFDMA/MU‑MIMO**.
- Prefer **5 GHz** for gaming across rooms; use **6 GHz** for same‑room max speed.
- MLO SSID: works as true multi‑link on Wi‑Fi 7 devices; Wi‑Fi 6E clients join single‑band.

### 4) DNS & Privacy
- TP‑Link → **Advanced → Network → DHCP Server** → set DNS (e.g., Cloudflare `1.1.1.1`/`1.0.0.1`).
- Enable **DNS‑over‑HTTPS (DoH)** if available.
- Verify on client:
  ```powershell
  nslookup example.com
  ipconfig /all
  ```

### 5) Alternatives for Weak Spots
- Consider **MoCA** (coax) or **Powerline** for wired‑like stability where 6 GHz falls off.

---

## Verification
On Windows:
```powershell
ping 8.8.8.8 -t               # Packet loss / jitter check
netsh wlan show interfaces     # Confirm band & channel
```
On Linux/macOS:
```bash
ping 8.8.8.8
```

Expect: public WAN IP on TP‑Link, stable latency on chosen band, and full ISP speed with QoS corrected.

---

## Troubleshooting
- **Can’t reach Rogers after bridging:** connect a laptop directly to the gateway and set a temporary static IP (e.g., 10.0.0.2) to access 10.0.0.1.
- **Don’t see 5 GHz on PC:** set 5 GHz to non‑DFS channels (36/40/44/48); update adapter drivers.
- **Family DNS for all but a few devices:** TP‑Link HomeShield profiles, device‑level DNS, or external DHCP/DNS (e.g., Pi‑hole).  
- **Random drops:** split SSIDs, lock client to the best band, check interference and channel width.

---

## What I Learned
- WAN vs LAN, public vs private IPs, DHCP, DNS, MAC reservations.
- Bridge Mode, Double NAT, QoS tuning, MTU considerations.
- WPA3, OFDMA/MU‑MIMO, Wi‑Fi 6E/7 band behavior, MLO realities.
- Practical testing with `netsh`, `ping`, and system monitors.

---

## References
- STL Tech – Understanding the Fundamentals of Modern Network Infrastructure: https://stl.tech/blog/understanding-the-fundamentals-of-modern-network-infrastructure/

---

## License
MIT
