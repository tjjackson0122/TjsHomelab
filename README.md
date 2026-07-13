# TjsHomelab

This repository documents the architecture and maintenance of a Proxmox VE-based homelab. The environment serves as a sandbox for testing cybersecurity stacks, network segmentation, and service self-hosting.

**Infrastructure Architecture**
* **Primary Host**: Dell Latitude 7390 running Proxmox VE.

* **Network Topology:** Managed via TP-Link TL-SG108E switch (L2-only); VLAN segmentation in progress to establish security zones (Management, Servers, Clients).

* **Storage:** Tiered external storage array (USB 3.0/SATA) managed for media hosting, backups, and security log indexing.

**Security & Monitoring**
* **Observability:** Wazuh SIEM implementation with automated Slack alerting for critical-level security events.

* **Traffic Control:** Inter-VLAN routing via Netgear R8000 (FreshTomato, router-on-a-stick), supplemented by DNS-level filtering via Pi-hole. OPNsense deployment deprioritized — the R8000 fulfills the routing role without requiring a second Proxmox node.
  
Visual representation of the network provided in **Homelab - June 2026.drawio**

**A Note on AI-Assisted Development:** Portions of this project's research, troubleshooting, and documentation were developed with the assistance of various AI tools. AI was used to accelerate research, troubleshoot configuration issues, and help draft/organize documentation — all hands-on implementation, testing, and verification were performed independently.
