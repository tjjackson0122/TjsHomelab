# Homelab Documentation

## Summary
A virtualized environment utilizing Proxmox VE to manage network security, self-hosted services, and tiered storage architectures.

## Infrastructure
*   **Host Hardware**: Dell Latitude 7390 (`proxmox-node-a`)
*   **Management Console**: Custom-built desktop (`TjsPC`)
*   **Networking**: TP-LINK TL-SG108E managed switch, utilizing VLAN segmentation.
*   **Routing**: Netgear R8000 (FreshTomato) as router-on-a-stick, providing inter-VLAN routing off the L2-only SG108E and serving as a secondary AP.

## Storage Architecture

| Drive | Description | Capacity | Purpose |
| :--- | :--- | :--- | :--- |
| USB-512GB | 512 GB HDD via USB 3.0 SATA adapter | 512GB | Productivity and Security (Wazuh SIEM, OpenVAS) |
| USB-640GB | 640 GB HDD via USB 3.0 SATA adapter | 640GB | Personal Media Library |
| USB-500GB | 500 GB HDD via USB 3.0 SATA adapter | 500GB | Backups (zstd, Uptime Kuma, recovery images) |

## Service Stack
*   **Security and Monitoring**: Wazuh SIEM
*   **Network Services**: Pi-hole (DNS-level ad-blocking)
*   **Self-Hosted Applications**: Jellyfin (media streaming)

## Network Configuration and Security
*   **VLAN Strategy**: Implementing network segmentation via VLANs to enforce a Principle of Least Privilege, containing potential threats within specific VLANs.
*   **Security Methodology**: 
    *   All changes documented in `docs/CHANGELOG.md`.
    *   Credentials stored in a private, encrypted password manager.
    *   Wazuh SIEM configured for critical Slack alerting for real-time mobile notifications.
    *   Lifecycle management and hardening performed through iterative research and manual configuration.

## Backup Setup and Schedule
Proxmox VE performs ZSTD snapshots of all containers and VMs daily at 21:00. The system retains 2 daily backups, stored on the **USB-500GB** drive.

## Tools and Skills
*   **Virtualization**: Proxmox VE
*   **OS**: Debian Linux
*   **Networking**: VLANs, DNS, DHCP
*   **Security**: Wazuh SIEM, Vulnerability Scanning
*   **Storage**: Samba, Backup Management

## Next Steps
- [x] Deploy router for inter-VLAN routing (Netgear R8000 running FreshTomato, replacing planned OPNsense deployment — see docs/CHANGELOG.md 2026-07-13)
- [ ] Integrate Kali Linux VM for security experimentation
- [ ] Reconfigure and enable VLANs
- [ ] Install Uptime Kuma on an LXC container
- [ ] Configure custom domains using Nginx Proxy Manager
- [x] Automate zstd backup jobs on USB-500GB
