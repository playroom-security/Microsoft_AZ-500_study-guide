# Security Engineer Simulation Mode

---

# 🏢 Company: Wingtip Retail

Wingtip Toys is a multinational retail company migrating from on-prem to Azure.

They have:

- One on-prem datacenter
- 3 Azure VNets already deployed (poorly)
- Flat network architecture
- Public IPs directly on production VMs
- No firewall
- Overlapping IP spaces
- No centralized monitoring

They recently experienced:

- Data exfiltration from a VM
- Lateral movement between Dev and Prod
- Unmonitored VPN connections

You have 5 days to secure the network before audit.

---

# 🌍 Current State Architecture (Broken)

- VNet-Prod (10.0.0.0/16)
- VNet-Dev (10.1.0.0/16)
- VNet-Shared (10.2.0.0/16)

Each VNet:

- Public IPs on VMs
- NSGs allow Any → Any internally
- No UDRs
- Site-to-Site VPN connected directly to Prod
- No segmentation
- No logging

---

# 🎯 Your Mission (Exam Objectives Mapped)

You must design and implement:

- Secure VNet segmentation
- NSGs + ASGs
- Hub-Spoke topology
- UDR forced tunneling
- Azure Firewall
- Secure VPN (S2S + P2S)
- Virtual Network Manager governance
- Virtual WAN migration plan
- ExpressRoute encryption plan
- Network Watcher diagnostics

---

# 🧠 PHASE 1 – Containment (Incident Response Mode)

You have detected suspicious outbound traffic from a Prod VM.

### You must:

1. Identify whether NSG or route allows traffic
2. Enable NSG Flow Logs
3. Use IP Flow Verify
4. Use Next Hop diagnostics
5. Capture packets

Tools used:

- Microsoft Azure Network Watcher

Deliverable:  
Explain how the data exfiltration occurred.

---

# 🏗 PHASE 2 – Redesign Architecture

You must propose a secure topology.

### Requirements:

- Dev must NOT talk to Prod
    
- All internet-bound traffic inspected
    
- No public IPs on VMs
    
- VPN must terminate in central location
    
- Minimize cost increase
    
- Support future global expansion
    

---

## ✅ You Implement:

### 1️⃣ Hub-Spoke Architecture

- Create VNet-Hub
    
- Move VPN Gateway to Hub
    
- Deploy Azure Firewall in Hub
    
- Remove public IPs from VMs
    
- Use Azure Bastion for management
    

---

### 2️⃣ NSGs + ASGs Design

Rules must:

- Allow Web → App (443)
    
- Allow App → DB (1433)
    
- Deny Dev → Prod entirely
    
- Deny Internet → DB
    

Use ASGs instead of IP-based rules.

---

### 3️⃣ UDR Forced Tunneling

Create route table:

0.0.0.0/0 → Azure Firewall Private IP

Associate to:

- Prod Web subnet
    
- Dev Web subnet
    

---

### 4️⃣ VNet Peering Configuration

Configure:

- Allow forwarded traffic
    
- Allow gateway transit
    
- Use remote gateway on spokes
    

Exam trap:  
If gateway transit not enabled, routing fails.

---

# 🌐 PHASE 3 – Secure Connectivity

---

## 🔐 Site-to-Site VPN Hardening

- Enforce IKEv2
    
- AES256
    
- SHA256
    
- Disable weak ciphers
    

Explain why default policies are insecure.

---

## 👩‍💻 Point-to-Site VPN

- Azure AD authentication
    
- Restrict P2S clients to specific subnet
    
- Enforce MFA
    

---

# 🌎 PHASE 4 – Governance at Scale

Wingtip is expanding to 5 regions.

You must implement:

- Azure Virtual Network Manager
    
- Central connectivity configuration
    
- Security admin rules that override NSGs
    

Create rule:  
Block Dev network group → Prod network group globally.

Explain precedence behavior between:  
Security Admin Rules vs NSGs.

---

# 🌍 PHASE 5 – Virtual WAN Strategy

CIO wants global network simplification.

You must evaluate:

- Virtual WAN vs traditional Hub-Spoke
    
- Secured Virtual Hub
    
- Firewall Manager integration
    

Explain:

When Virtual WAN becomes better than manual hub-spoke.

---

# 🔒 PHASE 6 – ExpressRoute Encryption

Finance requires private connectivity.

Explain:

- Why ExpressRoute is not encrypted by default
    
- IPsec over ExpressRoute
    
- MACsec use cases
    

---

# 📊 PHASE 7 – Monitoring & Audit Readiness

You must configure:

- NSG Flow Logs
    
- Traffic Analytics
    
- Connection Monitor
    
- Packet Capture
    
- Alerts for:
    
    - Unusual outbound traffic
        
    - VPN tunnel failure
        
    - Firewall deny spikes
        

Deliver:

Architecture diagram explanation  
Security control mapping  
Audit justification

---

# 🧨 Simulation Twist (Exam Style)

Mid-project, this happens:

- Dev team complains they cannot access a SaaS API
    
- Prod app loses internet access
    
- VPN users can’t reach DB
    

You must troubleshoot:

Is it:

- UDR?
    
- NSG?
    
- Firewall rule?
    
- Peering?
    
- Gateway transit?
    
- Route propagation?
    

You diagnose using:

- Effective routes
    
- Effective security rules
    
- Next Hop
    

Exactly like AZ-500 scenario questions.