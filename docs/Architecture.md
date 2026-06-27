Purpose

This homelab is used for:
- Learning new technologies
- Security monitoring with Wazuh and OpenVAS
- Network segmentation with VLANs
- Self-hosted services

Hardware

- Dell Latitude 7390 (Proxmox)
- Managed Switch
- Router
- Gaming/Management Desktop
- PS5
- Nintendo Switch

Networks:

VLAN 10 - Management
VLAN 20 - Servers
VLAN 30 - Clients

Design Principle

- Management interfaces isolated from client devices
- Default deny between VLAN, unless specified by firewall rules
- Internet access allowed where required
- Centralized monitoring through Wazuh


