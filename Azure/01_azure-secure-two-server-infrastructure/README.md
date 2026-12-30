
Secure Two-Server Infrastructure on Microsoft Azure
A hands-on Azure project that deploys a web server and a database server inside a private virtual network, with restricted access, shared file storage and a published website.
![Architecture diagram](azure-architecture.png)
Components
Component	Configuration
Virtual machines	`WEB-SRV` and `DB-SRV` (Windows Server)
Disks (per VM)	256 GiB SSD OS disk, 1 TiB data disk
Network	`Prod-VNet` with `Prod-Subnet` (192.168.1.0/24)
Security	`Prod-NSG`: RDP, HTTP and HTTPS allowed only from my public IP
Remote access	Azure Bastion
Shared storage	Azure file share `prodfileshare`, mounted on both VMs
Web hosting	IIS on `WEB-SRV`, reachable by public IP and DNS name
Private access	`DB-SRV` has no public IP
Implementation Steps
Created the resource group, virtual network and subnet.
Created the Network Security Group and its inbound rule.
Deployed both virtual machines and attached the data disks.
Initialized the data disks as GPT with NTFS volumes.
Created the Azure file share and mounted it on both VMs with PowerShell.
Installed IIS on `WEB-SRV` and published a web page.
Removed the public IP of `DB-SRV` and connected to it by its private IP.
Verification
Files in the share are visible from both servers.
The website opens using the public IP and the DNS name.
`DB-SRV` is reachable over RDP from `WEB-SRV` through its private IP.
What I Learned
Designing Azure virtual networks and subnets.
Restricting inbound traffic with a Network Security Group.
Managing Azure VMs and managed disks.
Using Azure Bastion for secure remote access.
Sharing files between servers with Azure Files.
Hosting a website with IIS.
Reducing the attack surface by keeping the database server private.
Author
Hagar Saeed
