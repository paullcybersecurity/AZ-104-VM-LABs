# Azure Infrastructure Labs (097 to 107)


| Lab | Topic | Key idea |
|-----|-------|----------|
| 097 | Create a Windows VM | Private VM on a dedicated subnet |
| 098 | Create a Linux VM and use SSH keys | Key-based login from WSL |
| 099 | Resize a VM | Some resizes require deallocation |
| 100 | Attach, initialize and expand a data disk | Data disk lifecycle |
| 101 | Disk types, snapshots and swapping an OS disk | Disk recovery without rebuilding the VM |
| 102 | Encryption at host | Encrypts the VM host's temp disk and caches |
| 103 | Customer-managed keys for managed disks | Disk, then DES, then Key Vault key |
| 104 | Availability set | Fault domains vs update domains |
| 105 | Availability zones | Separate datacenters, 99.99% SLA |
| 106 | Move a VM to another resource group | Same region, new resource group |
| 107 | Move a VM across regions (Resource Mover) | Prepare, Initiate move, Commit |

---

## 097: Create a Windows VM

- Created VNet `vnet-d3` (`10.30.0.0/16`) with subnet `snet-vm` (`10.30.1.0/24`) in `rg-az104-d3`.
- Deployed `vm-win-01` into it with no public IP and no inbound ports.
- **Verified:** VM running, NIC in `vnet-d3/snet-vm`, OS disk is a managed disk.
![windows vm created on a private subnet](vment03.png)

## 098: Create a Linux VM and use SSH keys

- Created a Linux VM with SSH public key authentication and downloaded the `.pem` key.
- Connected from WSL after copying the key into `~/.ssh` and running `chmod 600`.
![Successful SSH remote access into the server](lab098.png)


## 099: Resize a VM

- create a VM and then resize the VM and hit the deallocate rule.
- i had an already cretaed VM, i added 32Gb  to the VM, and then upgraded it to 64Gb (RAM)
  
  ![vm resized](resizeVM.png)

## 100: Attach, initialize and expand a data disk

- for this task, i used an already created VM.
- VM → Disks → Add data disk → new managed disk 32 GiB, host cache = ReadOnly for data (None for logs/disks that need it). Save
![expanding a data disk](az104lab100.png)

## 101: Disk types, snapshots and swapping an OS disk

- Snapshotted the OS disk, created a new managed disk from it, deallocated the VM, and swapped the OS disk.
- **Verified:** VM booted from the new disk.
![swapping an OS disk](diskswap.png)

![Vm dealloctaed](deallocated.png)

## 102: Encryption at host

- Registered `Microsoft.Compute/EncryptionAtHost` from Cloud Shell, because it wasn't listed under the portal's Preview features.
- Deallocated the VM, enabled the setting, and started it again.
- **Verified:** `az vm show ... --query securityProfile.encryptionAtHost` returned `true`.
  ![encryption at Host](encryptathost.png)
  ![encryption at Host 2](encryptathost2.png)

## 103: Customer-managed keys for managed disks

- Created a Key Vault (RBAC, purge protection on), a key, and the Disk Encryption Set `des-az104`.
- Gave the DES's managed identity the Key Vault Crypto Service Encryption User role.
- Created a disk that uses the DES.
- **Verified:** the disk's Encryption blade shows the DES.
- **Issue:** the DES didn't appear for the disk because the vault, DES and disk were in East US while the VM was in West US. Everything must be in the same region.
  ![managed key for disk](keydes.png)

## 104: Availability set

- Created `avset-web` (2 fault domains, 5 update domains) with two VMs in it.
- **Verified:** the VMs landed in different fault and update domains.
- **Issue:** the set was created in a region where VMs couldn't be deployed. A set's region can't be changed, so I recreated it in East US.
  ![availability set](avset.png)

## 105: Availability zones

- Created `vm-z1` (Zone 1) and `vm-z2` (Zone 2) on the same VNet.
- **Verified:** each VM's Overview shows its zone.
- **Note:** a VM uses a zone or an availability set, not both.
  ![VM 1 in AZ Zone 1](az104lab105.png)
  ![VM 2 in AZ Zone 2](azlab105b.png)

## 106: Move a VM to another resource group

- Moving a VM to another resource group is a way of reorganizing: it changes how the VM is managed, not how it runs.
- **why this is important**
1. Lifecycle: resources that live and die together belong in one group. If a VM was created in the wrong project's group, moving it means deleting that project later removes it too (or keeps it safe from that delete).
2. Access control: permissions (RBAC) are often assigned per resource group. Moving a VM into a group changes who can manage it, for example from a dev team's group into an operations team's group.
3. Cost tracking: Cost Management can report per resource group, so moving a VM puts its cost under the right project or department.
![moving a vm from one RG to another](moverg.png)

## 107: Move a VM across regions (Resource Mover)

- Added a disposable VM and its dependencies (VNet, NSG, NIC) from Austria East to Belgium Central.
- Networking resources reached "Initiate move pending", but the VM's Prepare failed.
- **Issue:** `RMSSiteRecoveryOperationFailed`. The VM's kernel (`7.0.0-1020-azure`) isn't supported by the Site Recovery mobility agent.
- **Fix:** if i use an LTS image such as Ubuntu 22.04, and check the supported OS list before starting ot will solve the encountered problem, but the purpose of the lab is to attempt it and get to the initiate move stage which i achieved.
  ![Moving VM from one region to another](initiatemove.png)

---

## Round up

- Region mismatches caused most of my problems, and a resource's region can't be changed later.
- I deallocate VMs to stop compute billing. Shutting down inside the OS doesn't.
- i  did not delete leftover snapshots, disks and replicas, delete my entra ID tenant would serve the purpose.
