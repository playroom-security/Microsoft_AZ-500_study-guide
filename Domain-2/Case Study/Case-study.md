# Case Study: Fabrikam Global Expansion

**Domain: Plan and Implement Security for Virtual Networks**

---

## 🌍 Scenario

Fabrikam is expanding globally. They currently operate in one Azure region and must:

- Isolate production, development, and shared services
- Secure inbound/outbound traffic
- Connect on-premises securely
- Enforce network governance centrally
- Enable monitoring and forensic visibility

You are the Azure Security Engineer tasked with designing and implementing secure network architecture.

---

# 🏗 Target Architecture

You will build:

- 3 VNets (Prod, Dev, Hub)
- Hub-and-Spoke topology
- Azure Firewall in Hub
- NSGs + ASGs
- UDRs for forced tunneling
- Site-to-Site VPN
- Point-to-Site VPN
- Virtual Network Manager
- Network Watcher diagnostics

---

# 🧪 LAB STRUCTURE

---

# 🔹 Lab 1 — Secure VNet Design & Segmentation

### 🎯 Objectives Covered

- Plan and implement security for virtual networks
- Configure firewall settings
- NSGs & ASGs

---

### 🛠 Tasks

1. Create:
    - VNet-Prod
    - VNet-Dev
    - VNet-Hub
2. Create subnets:
    - Web
    - App
    - DB
    - AzureFirewallSubnet (required naming)
3. Deploy:
    - 2 test VMs (Prod + Dev)
4. Create NSGs:
    - Allow HTTP to Web only
    - Allow App → DB (1433)
    - Deny Internet → DB 
5. Create ASGs:
    
    - ASG-Web
    - ASG-App
    - ASG-DB
6. Associate ASGs with NICs instead of IP-based rules

---

### 🔥 Exam Trap

- NSG priority conflict
- Inbound allowed but outbound blocked
- Subnet-level NSG vs NIC-level NSG confusion

---

# 🔹 Lab 2 — Hub-and-Spoke with UDR Forced Tunneling

### 🎯 Objectives Covered

- UDRs
    
- VNet Peering
    
- Firewall configuration
    

---

### 🛠 Tasks

1. Peer:
    - Prod ↔ Hub
    - Dev ↔ Hub
2. Deploy Azure Firewall in Hub
3. Create UDR:
    - 0.0.0.0/0 → Azure Firewall private IP
4. Associate UDR with:
    - Prod Web subnet
    - Dev Web subnet
5. Configure Firewall Rules:
    - Allow outbound HTTPS
    - Block social media domain

---

### 🔥 Exam Trap

- Peering not allowing forwarded traffic
- Missing “Allow Gateway Transit”
- UDR not associated to correct subnet

---

# 🔹 Lab 3 — Azure Virtual Network Manager Governance

### 🎯 Objectives Covered

- Manage virtual networks using Azure Virtual Network Manager

---

### 🛠 Tasks

1. Deploy Azure Virtual Network Manager
2. Create:
    - Network Group (Prod Group) 
    - Network Group (Dev Group)
3. Apply:
    - Connectivity configuration (Hub-and-Spoke)
    - Security admin rules
4. Create global deny rule:
    - Block Dev → Prod communication

---

### 🔥 Exam Trap

- Security admin rules override NSGs
- Scope misconfiguration
- Configuration not deployed

---

# 🔹 Lab 4 — VPN Security (Site-to-Site + Point-to-Site)

### 🎯 Objectives Covered

- Secure VPN connectivity
- Plan and implement VPN gateway

---

### 🛠 Tasks

1. Deploy VPN Gateway in Hub
    
2. Configure:
    - Site-to-Site connection (simulate on-prem)
    - Point-to-Site VPN using Azure AD authentication
3. Enforce:
    
    - AES256 encryption
    - IKEv2
4. Test:
    
    - P2S user access to Web subnet only

---

### 🔥 Exam Trap

- Incorrect address pool overlap
    
- Gateway SKU mismatch
    
- Missing certificate configuration
    

---

# 🔹 Lab 5 — Virtual WAN & Secured Virtual Hub

### 🎯 Objectives Covered

- Plan and implement Virtual WAN
    
- Secured virtual hub
    

---

### 🛠 Tasks

1. Deploy Virtual WAN
    
2. Create Secured Virtual Hub
    
3. Enable:
    
    - Azure Firewall Manager integration
        
4. Connect:
    
    - Prod VNet
        
    - Dev VNet
        
5. Configure routing intent
    

---

### 🔥 Exam Trap

- Route propagation disabled
    
- Wrong hub region
    
- Firewall policy misconfiguration
    

---

# 🔹 Lab 6 — ExpressRoute Encryption Planning

### 🎯 Objectives Covered

- Implement encryption over ExpressRoute
    

---

### 🛠 Conceptual Task (Exam-Focused)

Design:

- IPsec over ExpressRoute
    
- MACsec configuration
    

Explain:

- When encryption is required
    
- Differences between private peering and Microsoft peering
    

---

# 🔹 Lab 7 — Monitor Network Security (Network Watcher)

### 🎯 Objectives Covered

- Monitor network security using Network Watcher
    

---

### 🛠 Tasks

Enable:

- NSG Flow Logs
    
- Traffic Analytics
    
- Connection Monitor
    
- IP Flow Verify
    
- Next Hop diagnostics
    
- Packet Capture
    

Simulate:

- Blocked traffic
    
- Identify why traffic fails
    

---

# 🧠 Advanced Hard Mode

Add:

- DDoS Protection Plan
    
- Private Endpoints
    
- Service Endpoints comparison
    
- Forced tunneling + split tunneling scenario
    
- Azure Bastion instead of public IPs
    

---

# 🧩 Real Exam Question Style Example

> A VM in the Prod VNet cannot access an internet endpoint.  
> NSG allows outbound HTTPS.  
> UDR exists.  
> What is the most likely cause?

Correct answer: UDR forces traffic to firewall without allow rule.

---

# 🛡 What This Lab Gives You

After completing this:

- You understand hub-spoke deeply
    
- You understand routing flow in Azure
    
- You understand how Azure processes:
    
    - UDR
        
    - NSG
        
    - Firewall
        
    - Peering
        
- You can troubleshoot exam scenarios quickly
    

---

# 🚀 Next Level Option

If you want, I can:

- Turn this into a 7-day structured bootcamp
    
- Create CLI version (az CLI heavy)
    
- Create Bicep/Terraform version
    
- Add attack simulation scenarios
    
- Build exam-style mock case study questions
    

---

Now let me ask you:

Do you want this built as:

- 🔹 Portal-based guided lab?
    
- 🔹 CLI-heavy engineering lab?
    
- 🔹 IaC security architecture lab?
    
- 🔹 Or full security engineer simulation mode?
    

We can make this elite-level prep.