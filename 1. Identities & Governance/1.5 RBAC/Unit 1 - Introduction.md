#### Azure RBAC
**Azure Role-Based Access Control (RBAC)** = Authorisation system for managing access to Azure resources.
- **Who** → Who can access.
- **What** → What actions they can perform.
- **Where** → Which resources they can access.
---

`Get-AzRoleDefinition` / `az role definition list --name "Reader"`  
Get an existing **role definition

**`Add-AzRoleDefinition`** / `az role definition create --role-definition @role.json` 
Create a **custom role**

**`Get-AzRoleAssignment`** / `az role assignment list --assignee user@contoso.com` 
Find **who has access**

`New-AzRoleAssignment` / `az role assignment create --assignee user@contoso.com --role "Reader" --scope /subscriptions/<id>` 
**Assign** a role

`Set-AzRoleAssignment` / `az role assignment update --role-assignment @assignment.json`
Modify an **existing assignment**


#### VM Tagging — RBAC
- **Goal:** User can **tag all VMs** with **least privilege**
- Tags are managed through **Azure RBAC → Access control (IAM)**
- Assign appropriate **VM-level/tagging permissions** to User1 via IAM

---
#### Exam Tip
- **Access control (IAM)** → Manage **who can access/modify resources**
- **Azure Policy** → Enforce **rules/compliance**, not user permissions
- **Custom role** → Only needed when built-in roles don't provide sufficient permissions
- Custom role in management group, must have Management group ID. `AssignableScopes` must have the group ID. 