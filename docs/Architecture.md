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

TL-SG108E:
VLAN 10 - Management (Port 2 and 3, future proxmox nodes will be in ports 4 and 5)
VLAN 20 - Clients (Port 7 and 8)

FT-Router (Netgear R8000):

WAN - Connected to ISP router
LAN1 - Connected to Switch port 1

VLAN Switch Ports:

Port 1: Router Uplink
Port 2: Gaming Desktop (TjsPC)
Port 3: Dell Latitude 7390
Port 7: Nintendo Switch
Port 8: PS5


Design Principle

- Management interfaces isolated from client devices
- Default deny between VLAN, unless specified by firewall rules
- Internet access allowed where required
- Centralized monitoring through Wazuh


