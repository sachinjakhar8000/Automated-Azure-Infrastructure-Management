# Azure CLI Command Reference



## 1. Introduction



This document contains frequently used Azure CLI commands practiced during the Automated Azure Infrastructure Management & Governance project.



Azure CLI helps administrators manage Azure resources through commands instead of performing every operation manually in the Azure Portal.



## 2. Login and Subscription Management



### Login to Azure



```powershell

az login

```



Authenticates the user with Azure.



### Check Current Account



```powershell

az account show -o table

```



Displays the currently selected subscription and account information. Do not publish account or subscription identifiers.



### List Subscriptions



```powershell

az account list -o table

```



Displays subscriptions available to the signed-in account.



## 3. Resource Group Management



### List Resource Groups



```powershell

az group list -o table

```



### Show Resource Group



```powershell

az group show --name M1\_group -o json

```



Displays resource group configuration.



## 4. Resource Inventory



### List All Resources



```powershell

az resource list -o table

```



### List Selected Resource Details



```powershell

az resource list --query "\[].{Name:name, Type:type, ResourceGroup:resourceGroup, Location:location}" -o table

```



### Find Resources Without Tags



```powershell

az resource list --query "\[?tags==null || tags==`{}`].{Name:name, Type:type, ResourceGroup:resourceGroup}" -o table

```



This uses a JMESPath query to filter resources with null or empty tags.



## 5. Virtual Machine Management



### List Virtual Machines



```powershell

az vm list -o table

```



### Show VM Details



```powershell

az vm show --resource-group M1\_group --name M1 -o json

```



### Check VM Power State



```powershell

az vm get-instance-view --resource-group M1\_group --name M1 --query "instanceView.statuses\[].displayStatus" -o table

```



### Start VM



```powershell

az vm start --resource-group M1\_group --name M1

```



### Stop VM



```powershell

az vm stop --resource-group M1\_group --name M1

```



## 6. Network Management



### List Virtual Networks



```powershell

az network vnet list -o table

```



### List Network Security Groups



```powershell

az network nsg list -o table

```



### List NSG Rules



```powershell

az network nsg rule list --resource-group M1\_group --nsg-name M1-nsg -o table

```



### List Load Balancers



```powershell

az network lb list --resource-group M1\_group -o table

```



### Check Load Balancer Backend Health



```powershell

az network lb show --resource-group M1\_group --name M1LoadBalancing -o json

```



Review backend pool, probe, and rule configuration. Use the appropriate backend-health command supported by the installed Azure CLI version when checking probe health.



## 7. Resource Tagging



### Show Resource Tags



```powershell

az resource show --resource-group M1\_group --name M1-ip --resource-type Microsoft.Network/publicIPAddresses --query tags -o json

```



### Update Resource Tags



```powershell

az tag update --resource-id "<RESOURCE\_ID>" --operation Merge --tags Environment=Infra Department=IT Owner=CloudTeam Project=CloudGovernance CostCenter=CC8000

```



Replace the placeholder with the actual resource ID. Do not publish subscription IDs or sensitive resource identifiers.



## 8. Azure Policy



### List Policy Definitions



```powershell

az policy definition list -o table

```



### List Policy Assignments



```powershell

az policy assignment list --resource-group M1\_group -o table

```



### Trigger Policy Compliance Scan



```powershell

az policy state trigger-scan --resource-group M1\_group

```



### List Policy States



```powershell

az policy state list --resource-group M1\_group -o table

```



## 9. Monitoring and Alerts



### List Metric Alert Rules



```powershell

az monitor metrics alert list --resource-group M1\_group -o table

```



### List Action Groups



```powershell

az monitor action-group list --resource-group M1\_group -o table

```



### Show Action Group



```powershell

az monitor action-group show --resource-group M1\_group --name RecommendedAlertRules-AG-1 -o json

```



## 10. Cost Management



### List Budgets



```powershell

az consumption budget list --resource-group M1\_group -o table

```



Note: Availability of consumption commands can depend on subscription permissions, billing scope, and CLI support.



## 11. Security Assessment



### List Security Assessments



```powershell

az security assessment list -o table

```



### List Security Pricing Plans



```powershell

az security pricing list --query "value\[].{Plan:name,Tier:pricingTier}" -o table

```



### List Security Contacts



```powershell

az security contact list -o json

```



## 12. Useful PowerShell Commands



### Display Current Directory



```powershell

Get-Location

```



### List Files



```powershell

Get-ChildItem

```



### Read a File



```powershell

Get-Content .\\README.md

```



### Validate JSON



```powershell

Get-Content .\\policies\\environment-audit.json -Raw | ConvertFrom-Json

```



## 13. Important Learning Points



\- Azure CLI commands generally follow the structure `az <service> <resource> <operation>`.

\- `--resource-group` specifies the resource group scope.

\- `--query` filters or formats returned data using JMESPath.

\- `-o table` provides readable tabular output.

\- `-o json` provides structured output.

\- PowerShell can combine Azure CLI commands with file and automation operations.



## 14. Conclusion



This command reference records the Azure CLI operations practiced during the project. These commands provide a foundation for day-to-day Azure administration, governance, monitoring, and security assessment.




