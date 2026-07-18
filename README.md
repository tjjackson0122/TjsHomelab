# TjsHomelab

This repository documents the architecture and maintenance of a Proxmox VE-based homelab. The environment serves as a sandbox for testing cybersecurity stacks, network segmentation, and service self-hosting.

**Infrastructure Architecture**
* **Primary Host**: Dell Latitude 7390 running Proxmox VE.

* **Network Topology:** Managed via TP-Link TL-SG108E switch (L2-only); VLAN segmentation is in two separate VLANs, separating client and management devices.

* **Storage:** Tiered external storage array (USB 3.0/SATA) managed for media hosting, backups, and security log indexing.

**Security & Monitoring**
* **Observability:** Wazuh SIEM implementation with automated Slack alerting for critical-level security events.

* **Traffic Control:** VLAN segmentation via TL-SG108E,  supplemented by DNS-level filtering via Pi-hole. 
  
Visual representation of the network provided in **Homelab - June 2026.drawio**

**Note**: AI is no longer used within the configuration process of the homelab on and after July 15th, 2026. Configuration relies on existing documentation and web research.
