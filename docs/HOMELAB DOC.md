# Homelab Documentation

## Summary
A virtualized environment utilizing Proxmox VE to manage self-hosted services.

## Infrastructure
*   **Host Hardware**: Dell Latitude 7390 (`proxmox-node-a`)
*   **Management Console**: Custom-built desktop (`TjsPC`)
*   **Networking**: TP-LINK TL-SG108E managed switch.

## Planned Storage Architecture

| Drive | Description | Capacity | Purpose |
| :--- | :--- | :--- | :--- |
| USB-512GB | 512 GB HDD via USB 3.0 SATA adapter | 512GB | Unused, planned for Productivity and Security use |
| USB-640GB | 640 GB HDD via USB 3.0 SATA adapter | 640GB | Personal Media Library |
| USB-500GB | 500 GB HDD via USB 3.0 SATA adapter | 500GB | Backups (zstd, recovery images) |

## Service Stack
*   **Network Services**: Pi-hole (DNS-level ad-blocking)

## Network Configuration and Security
*   **Security Methodology**: 
    *   All changes documented in `docs/CHANGELOG.md`.
    *   Credentials stored in a private, encrypted password manager.

## Backup Setup and Schedule
Proxmox VE performs ZSTD snapshots of all containers and VMs daily at 21:00. The system retains 2 daily backups, stored on the **USB-500GB** drive.

## Tools
*   **Virtualization**: Proxmox VE
*   **OS**: Debian Linux Basics
*   **Networking**: DNS and Networking Basics
*   **Security**: N/A
*   **Storage**: Samba, Backup Management

## Next Steps
- [x] Configure Productivity and Security drive to use Wazuh SIEM
- [ ] Integrate Kali Linux VM for security experimentation
- [x] Reconfigure and enable VLANs
- [ ] Install Uptime Kuma on an LXC container
- [ ] Configure custom domains using Nginx Proxy Manager
- [x] Automate zstd backup jobs on USB-500GB
