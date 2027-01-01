Domain Controller Promotion - DC01

**1.Objective**

install active directory Domain Service and promote windows server DC01 into the 
first domain controller of the ad.wale.test domain

**2.Infrastructure details**
```text
Property    | Configuration
Server name -  DC01
Role        -  Primary Domain Controller
Domain      -  ad.nexus.test
IP address  -  192.168.50.10
Network     -  VMnet2
DNS         -  192.168.50.10
```
**3. Prerequisites**

- Windows Server installed.
- Server renamed to DC01.
- Static IP configured.
- DNS configuration checked.
- Active Directory Domain Services role installed.

**4. Implementation**
Open Server Manager
1. Open Server Manager.
2. Click Manage (top-right).
3. Select Add Roles and Features.
4. Click Next.
```text
Step B — Installation type
Select: Role-based or feature-based installation
Step C — Select destination server
Select: DC01 — 192.168.50.10
Step D — Select server roles
Find and check: Active Directory Domain Services
When prompted, click Add Features.
Keep the required management tools selected.
Click Next through the Features screen and AD DS information screen.
Finally, click Install.
Wait for installation to complete.
**3. Promote DC01 to Domain Controller**
After installing the role:
1. Look at the notification flag in Server Manager.
2. Click the notification.
3. Select Promote this server to a domain controller.
*Step A — Deployment Configuration*
Select:
Add a new forest
Root domain name: ad.nexus.test

*Step B — Domain Controller Options*
Configure:
Setting	Selection
Forest functional level - Windows Server 2016
Domain functional level	- Windows Server 2016
Domain Name System (DNS) - Checked
Global Catalog (GC) - Checked
Read Only Domain Controller (RODC) - Unchecked
```

*Step C — DSRM Password*
Create it

*Step D — DNS Options*
continue 

*Step E — Additional Options*
Your NetBIOS domain name should be: WALE


*Step F — Paths*
Keep the default locations for:
- Database
- Log files
- SYSVOL

*Step G — Review and Install*

Restart DC01.

**5. Verification**
```bash
Get-ADDomain

Get-ADForest

Get-Service DNS,NTDS,Netlogon
```

### **6. Troubleshooting**

-I faced a issue where i cant ping 192.168.50.1 which is my host device and i found the culprit is windows firewall is blocking it 

Each machine on a network has its own independent firewall that only filters traffic entering or leaving that specific OS. When you ping from one machine to another, the packet goes out of the sender, crosses the VMnet2 virtual switch, and hits the receiver's firewall- where Windows drops it unless an inbound rule explicitly allows it.


1.Outbound (Usually Allowed): By default, Windows Firewall allows all outbound traffic. When dc01 runs ping 192.168.50.1, dc01 's own firewall lets the ping leave freely.

2.Inbound at the Target (Blocked by Default): The packet travels across VMnet2 and arrives at the target ( 192.168.50.1). Because Windows sees a new virtual network as an untrusted Public network, the target's firewall blocks incoming ICMP Echo Requests ( ICMPv4- In) to keep the machine invisible to potential attackers.
