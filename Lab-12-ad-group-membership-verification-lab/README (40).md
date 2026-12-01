# Active Directory Group Lookup and Membership Verification

**Author:** Farhan Muntasir  
**Suggested repository:** `ad-group-membership-verification-lab`  
**Environment:** Windows Server, Active Directory Domain Services, Windows PowerShell  
**Lab domain:** `farhanlab.local`

## Objective

Troubleshoot a group lookup error and use PowerShell to verify direct membership in an existing Active Directory group.

## What happened

| Check | Observed result |
| --- | --- |
| Query `HelpDesk-Lab-Users` | Active Directory returned `ADIdentityNotFoundException` in `DC=farhanlab,DC=local`. |
| Search group names for `HelpDesk` | The result showed `IT-HelpDesk` as both the name and `SamAccountName`. |
| List direct members of `IT-HelpDesk` | PowerShell returned Alice Johnson (`alice.johnson`). |

## Reproduce the verification

### 1. Find the group's account name

```powershell
Get-ADGroup -Filter 'Name -like "*HelpDesk*"' |
    Select-Object Name, SamAccountName
```

The wildcard search finds groups with `HelpDesk` anywhere in their name. `Select-Object` displays the name and the account name so you can identify the correct group for the next command.

### 2. Query the group by the returned account name

```powershell
Get-ADGroupMember -Identity "IT-HelpDesk" |
    Select-Object Name, SamAccountName
```

`Get-ADGroupMember` lists direct members. The pipe sends those results to `Select-Object` for a focused view. A trailing pipe can produce the PowerShell continuation prompt (`>>`).

```text
Name          SamAccountName
----          --------------
Alice Johnson alice.johnson
```

## Troubleshooting Q&A

**Why did the first command return ObjectNotFound?**  
The supplied identity, `HelpDesk-Lab-Users`, did not resolve to a group in the queried domain. Searching for a partial name identified `IT-HelpDesk`, whose exact account name worked.

**What does the successful result prove?**  
It confirms that `alice.johnson` was a direct member of `IT-HelpDesk` when queried. Effective access to a folder or application depends on how that resource grants permissions.

**What if the command succeeds but displays no members?**  
If the group resolves and the command returns no objects, check whether it has any direct members. For nested membership, inspect the nested groups or use `Get-ADGroupMember -Recursive` to enumerate members through the group hierarchy.

## Lab result

Verified the existing group's direct membership. The separate onboarding exercise with `HelpDesk-Lab-Users` and `alex.lab` remains unverified.
