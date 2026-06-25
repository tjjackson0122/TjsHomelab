# TjsHomelab

> **Overview**
> This repository documents the architecture and maintenance of a Proxmox VE-based homelab. The environment serves as a sandbox for testing cybersecurity stacks, network segmentation, and service self-hosting.
> 
> **Infrastructure Architecture**
> * **Primary Host**: Dell Latitude 7390 running Proxmox VE.
> 
> 
> * **Network Topology:** Managed via TP-Link TL-SG108E switch, utilizing VLANs to enforce security zones (Management, Servers, Clients).
> 
> 
> * **Storage:** Tiered external storage array (USB 3.0/SATA) managed for media hosting, backups, and security log indexing.
> 
> 
> 
> 
> **Security & Monitoring**
> * **Observability:** Wazuh SIEM implementation with automated Slack alerting for critical-level security events.
> 
> 
> * **Traffic Control:** Planned deployment of OPNsense for firewall/routing, supplemented by DNS-level filtering via Pi-hole.
> 
> 
> *Visual representation of the network provided in **Homelab - June 2026.drawio**
