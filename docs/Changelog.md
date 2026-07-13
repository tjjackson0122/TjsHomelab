# 2026-07-13
### Added
- Deployed Netgear R8000 (Broadcom BCM4709A0) flashed with FreshTomato (K26ARM7/SDK7, r2022.3+) to serve as router-on-a-stick for inter-VLAN routing, since the TP-Link SG108E is L2-only.
- Enabled CTF (Cut-Through Forwarding)/HW acceleration to restore throughput lost to software-based routing (400Mbps → 540-560Mbps average, vs. 500Mbps ISP router baseline).
- Configured static LAN IP outside household DHCP pool, disabled DHCP server on default bridge to avoid conflict with ISP router.
- Configured WPA2/WPA3 (AES) on all SSIDs, WPS disabled, NTP client/server enabled (Eastern Time, auto-DST).

### Changed
- Abandoned OPNsense-on-second-node plan for inter-VLAN routing; R8000 running FreshTomato now fills this role, removing the dependency on a second Proxmox node.

# 2026-06-27
### Changed
- Deprecated Nextcloud deployment in favor of native SMB/Samba Share.
- Transitioned storage access from web-based cloud interface to direct network share to reduce latency and improve responsiveness

# 2026-06-27
### Added
~~Installed NextCloud on a VM, with the USB-640GB drive as the main drive for cloud storage.~~

# 2026-06-27
### Added
- Setup zstd daily backups, keeping two daily backups for redundancy. The backups will keep snapshots of all LXC containers and virtual machines.
  
### Removed
- Removed HOMELAB DOC.pdf, in favor of HOMELAB DOC.md to keep the file editable, while keeping formatting.
  

## 2026-06-25
### Added
- Project Structure: Initialized Git repository with directory structure
- Documentation: Added technical documentation covering system architecture
- Visualization: Added network topology diagram
- Infrastructure: Documented Proxmox VE virtualization setup and future VLAN configurations
- Security: Implemented Wazuh SIEM for proactive monitoring and automated alerts
