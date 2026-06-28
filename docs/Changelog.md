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
