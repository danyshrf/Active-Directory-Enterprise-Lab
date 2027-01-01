Domain Controller Promotion - DC01

**1.Objective**

install active directory Domain Service and promote windows server DC01 into the 
first domain controller of the ad.wale.test domain

**2.Infrastructure details**

Property    | Configuration
Server name -  DC01
Role        -  Primary Domain Controller
Domain      -  ad.nexus.test
IP address  -  192.168.50.10
Network     -  VMnet2
DNS         -  192.168.50.10

**3. Prerequisites**

- Windows Server installed.
- Server renamed to DC01.
- Static IP configured.
- DNS configuration checked.
- Active Directory Domain Services role installed.