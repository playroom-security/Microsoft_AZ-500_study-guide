
# Secure Identity and Access (15–20%)

---

# 🏢 Company: Alpine Health Systems

Alpine Health is a healthcare provider operating in multiple U.S. states.

They recently failed a compliance audit.

Findings included:

- Too many Global Administrators
- Service principals with secret credentials expiring in 10 years
- No MFA enforcement for privileged roles
- Legacy authentication still enabled
- Developers with Owner role at subscription level
- No access reviews
- No monitoring of risky sign-ins

You are brought in as the Azure Security Engineer.

You have 7 days before a re-audit.

---

# 🎯 Your Mission (Mapped to AZ-500 Objectives)

You must design and implement:

- RBAC governance
- Privileged Identity Management (PIM)
- Conditional Access
- Identity Protection
- Access Reviews
- Managed Identities
- Secure service principals
- Role assignment scoping
- Identity monitoring

---

# 🧨 PHASE 1 – Incident Response: Suspicious Admin Activity

Security detected:

- A Global Admin logging in from an unfamiliar country
- A service principal performing mass resource deletion
- A user assigned Owner directly at subscription level

You must investigate using:

- Microsoft Entra ID
- Sign-in logs
- Audit logs
- Risky users report

---

### Your Tasks

1. Identify how many Global Admins exist
2. Determine if MFA was enforced
3. Check if legacy authentication was used
4. Investigate service principal permissions
5. Identify over-privileged accounts

Deliverable:  
Root cause analysis.

---

# 🏗 PHASE 2 – RBAC Remediation

Current state:

- Developers = Owner at subscription
- Security team = Contributor
- App services use client secrets
- No custom roles

---

## Requirements

- Enforce least privilege
- Remove permanent Global Admins
- Separate duties
- Limit blast radius

---

## Implementation Tasks

### 1️⃣ Redesign RBAC

- Remove Owner from developers
- Assign Contributor at Resource Group level only
- Create custom role:
    - VM restart 
    - Read-only storage access
- Assign via security groups, not users

Exam Trap:  
RBAC inheritance scope confusion.

---

### 2️⃣ Implement Privileged Identity Management

Use:  
Microsoft Entra Privileged Identity Management

Configure:

- Global Admin = Eligible (not permanent)
- Require:
    - MFA
    - Approval
    - Justification
    - Time-bound activation (1 hour)
- Enable access reviews for privileged roles

Test:  
Activate role and verify audit trail.

---

# 🔐 PHASE 3 – Conditional Access Hardening

Current Issues:

- No MFA enforcement
- No device compliance requirement
- Legacy auth allowed

---

## Your Tasks

Create Conditional Access policies:

1. Require MFA for all admins
2. Block legacy authentication
3. Require compliant device for Azure portal
4. Block sign-ins from high-risk countries
5. Require passwordless for privileged roles

Use:  
Microsoft Entra Conditional Access

---

### Simulation Twist

After deployment:

- Finance users cannot access SharePoint
- One admin bypasses MFA

You troubleshoot:

- Policy exclusions?
- Policy order?
- Report-only mode?
- Break-glass account?

Exactly how exam questions are written.

---

# 🛡 PHASE 4 – Service Principal & Managed Identity Security

Investigation reveals:

- 15 apps using client secrets
- Secrets expire in 2035
- No certificate authentication
- App registrations have API permissions they don’t use

---

## Remediation Plan

1. Replace secrets with certificates 
2. Rotate all credentials
3. Implement managed identities for:
    - Azure VM
    - Azure Function
    - App Service
4. Restrict API permissions
5. Use least privilege app roles

Explain difference between:

- System-assigned vs user-assigned managed identities
- Service principal vs managed identity

---

# 🔍 PHASE 5 – Identity Protection & Risk-Based Policies

Enable:

Microsoft Entra ID Protection

Configure:

- User risk policy → Require password change
    
- Sign-in risk policy → Require MFA
    
- Automatic remediation
    

Simulate:

- Impossible travel
    
- Anonymous IP sign-in
    
- Leaked credentials
    

Explain:

Risk levels and automated response.

---

# 📋 PHASE 6 – Governance & Compliance Controls

Implement:

- Access Reviews for:
    
    - Subscription contributors
        
    - Privileged roles
        
- Entitlement management packages
    
- Just-in-time access
    
- Separation of duties
    

Produce:

Audit report explaining:

- Reduced attack surface
    
- Least privilege enforcement
    
- Risk mitigation strategy
    

---

# 🧠 Simulation Challenge Scenarios (Exam Style)

---

### Scenario 1

A user activates Global Admin via PIM but cannot modify a Key Vault.

Why?

- RBAC vs access policy?
    
- Scope issue?
    
- Deny assignment?
    
- Azure Policy?
    

---

### Scenario 2

A Conditional Access policy requires MFA, but a user logs in without MFA.

Possible reasons:

- Excluded user?
    
- Legacy authentication?
    
- Policy not enabled?
    
- Session token reuse?
    

---

### Scenario 3

A managed identity cannot access Storage Account.

Why?

- No RBAC assignment?
    
- Wrong scope?
    
- Using connection string instead of MSI?
    
- Firewall restriction?
    

---

# 🧠 What This Simulation Builds

You will understand:

- Identity control precedence
    
- RBAC vs Conditional Access interplay
    
- PIM activation flows
    
- Sign-in risk automation
    
- Service principal attack surfaces
    
- Governance at scale
    

More importantly:

You will think like the engineer who fixes identity breaches.