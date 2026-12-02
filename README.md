[![WIFI 201 — Wireless LAN Lab](assets/banner.svg)](assets/banner.svg)

![status](https://img.shields.io/badge/STATUS-CONNECTED-00ffb0?style=for-the-badge&labelColor=010b0e)
![security](https://img.shields.io/badge/SECURITY-WPA2--PSK-ffb703?style=for-the-badge&labelColor=010b0e)
![platform](https://img.shields.io/badge/PLATFORM-Cisco%20Packet%20Tracer-0078d4?style=for-the-badge&labelColor=010b0e)
![devices](https://img.shields.io/badge/DEVICES-4%20CLIENTS-00e5ff?style=for-the-badge&labelColor=010b0e)
![operator](https://img.shields.io/badge/OPERATOR-A--straya-00ffb0?style=for-the-badge&labelColor=010b0e)

### `WRT300N(config)# wireless security mode WPA2-PSK` — small wireless LAN lab

*A small wireless network built in Cisco Packet Tracer: two wireless access points (a dedicated Access Point and a WRT300N wireless router), each serving their own set of wireless clients, bridged together through a switch.*

```
+ [BOOT]    Switch0 ........................................ ONLINE
+ [BOOT]    AccessPoint0 .................................... ONLINE
+ [BOOT]    WRT300N Wireless Router ......................... ONLINE
+ [ASSOC]   TabletPC0, Laptop2 -> AccessPoint0 .............. CONNECTED
+ [ASSOC]   Laptop0, Laptop1 -> WRT300N ...................... CONNECTED
+ [OK]      Security mode: WPA2-PSK, passkey set ............ APPLIED
```

---

## `0x00` — Briefing

This lab ("WIFI 201") builds a small wireless network with **two separate wireless access points** bridged together on the same wired switch — a common setup for extending wireless coverage with more than one AP, or simulating two wireless cells in the same building.

| | |
|---|---|
| **Lab type** | Wireless LAN (Cisco Packet Tracer) |
| **Switch** | `Switch0` — wired backbone connecting both wireless devices |
| **Access Point** | `AccessPoint0` (Access Point-PT) |
| **Wireless Router** | `WRT300N` |
| **Security mode** | WPA2-PSK |
| **Passkey** | `IDOSR2026` |
| **Clients** | Tablet PC0, Laptop0, Laptop1, Laptop2 |

---

## `0x01` — Topology

[![Wireless LAN topology](assets/topology.svg)](assets/topology.svg)

🟢 wireless (dashed) &nbsp;·&nbsp; 🔵 wired backbone &nbsp;·&nbsp; 🟠 access point / router

<details>
<summary>Original Packet Tracer screenshot</summary>

![Packet Tracer topology screenshot](assets/topology-screenshot.jpeg)

</details>

| Device | Connected to | Link type |
|---|---|---|
| Tablet PC0 | AccessPoint0 | Wireless |
| Laptop2 | AccessPoint0 | Wireless |
| AccessPoint0 | Switch0 (Fa0/1) | Wired |
| Switch0 (Fa0/2) | WRT300N (port 0/1) | Wired |
| Laptop0 | WRT300N | Wireless |
| Laptop1 | WRT300N | Wireless |

---

## `0x02` — Build Log

### Access Point0

- [x] Opened `AccessPoint0` → **Config** tab → **Port 1 (Interface)**
- [x] Set SSID to match the wireless lab network name
- [x] Authentication set to **WPA2-PSK**
- [x] Pass Phrase (PSK) set to: `IDOSR2026`
- [x] Connected to `Switch0` on `Fa0/1` via copper straight-through

### WRT300N Wireless Router

- [x] Opened `WRT300N` → **GUI** tab → **Wireless → Basic Wireless Settings**
- [x] SSID configured to match the lab network name
- [x] **Wireless → Wireless Security** → Security Mode set to **WPA2 Personal**
- [x] Pass Phrase set to: `IDOSR2026`
- [x] Internet/LAN port connected to `Switch0` on `Fa0/2`, device port `0/1`

### Wireless Clients

- [x] `Tablet PC0` — Desktop → **PC Wireless** app → entered SSID + passkey `IDOSR2026` → connected to `AccessPoint0`
- [x] `Laptop2` — wireless NIC configured the same way → connected to `AccessPoint0`
- [x] `Laptop0` — wireless NIC configured with SSID + passkey `IDOSR2026` → connected to `WRT300N`
- [x] `Laptop1` — wireless NIC configured the same way → connected to `WRT300N`

### Verification

- [x] Each client shows **Association: Successful** and **IP configured** in its wireless utility
- [x] `ping` tested between a client on `AccessPoint0` and a client on `WRT300N` across `Switch0` — successful
- [x] Dotted lines in Packet Tracer (visible in the topology screenshot) confirm active wireless links on both access points

---

## `0x03` — Security Notes

- **WPA2-PSK** was used rather than open/WEP — WEP is broken and should never be used even in a lab, to build the right habit early.
- The passkey `IDOSR2026` is used identically on both `AccessPoint0` and `WRT300N` so every client can be configured the same way; in a real deployment each AP would typically use its own unique passphrase.
- No MAC filtering or RADIUS/802.1X was configured in this lab — that's a natural follow-up lab (AAA / enterprise WPA2).

---

## `0x04` — Repo Structure

```
wifi-201-lab/
├── README.md
├── assets/
│   ├── banner.svg
│   ├── topology.svg               ← stylized topology diagram
│   └── topology-screenshot.jpeg   ← original Packet Tracer screenshot
└── WIFI-201-26-27.pkt      ← Packet Tracer source file
```

---

📶 Cisco Packet Tracer lab · WPA2-PSK wireless configuration · for learning purposes only
Maintained by **A-straya**
