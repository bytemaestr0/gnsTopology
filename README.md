# Dual-Site Enterprise WAN Topology with ISP Redundancy

## 📋 Overview

This GNS3 topology demonstrates a minimalistic yet production-ready Layer 3 network design simulating a real-world dual-site enterprise deployment connected via an ISP backbone. The network showcases fundamental WAN connectivity principles while maintaining simplicity and practical applicability.

---

##  Network Architecture

### Hardware Components

#### Customer Premises Equipment (CPE)
- **R1 & R2**: Cisco 3725 routers (Site edge routers)
  - R1: Primary site router - `telnet 127.0.0.1:5108`
  - R2: Secondary site router - `telnet 127.0.0.1:5107`
  - Both implement NAT/PAT for internal network address translation

#### ISP Core Infrastructure
- **ISP-1EDGE, ISP-2CORE, ISP-3EDGE**: Cisco 7200 routers
  - Simulates service provider backbone network
  - Provides transit connectivity between customer sites
  - Demonstrates carrier-grade routing infrastructure

#### Distribution Layer
- **CiscoIOSvL2-1 & CiscoIOSvL2-2**: Layer 2/3 switches
  - VLAN segmentation and inter-VLAN routing at each site
  - Provides aggregation for access layer devices

#### Intermediate Routing
- **MikroTikCHR-1 & MikroTikCHR-2**: RouterOS devices
  - Positioned between access and core layers
  - Can serve as security boundaries or additional routing hierarchy

#### End Devices
- **PC1-PC10**: Workstations distributed across both sites
  - Simulates end-user devices and servers

---

## 🎯 Design Philosophy

### Minimalistic Layer 3 Principles

This topology embodies **"simplicity at scale"** through:

1. **Clear Hierarchical Structure**: Three-tier design (Access → Distribution → Core)
2. **Edge-Only NAT**: NAT implemented exclusively at R1/R2, keeping internal routing clean
3. **Full ISP Modeling**: Complete provider network representation for realistic simulation
4. **Geographic Distribution**: Dual sites connected via ISP backbone

### Network Connectivity Flow

<img width="1858" height="873" alt="image" src="https://github.com/user-attachments/assets/82387dfb-c5c6-4202-8c07-adf207d5db63" />


**Site 1 (R1 Branch):**
```
PC1, PC2, PC4 
  ↓
CiscoIOSvL2-1 
  ↓
MikroTikCHR-1 
  ↓
R1 (NAT Gateway)
  ↓
ISP-1EDGE → ISP-2CORE → ISP-3EDGE
  ↓
R2 (Remote Site)
```

**Site 2 (R2 Branch):**
```
PC3, PC5-PC10 
  ↓
CiscoIOSvL2-2 
  ↓
MikroTikCHR-2 
  ↓
R2 (NAT Gateway)
  ↓
ISP Network
  ↓
R1 (Remote Site)
```

---

## 🔐 NAT Implementation Strategy

Both R1 and R2 implement Network Address Translation:

| Component | Configuration |
|-----------|---------------|
| **Inside Local** | Private IP addressing (RFC 1918) |
| **Inside Global** | Public IPs assigned by ISP |
| **Translation Type** | PAT (Port Address Translation) |
| **Static NAT** | Optional for inbound server access |

### Benefits:
- ✅ Conservation of public IPv4 address space
- ✅ Security through address obfuscation
- ✅ Simplified ISP routing (only public prefixes)
- ✅ Centralized policy enforcement
