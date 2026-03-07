
### Global Administrator
During investigation, I found out there was eight (8) users that were assigned directly the Global Administrators role.
With the Global admin role, *Users with this role have access to all administrative features in Microsoft Entra ID, as well as services that federate to Microsoft Entra ID like Exchange Online, SharePoint Online, and Skype for Business Online. The person who signs up for the Microsoft Entra tenant becomes a global administrator. Only global administrators can assign other administrator roles. There can be more than one global administrator at your company. Global admins can reset the password for any user and all other administrators. Note: In Microsoft Graph API, Azure AD Graph API, and Azure AD PowerShell, this role is identified as "Company Administrator". It is "Global Administrator" in the Azure portal.


![[global-admins.png]]

The role were assigned `directly` and NOT as part of `Privilege Identity Management`
![[global-admin-direct-roles.png]]

## Remediation
- Microsoft recommends that there should not be more than five (5) global administrators in your organization.

- Apply the principle of least privilege: When applying the principle of least privilege, you should consider,
	- A specific set of permissions
	- Over a specific scope
	- For a specific period of time

- Use Privileged Identity Management (PIM): Using PIM you can grant just-in-time access to your users. A user can be made eligible for an given Entra ID role and they can activate that role only when required for a `limited time`.

- Enable Multi-factor authentication (MFA) for Administrator accounts: With MFA turned ON, it would not require another factor for authentication purposes. MFA can be configured using:
	- `Role settings`
	- `Conditional Access`

- Access review: Auditing privileged accounts enables Organizations to regularly access administrator's account and make sure only those who need those privileges continue to do so.


## Conditional Access: 
P1 or P2 Entra License is required to use `Conditional Access Policiees`.
![[CA-policy-GA.png]]

It was determined by the CISO that a Conditional access policy should be implemented that would `Require multifactor authentication` not only for Global administrators but for all `Entra ID Privileged admins roles` in the organization 

How to create a CA Policy
- On the https://entra.microsoft.com/ portal, under `Entra ID`
- Click on `Conditional Access`.
- Go to `Policies` to view all configured CA policies
- On the top of the page, click on `New policy`
- Fill in your desired name of policy e.g `Require multifactor authentication for admins roles`
- Under `Users or agents.` Click on Specific users included and specific users excluded.
- Under the `Include` Section. Choose `Select users and groups` then `Directory roles`
- Click all applicable privileged roles.
- Under the `Exclude` Section. It is advisable to exclude all `break-glass accounts`.
- Move to Target resources and select `All resources` under the `Include` section and `None` under the `Exclude` section.
- Everything other thing unchanged EXCEPT the `Grant` option
![[ca-policy-grant-access.png]]
- In Access controls, under `Grant`, select `Grant access` and select `Require multifactor authentication`. Click on `Select`
- For initial CA policy deployment, it is advisable to deploy in `Report-only`. After testing is completes, you can move to `On.`
- Click on `Save` when completed.


### Block legacy authentication
![[ca-policy-blocklegacy.png]]

Microsoft also recommends `blocking legacy authentication` like the use of  username and password because blocking legacy authentication reduces the risk of security breaches, thereby improving overall organizational security and protecting sensitive data.