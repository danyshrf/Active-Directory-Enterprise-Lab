## **security groups**

Instead of assigning permissions individually to employees, we assign employees to security groups and grant permissions to those groups.

I Created these groups inside My WALE → Groups OU:
Group name	    Group scope	  Group type
GG_IT	        Global	       Security
GG_HR	        Global	       Security
GG_Finance	    Global	       Security
GG_Management	Global	       Security

*Why Global Security groups?*

They represent employees belonging to a particular department. We can later use these groups to control access to shared folders and other resources.

then create these four groups through ADUC:

Right-click Groups → New → Group.

Select:
- Group scope: Global
- Group type: Security

### 1.Created first employee accounts
```text
Employee	Username	      Department
Rahul	    rahul.it	      IT
Anjali	    anjali.hr	    HR
Arun	    arun.finance    Finance
Priya	    priya.mgmt	    Management
```

I Created each account inside its corresponding departmental OU.

In ADUC:
1. Right-click the department OU.
2. Select New → User.
3. Enter the employee's name.
4. Set the username.
5. Set a temporary password.
6. Select User must change password at next logon.
6. Assign employees to security groups
open each employee account → Member Of → Add.

Assign:
```text
User	    Security group
rahul.it	    GG_IT
anjali.hr	    GG_HR
arun.finance	GG_Finance
priya.mgmt	    GG_Management
```
This creates a relationship:
```bash
Rahul
  |
  v
GG_IT
  |
  v
IT Department Resources
```

- **Global:** Groups accounts from the same domain and can be assigned permissions in any domain within the forest. Best for role- or department-based memberships (for example, GG_HR_Staff).
- **Domain Local:** Primarily used to assign permissions to resources (folders, printers, shares) within one domain. Can include members from any domain in the forest (and trusted domains), plus Global and Universal groups.
- **Universal:** Spans multiple domains in a forest and can be granted permissions in any domain. Best for cross-domain teams or reporting, though heavy membership churn can increase Global Catalog replication traffic

*Verification using pwerShell Commands*

```bash
Import-Module ActiveDirectory

# List company OUs
Get-ADOrganizationalUnit -Filter * |
Select-Object Name, DistinguishedName

# List employees
Get-ADUser -Filter * -SearchBase "OU=Users,OU=NEXUS,DC=ad,DC=nexus,DC=test"

# List security groups
Get-ADGroup -Filter * -SearchBase "OU=Groups,OU=NEXUS,DC=ad,DC=nexus,DC=test"

# Check Rahul's group membership
Get-ADPrincipalGroupMembership rahul.it |
Select-Object Name

# Search for Rahul in IT OU
Get-ADUser -Filter "SamAccountName -eq 'rahul.it'" -SearchBase "OU=IT,OU=Users,OU=NEXUS,DC=ad,DC=nexus,DC=test"

#Search for Anjali in HR OU
Get-ADUser -Filter "Name -like '*Anjali*'" -SearchBase "OU=HR,OU=Users,OU=NEXUS,DC=ad,DC=nexus,DC=test"

# Check Rahul's group membership
Get-ADPrincipalGroupMembership -Identity "rahul.it" | Select-Object Name

#Check Arun's group membership
Get-ADPrincipalGroupMembership -Identity "arun.fin" | Select-Object Name

#Disable Rahul's account
Disable-ADAccount -Identity "rahul.it"

#to verify it is disabled in Powershell run
Get-ADUser -Identity "rahul.it" | Select-Object Name, Enabled

#Enable Rahul's account
Enable-ADAccount -Identity "rahul.it"

```
