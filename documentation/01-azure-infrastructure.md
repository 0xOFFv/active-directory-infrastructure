# Phase 01 — Azure Infrastructure

[Return to project overview](../README.md)

**Status:** Implemented and RDP access validated  
**Environment:** Microsoft Azure | UK West  
**Implementation date:** 19–21 December 2026

## 1. Objective

Deploy the cloud infrastructure required for an Active Directory Domain Services (AD DS) lab. This phase establishes a Windows Server virtual machine, private networking, static IP allocation and restricted remote administrative access. AD DS installation and domain controller promotion are reserved for the next phase.

## 2. Infrastructure architecture

![Azure infrastructure architecture](../diagrams/01-azure-infrastructure.svg)

The administrator connects to DC01 using Remote Desktop Protocol (RDP). The public IP is associated with the VM's network interface, and a network security group (NSG) filters inbound traffic. The VM is connected to a private subnet within an Azure virtual network.

## 3. Configuration summary

| Component | Configuration |
|---|---|
| Resource group | `az-lab-vnet` |
| Resource group location | UK South |
| Resource deployment region | UK West |
| Virtual machine | `DC01` |
| Operating system | Windows Server (edition/version not recorded in evidence) |
| VM size | Standard D2alds v7 |
| Compute | 2 vCPUs, 4 GiB RAM |
| Virtual network | `vnet-ukwest-1` |
| Subnet | `snet-ukwest-1` |
| Subnet CIDR | `172.16.0.0/24` |
| Network interface | `dc01379` |
| Private IPv4 address | `172.16.0.4` (static) |
| Public IP resource | `DC01-ip` (static; address withheld) |
| Network security group | `DC01-nsg` |
| Inbound RDP rule | `allow-rdp-myip` |
| RDP protocol / port | TCP / 3389 |

## 4. Implementation

### 4.1 Resource group

The `az-lab-vnet` resource group was used to organise the lab resources. Its overview shows six deployed resources and two successful deployments. The resource group metadata location is UK South, while the workload resources are deployed in UK West.

![Resource group and deployed resources](../screenshots/01-azure-infrastructure/01-resource-group.png)

*Figure 1 — Azure resource group containing the VM, public IP, NSG, network interface, OS disk and virtual network.*

### 4.2 Virtual network and subnet

The virtual network `vnet-ukwest-1` contains the subnet `snet-ukwest-1` with an IPv4 prefix of `172.16.0.0/24`. This provides the private network foundation for the server and future lab machines.

![Virtual network subnet configuration](../screenshots/01-azure-infrastructure/02-virtual-network-interface.png)

*Figure 2 — Virtual network and configured subnet.*

### 4.3 Virtual machine deployment

The Windows Server VM `DC01` was deployed in UK West using the Standard D2alds v7 size. It will serve as the domain controller in the next phase. The overview screenshot records the VM in a stopped (deallocated) state at the time of capture.

![DC01 virtual machine overview](../screenshots/01-azure-infrastructure/03-domain-controller-vm.png)

*Figure 3 — DC01 deployment, compute specifications and network association.*

### 4.4 Network interface and static IP allocation

The network interface `dc01379` connects DC01 to the virtual network and subnet. The interface has an associated NSG and static public and private IPv4 allocations.

![Network interface overview](../screenshots/01-azure-infrastructure/04-static-private-ip.png)

*Figure 4 — Network interface, subnet association and IP allocation properties.*

The private IPv4 address was configured as `172.16.0.4` using the Azure network interface IP configuration. A stable private address is important for the future domain controller and DNS service because clients need a consistent address for directory-related services.

![Static private IP configuration](../screenshots/01-azure-infrastructure/05-network-security-group.png)

*Figure 5 — Static private IPv4 allocation in Azure.*

### 4.5 Network security group

The `DC01-nsg` network security group is associated with the VM's network interface. An inbound rule named `allow-rdp-myip` permits remote administration from a specified source IP rather than allowing unrestricted internet access.

| Rule property | Value |
|---|---|
| Direction | Inbound |
| Priority | 100 |
| Source | Specified IP address (withheld) |
| Source ports | Any (`*`) |
| Destination | Any |
| Destination port | 3389 |
| Protocol | TCP |
| Action | Allow |

![Network security group RDP rule](../screenshots/01-azure-infrastructure/06-rdp-connection.png)

*Figure 6 — Inbound RDP rule configuration.*

Direct public RDP is used only for this learning environment. Production deployments should use an appropriate private access method or managed bastion service and additional access controls.

### 4.6 Remote desktop connectivity

Native RDP was used to connect to DC01 from a Windows workstation. Azure's connectivity check reported that TCP port 3389 was accessible from the source IP. A successful remote desktop session was established, and Windows Server Manager was opened.

![Successful remote desktop connection](../screenshots/01-azure-infrastructure/07-virtual-network.png)

*Figure 7 — Azure connectivity check and active Windows Server remote session.*

## 5. Validation results

| Validation | Result |
|---|---|
| Resource group and associated resources deployed | Passed |
| Virtual network and subnet present | Passed |
| DC01 virtual machine deployed | Passed |
| Static private IPv4 allocation visible in Azure | Passed |
| Restricted-source RDP rule configured | Passed |
| Azure TCP 3389 accessibility check | Passed |
| Remote desktop session established | Passed |

Validation is based on the captured Azure portal and Windows Server screenshots. Domain services, DNS operation and domain authentication have not yet been validated.

## 6. Skills demonstrated

- Azure resource and virtual machine provisioning
- Virtual network and subnet configuration
- Network interface and static IP management
- Network security group administration
- Remote Windows Server administration
- Technical evidence collection and infrastructure documentation

## 7. Cost management

DC01 was deallocated during periods of inactivity, as shown in the VM overview. Deallocation stops VM compute billing, but associated resources such as managed disks and public IP addresses may continue to incur charges.

## 8. Outcome and next phase

The Azure infrastructure is deployed and remote administrative access is functional. The environment is ready for Phase 02: installation of Active Directory Domain Services and promotion of DC01 to a domain controller.

## Reference

This project is an independent practical implementation inspired by [Jake's Tech Labs — SysAdmin learning track](https://jakestechlabs.com/labs?track=sysadmin). The configurations, screenshots and validation evidence reflect the author's own lab environment.

---

###### Made by Szilárd | 0xOFFv
