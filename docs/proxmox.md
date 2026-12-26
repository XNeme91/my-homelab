# Proxmox VE

## Overview

Proxmox VE is the bare-metal hypervisor used to manage virtual machines and containers.

## Installation

- Installed directly on the HP EliteDesk 800 G4 Mini.
- Hostname: `pve`
- Domain: `home.arpa`
- FQDN: `pve.home.arpa`
- IP address: `192.168.1.157`

## Storage

| Storage | Purpose |
|---|---|
| local | ISO images, templates, backups |
| local-lvm | VM and container virtual disks |

## Networking

- Bridge: `vmbr0`
- Network: Existing home LAN
- IP assignment: DHCP reservation on Verizon gateway

## Notes

Record configuration changes, updates, and troubleshooting steps here.