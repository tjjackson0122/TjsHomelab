# 2026-12-15
## Fixed
- Automatic backups had job errors due to one of the network bridges not existing for one of the previous VMs setup (either deprecated Wazuh-SIEM or OPN-sense firewall), so I set up a different backup job to only backup currently running services (currently only Pi-hole).

## Changed
- Setup automatic updates to run every day at 2:00AM via unattended-upgrades package, and send emails on job completion.

# 2026-12-10
## Changed
- Changed the README, Architecture, and HOMELAB DOC docs, which used outdated information. VLANs couldn't be used on the TL switch due to it being an L2 switch and lacking inter-vlan routing, so I'll still have to find a different solution.
- Wazuh SIEM went offline about 6 months ago, I'll have to find out why, possibly due to the previous FT router going offline.
- Netgear R8000 router is offline, due to main Verizon ISP Router being faster in edge cases, including download speeds and latency.
- Currently, the only services online is the Pi-hole LXC container, and the Samba share with my management/personal desktop PC.
- AI Usage: I'm attempting to continue to not rely on AI for this homelab, including configuration of deployment of different planned services (see HOMELAB DOC.md). I'll likely rely on online tutorials and articles, including existing instructions and documentation for different services.
  

# 2026-07-18
## Added
- Deployed VLANs on TL-SG108E switch, separating traffic into two VLANs:
  VLAN 10 - Management (Port 2 and 3, future proxmox nodes will be in ports 4 and 5)
  VLAN 20 - Clients (Port 7 and 8)
  (Port 1 is tagged on both VLANs for internet access)

## Changed
- Originally planned to setup the FreshTomato router for inter-vlan rules, but I cannot setup VLANs on the FreshTomato page since the VLANs only apply to physical ports on the FreshTomato router, not on the switch. I can't configure inter-vlan rules on the switch, since it's only Layer 2. An alternate solution may be found later on, but for now, the task wil be striked out until I find a better solution, or until I need inter-vlan rules for something specific.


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
