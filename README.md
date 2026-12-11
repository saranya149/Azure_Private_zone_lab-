# Azure Private DNS Zone Lab

## Overview

This project demonstrates how to create an Azure Private DNS Zone and link it to a Virtual Network (VNet), so that virtual machines in the same network can reach each other by name instead of by IP address. Records in a private zone are visible only to resources inside the linked VNet, which keeps internal names out of public DNS. With auto-registration enabled, Azure creates and updates a DNS record for each VM as it is added, rebuilt, or given a new IP.

## Objective

- Create a resource group, a Virtual Network, and a subnet
- Deploy a public VM (jump host) and a private VM with no public IP
- Create a Private DNS Zone and link it to the VNet with auto-registration enabled
- Verify that VMs resolve each other by name using `nslookup` and `host`
- Confirm that the zone's names do not resolve from outside the VNet

## Use Case

A small team runs an internal web application on Azure. The application server must connect to a backend VM and an internal API. Hard-coding IP addresses in configuration files is fragile, because a rebuilt VM usually receives a new IP and breaks every client that depends on the old one.

| Without a Private DNS Zone | With a Private DNS Zone |
|---|---|
| Config files hard-code `10.0.0.5` | Config files use `saranya-private-vm.saranyatech.com` |
| A rebuilt VM with a new IP breaks clients | Auto-registration updates the record; clients keep working |
| Admins track IPs in spreadsheets or notes | Azure maintains records for registered VMs |
| Internal names can leak through public DNS | Records resolve only inside the linked VNet |

## Architecture / Workflow

```
Internet → Public VM (public IP)
                │
                ▼
     VNet: saranya-vnet (10.0.0.0/16)
     Subnet: saranya-subnet (10.0.0.0/24)
        ├── saranya-public-vm   10.0.0.4
        └── saranya-private-vm  10.0.0.5  (no public IP)
                │
                ▼
     Private DNS Zone: saranyatech.com
     (VNet link with auto-registration enabled)
```

## Advantages

- **Name-based connectivity:** Services use stable names, so IP changes don't break configuration.
- **Automatic record management:** Auto-registration creates and removes VM records as VMs are added or deleted.
- **Private by design:** Records are not published to the internet, which limits information exposure.
- **No DNS servers to run:** Azure operates the service, so there is no BIND or Windows DNS server to patch.
- **Supports Private Endpoints:** Services such as Storage and SQL rely on private zones to resolve to private IPs.

## Disadvantages and Limitations

- **Limited to linked networks:** Only VNets linked to the zone can resolve its names. On-premises clients need a DNS forwarder or Azure DNS Private Resolver.
- **Auto-registration covers VMs only:** Records for application services must be created manually or through automation.
- **Naming conflicts:** A zone named with a public domain such as `saranyatech.com` overrides public DNS for that name inside the linked VNet, which can break access to the public website from within Azure.
- **Service limits:** Each zone has caps on record sets, VNet links, and auto-registered VMs. Check current limits in the Azure documentation.
- **Troubleshooting takes practice:** Resolution depends on the VNet link, the subnet, and the DNS server setting (`168.63.129.16`). A missing link can look like a network failure.

## Cleanup

Delete the resource group to remove every resource in this lab:

```bash
az group delete --name saranya-rg --yes --no-wait
```
