# 03 - Azure Policy and Compliance



## 1. Objective



The objective of this module was to implement Azure Policy to audit resource tags and evaluate whether Azure resources follow the required governance standards.



Azure Policy helps organizations enforce or audit standards across their cloud environments.



## 2. Business Scenario



In the simulated M1xchange environment, resources should follow a consistent tagging standard.



The required environment tag for this policy was:



| Tag | Required Value |

|---|---|

| Environment | Infra |



Resources that did not have this tag or had a different value were identified for review.



## 3. Custom Policy Definition



A custom Azure Policy definition was created.



| Property | Value |

|---|---|

| Policy Name | M1-Require-Environment-Infra |

| Display Name | M1 - Audit Environment Tag |

| Mode | Indexed |

| Effect | Audit |



### Policy JSON



The policy checks whether the Environment tag is not equal to `Infra`.



```json

{

&#x20; "if": {

&#x20;   "not": {

&#x20;     "field": "tags\['Environment']",

&#x20;     "equals": "Infra"

&#x20;   }

&#x20; },

&#x20; "then": {

&#x20;   "effect": "Audit"

&#x20; }

}

```



## 4. Policy Assignment



The custom policy was assigned to the resource group:



`M1\_group`



Assignment name:



`M1-Environment-Audit`



The assignment makes the policy applicable to resources within the selected scope.



## 5. Compliance Scan



After assigning the policy, a compliance scan was triggered using Azure CLI.



```powershell

az policy state trigger-scan --resource-group M1\_group

```



This command requests an evaluation of policy compliance for the specified resource group.



## 6. Compliance Results



The assessment identified compliant and non-compliant resources.



### Compliant resources



Examples included:



\- Virtual Network

\- Public IP resources

\- Network Security Group

\- Network Interface

\- Load Balancer

\- Action Group

\- Virtual Machine

\- OS Disk



### Non-compliant resources



The results also included:



\- Seven metric alert rules

\- VM child extension `M1/HealthExtension`



These findings were recorded for further review.



## 7. Important Observation



The custom Environment tag policy and built-in Microsoft Defender for Cloud recommendations are different assessment mechanisms.



A resource can be compliant with the custom tag policy and still have unrelated security recommendations.



These results should be reviewed separately.



## 8. Why Audit Instead of Deny?



The policy used the `Audit` effect.



Audit identifies resources that do not meet the requirement without blocking resource creation or updates.



This is useful when assessing an existing environment before introducing stricter enforcement.



## 9. Learning Outcomes



Through this module, I learned:



\- What Azure Policy is and why organizations use it.

\- How to create a custom policy definition.

\- How policy conditions and effects work.

\- How to assign a policy to a resource group.

\- How to trigger a compliance scan.

\- How to interpret compliant and non-compliant results.

\- Why governance findings need to be reviewed separately from security findings.



## 10. Conclusion



The custom Azure Policy established an auditable Environment tagging requirement for the project resource group.



The compliance scan provided visibility into resources that met the requirement and resources requiring further investigation. The policy was implemented with the Audit effect to support governance assessment without blocking existing operations.




