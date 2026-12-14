# 01 - Azure Infrastructure Assessment



## 1. Objective



The objective of this assessment was to understand the existing Azure infrastructure, identify deployed resources, review their configurations, and understand how the components communicate.



This assessment was performed as part of the Automated Azure Infrastructure Management & Governance portfolio project.



## 2. Environment Overview



| Item | Details |

|---|---|

| Cloud Platform | Microsoft Azure |

| Main Resource Group | M1\_group |

| Deployment Region | North Central US |

| Operating System | Windows 11 |

| Virtual Machine | M1 |

| Virtual Network | vnet-northcentralus-1 |

| Subnet | snet-northcentralus-1 |

| Network Security Group | M1-nsg |

| Load Balancer | M1LoadBalancing |

| Management Tool | Azure CLI |



## 3. Resources Assessed



The following resources were reviewed using Azure Portal and Azure CLI:



\- Virtual Machine (VM)

\- Virtual Network (VNet)

\- Subnet

\- Network Interface (NIC)

\- Network Security Group (NSG)

\- Public IP addresses

\- Azure Load Balancer

\- Load Balancer backend pool

\- Managed OS disk

\- Network Watcher



## 4. Network Configuration



| Component | Configuration |

|---|---|

| Virtual Network | vnet-northcentralus-1 |

| Address Space | 172.16.0.0/16 |

| Subnet | snet-northcentralus-1 |

| Subnet Address Range | 172.16.0.0/24 |

| Network Security Group | M1-nsg |

| VM Private IP | Assigned dynamically |



The VNet provides private network connectivity for the deployed resources. The subnet provides a smaller network segment for the virtual machine.



## 5. Virtual Machine Assessment



The virtual machine named M1 was reviewed.



The assessment included:



\- VM power state

\- Operating system and VM size

\- Private and public IP configuration

\- Network interface association

\- OS disk configuration

\- Network security rules



The VM was used to understand Azure virtual machine administration and its relationship with networking resources.



## 6. Network Security Assessment



The Network Security Group named M1-nsg was reviewed.



The RDP rule was initially configured with a broad source range. It was subsequently restricted to a specific source IP address (/32).



This reduced unnecessary exposure of remote desktop access.



\*\*Security lesson:\*\* Remote administration ports should not be exposed to all internet addresses. Access should be restricted to trusted source addresses wherever possible.



## 7. Load Balancer Assessment



An Azure Load Balancer named M1LoadBalancing was reviewed.



The configuration included:



\- Frontend IP configuration

\- Backend address pool

\- Health probe

\- Load-balancing rule

\- Backend network interface association



The backend health probe was unhealthy because the Windows VM did not have a service listening on the configured TCP port 80.



The Load Balancer was retained as a learning resource, and this limitation was documented rather than treating the configuration as production-ready.



## 8. Naming Standard Observation



The existing Azure environment contained legacy resource names that did not consistently follow the proposed naming standard.



The proposed naming convention uses resource type, environment, region, and sequence information where appropriate.



Existing resources were documented rather than renamed without checking dependencies.



## 9. Key Findings



1\. The environment contains compute, networking, storage, and load-balancing resources.

2\. Azure resources are connected through a virtual network and subnet.

3\. NSG rules control inbound and outbound network access.

4\. RDP access was restricted to a specific source IP.

5\. The Load Balancer health probe was unhealthy because no service was listening on the configured backend port.

6\. Some existing resource names do not follow the proposed naming convention.



## 10. Learning Outcomes



Through this assessment, I learned:



\- How Azure VMs connect to VNets and subnets.

\- How NICs and IP configurations work.

\- How NSGs control network traffic.

\- How Azure Load Balancers use backend pools and health probes.

\- How to inspect Azure resources using Azure CLI.

\- Why resource naming standards and infrastructure documentation matter.



## 11. Conclusion



The infrastructure assessment established a baseline understanding of the Azure environment. The findings were used as input for the subsequent resource tagging, Azure Policy, monitoring, cost management, and security assessment activities.




