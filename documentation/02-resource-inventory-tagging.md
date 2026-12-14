# 02 - Azure Resource Inventory and Tagging



## 1. Objective



The objective of this module was to create an inventory of Azure resources, identify resources with missing tags, and apply a consistent tagging structure.



Resource tagging helps IT and Cloud teams organize resources, identify ownership, track environments, and support cost management.



## 2. Resource Inventory



Azure CLI was used to retrieve resource information from the subscription.



The inventory included:

\- Resource name

\- Resource type

\- Resource group

\- Azure region

\- Resource tags



### Command: List Azure Resources



```powershell

az resource list --query "\[].{Name:name, Type:type, ResourceGroup:resourceGroup, Location:location}" -o table

```



\*\*What this command does:\*\*

\- `az resource list` retrieves Azure resources.

\- `--query` selects the required fields.

\- `-o table` displays the result in a readable table.



## 3. Identifying Missing Tags



Resources were reviewed to identify those with null or empty tags.



The following command was used:



```powershell

az resource list --query "\[?tags==null || tags==`{}`].{Name:name, Type:type, ResourceGroup:resourceGroup}" -o table

```



This helped identify resources that needed tagging.



## 4. Tagging Strategy



A standard tagging structure was used across the project.



| Tag | Value | Purpose |

|---|---|---|

| Department | IT | Identifies the responsible department |

| Environment | Infra | Identifies the environment |

| Project | CloudGovernance | Identifies the project |

| Owner | CloudTeam | Identifies resource ownership |

| CostCenter | CC8000 | Supports cost allocation |



## 5. Resources Updated



The following resources were identified and tagged:



\- M1-ip

\- M1LoadBalancing-publicip

\- M1LoadBalancing

\- Virtual machine OS disk

\- NetworkWatcher\_northcentralus

\- RecommendedAlertRules-AG-1



Tags were applied using Azure Portal and Azure CLI as appropriate.



## 6. Verification



After applying tags, the resource information was reviewed again to confirm the changes.



Example command:



```powershell

az resource show --resource-group M1\_group --name M1-ip --resource-type Microsoft.Network/publicIPAddresses --query tags -o json

```



This command displays the tags associated with the specified public IP resource.



## 7. Exception Identified



The VM child extension `M1/HealthExtension` was identified as an exception because it did not have tags.



Not every Azure resource type supports tags in the same way. Such exceptions should be documented rather than assuming all resources can be tagged.



## 8. Business Benefits



Resource tagging provides several operational benefits:



1\. Better resource organization.

2\. Clearer ownership and accountability.

3\. Easier identification of environments and projects.

4\. Improved cost allocation and reporting.

5\. Better support for governance and compliance.



## 9. Learning Outcomes



Through this module, I learned:



\- How to retrieve Azure resource inventories using Azure CLI.

\- How to use JMESPath queries with `--query`.

\- How to identify resources with missing tags.

\- How to apply and verify Azure resource tags.

\- Why consistent tagging is important for cloud governance.



## 10. Conclusion



The resource inventory and tagging exercise improved the organization of the Azure environment. A consistent tagging structure was applied to eligible resources, while unsupported or exceptional resources were documented for further review.




