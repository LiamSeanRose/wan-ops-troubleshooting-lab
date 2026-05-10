# WAN Ops Troubleshooting Lab

A multi-site MPLS L3VPN lab built for hands-on WAN troubleshooting practice.
Mirrors the kind of carrier/CE handoffs encountered in tier-2 WAN ops work,
with deliberate breakage scenarios for pattern recognition.

## Architecture (target end state)

- 3 sites, each with a CE — Site 1 dual-homed for HA failover practice
- Simulated MPLS provider: 3 PEs + 1 P router, OSPF/LDP/MP-BGP VPNv4
- Two VRFs per PE: `CORP` (private L3VPN) and `LIA` (carrier internet breakout)
- Site 1 has dedicated ISP uplink (HQ pattern)
- Sites 2 & 3 use LIA on sub-interface handoff (branch pattern)
- LAGs at PE-CE (Site 2) and CE-LAN (Site 1)
- GRE overlay between Site 1 and Site 2
- Object-tracking failover on Site 1 dual-homed CEs
- Ansible templating for the entire fabric
- `drills/` library of deliberate-breakage scenarios with playbooks

## Phase status

- [x] **Phase 1** — Carrier core underlay (OSPF area 0, LDP, MP-BGP VPNv4 full mesh)
- [ ] **Phase 2** — CORP VRF + Sites 1 and 2 (single-homed, OSPF PE-CE)
- [ ] **Phase 3** — Site 3 + LIA VRF + dedicated ISP for Site 1
- [ ] **Phase 4** — LAGs (PE-CE at Site 2, CE-LAN at Site 1)
- [ ] **Phase 5** — Site 1 dual-homing + object tracking
- [ ] **Phase 6** — GRE overlay (CE1a ↔ CE2)
- [ ] **Phase 7** — Ansible templating
- [ ] **Phase 8** — Troubleshooting drill library

## Lab environment

- Proxmox VE 9.1.7, lab VM `lab-vm-1` (Ubuntu 24.04, 12 GB RAM)
- Containerlab + Arista cEOS 4.36
- Management subnet: `172.40.40.0/24`
- Lab name in topology: `wan-ops` (containers prefixed `clab-wan-ops-*`)

## Phase 1 topology
┌─────┐
    │ PE1 │ Lo0: 10.0.0.1
    └──┬──┘
       │ Et1 ←→ Et1
    ┌──┴──┐
    │  P1 │ Lo0: 10.0.0.4
    └─┬─┬─┘
 Et2 ←┘ └→ Et3
  │       │
┌──┴──┐ ┌──┴──┐
│ PE2 │ │ PE3 │ Lo0: 10.0.0.2 / 10.0.0.3
└─────┘ └─────┘
| Element | Address |
|---------|---------|
| Carrier AS | 65500 (iBGP full mesh) |
| OSPF area | 0 |
| PE-P links | 10.0.12.0/31, 10.0.24.0/31, 10.0.34.0/31 |
| Loopbacks | 10.0.0.1–4/32 |
| Mgmt | 172.40.40.0/24 |

## Deploying

```bash
sudo containerlab deploy -t carrier-core.clab.yml
```

## Related labs

- [home-networking-lab](https://github.com/LiamSeanRose/home-networking-lab) — Proxmox/Terraform, EVPN-VXLAN spine-leaf, NAPALM/pyATS, Zeek/ELK
- [multi-isp-edge-lab](https://github.com/LiamSeanRose/multi-isp-edge-lab) — Multi-ISP enterprise edge with BGP routing policy, observability, automated failover, cost analytics
