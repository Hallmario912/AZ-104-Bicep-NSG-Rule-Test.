![Azure Bicep NSG Rule Testing](Azure-Bicep-NSG-Rule-Testing.jpg)

# Azure NSG Troubleshooting & Network Watcher Diagnostics

I deployed a virtual network and subnet-level network security group (NSG) in East US with Azure Bicep. Azure Network Watcher first reported **Deny** for inbound TCP port 80. After I deployed an exception for one internal source IP and one destination IP, the same diagnostic reported **Allow**.

## Lab setup

| Component | Lab value |
| --- | --- |
| Resource group | `rg-az104-bicep-network` |
| Virtual network | `vnet-az104-lab` |
| Subnet and NSG | `snet-web` (`10.10.1.0/24`) and `nsg-az104-web` |
| Test VM and NIC | Ubuntu 22.04 on `Standard_D2as_v4` with `nic-az104-web-test` |
| Diagnostic traffic | Inbound TCP from `10.10.1.10` to `10.10.1.4:80` |

Bicep managed the VNet, subnet, and NSG. I created the test VM and NIC separately with Azure CLI.

```mermaid
flowchart LR
    Source["Test source 10.10.1.10"] -->|Inbound TCP 80| NSG["Subnet NSG"]
    NSG --> VM["Ubuntu VM 10.10.1.4"]
```

## Change and validation

1. **Deployed the baseline.** The custom rule `deny-http-test` denied inbound TCP port 80 from the `VirtualNetwork` service tag to `10.10.1.0/24` at priority 100.
2. **Verified Deny in Network Watcher.** The diagnostic matched `UserRule_deny-http-test` and returned `Deny`.
3. **Previewed and deployed the fix.** In `main.bicep`, I moved the deny rule to priority 110 and added `allow-http-test-source` at priority 100. The new rule allowed only `10.10.1.10` to reach `10.10.1.4` on TCP port 80. The Azure CLI what-if preview showed the NSG rule changes and no change to the VNet. The incremental deployment returned `Succeeded`.
4. **Verified Allow in Network Watcher.** I reran the same diagnostic against the same NIC. The output showed `UserRule_allow-http-test-source` and `securityRuleAccessResult: Allow`.

Azure evaluates the lower priority number first. The exception matches the test traffic at priority 100, and the rule at 110 continues to deny other traffic that matches its criteria. Network Watcher evaluated the NSG configuration for the specified traffic. A live HTTP request would be a separate test.

## Commands used

Run the deployment commands from the folder containing `main.bicep` with the lab subscription selected and resource group already created.

```powershell
az deployment group what-if --resource-group rg-az104-bicep-network --template-file .\main.bicep

az deployment group create --resource-group rg-az104-bicep-network --name network-http-allow-test --mode Incremental --template-file .\main.bicep --query properties.provisioningState --output tsv
```

With the test NIC attached to the VM, use the same diagnostic before and after the NSG change.

```powershell
az network watcher run-configuration-diagnostic --resource-group rg-az104-bicep-network --resource nic-az104-web-test --resource-type networkInterfaces --direction Inbound --protocol TCP --source 10.10.1.10 --destination 10.10.1.4 --port 80 --output json
```

## Troubleshooting

- **VM capacity and quota.** East US rejected `Standard_B1s` with `SkuNotAvailable`. A second attempt hit `QuotaExceeded` because the Basv2 family had zero vCPU quota. I compared the East US SKU list with the subscription’s quota table and successfully deployed `Standard_D2as_v4`.
- **NIC association.** Network Watcher returned `NetworkInterfaceNotAssociatedToVm` while the NIC was unattached. The diagnostic worked after the VM deployed with that NIC.

## Evidence

| File | What it shows |
| --- | --- |
| `main.bicep` | VNet, subnet, and final NSG rules |
| `screenshots/01-deny.png` | Before the change, `Deny` matched `UserRule_deny-http-test` |
| `screenshots/02-allow.png` | After the change, `Allow` matched `UserRule_allow-http-test-source` |
