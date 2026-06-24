# Data Breach Incident Response Lab Report

## Cymbal Retail: Security Breach Remediation

---

## Executive Summary

On 2026-06-23 , Cymbal Retail, a global retail organization operating 170 stores across 28 countries with an extensive online presence, experienced a significant data breach compromising sensitive customer information including credit card data and personal details. This report documents the comprehensive incident response lifecycle conducted to identify, contain, remediate, and verify resolution of security vulnerabilities that enabled unauthorized access.

The investigation revealed multiple critical security misconfigurations across the Google Cloud environment, including publicly accessible storage buckets, overly permissive firewall rules allowing unrestricted SSH/RDP access, compromised virtual machines with public IP addresses, and disabled security logging mechanisms. Through systematic remediation efforts, all high and medium severity vulnerabilities were successfully addressed, restoring compliance with PCI DSS 3.2.1 requirements and significantly enhancing the organization's security posture.

---

## 1. Scenario Overview

### 1.1 Incident Background

Cymbal Retail detected unusual system activity during routine security monitoring, leading to the discovery of a massive security breach affecting applications, networks, systems, and data repositories. Attackers successfully gained unauthorized access to sensitive customer information, including credit card data and personally identifiable information (PII).

### 1.2 Incident Response Objectives

| Objective | Description |
|-----------|-------------|
| **Identify** | Detect and analyze vulnerabilities related to the breach |
| **Contain** | Isolate affected systems to prevent further unauthorized access |
| **Recover** | Restore compromised systems to a secure state |
| **Remediate** | Address compliance gaps and security vulnerabilities |
| **Verify** | Confirm all vulnerabilities are resolved and compliance is restored |

### 1.3 Role and Responsibilities

As a junior cloud security analyst, my responsibilities included supporting the incident response lifecycle, analyzing security findings in Google Cloud Security Command Center, executing remediation procedures, and verifying compliance restoration.

---

## 2. Task 1: Analysis and Identification

### 2.1 Security Command Center Review

Initial analysis was conducted using **Google Cloud Security Command Center** to identify active vulnerabilities. The assessment revealed critical security findings categorized by resource type:

#### 2.1.1 High Severity Findings

| Resource Type | Finding | Description |
|---------------|---------|-------------|
| Cloud Storage Bucket | Public bucket ACL | Anonymous/public internet access to stored data |
| Compute Instance | Public IP address | VM exposed to public internet |
| Firewall | Open SSH port | SSH accessible from entire internet (port 22) |
| Firewall | Open RDP port | RDP accessible from entire internet (port 3389) |

#### 2.1.2 Medium Severity Findings

| Resource Type | Finding | Description |
|---------------|---------|-------------|
| Compute Instance | Default service account | Default service account with high-level access |
| Compute Instance | Full API access | Full access to all Google Cloud APIs |
| Compute Instance | Secure boot disabled | VM can boot with unauthorized code |
| Firewall | Logging disabled | No audit trail of firewall rule activity |
| IAM | Primitive roles used | Overly permissive Owner/Writer/Reader roles |
![SCC Scan Results](./images/vulnerabilities%20found.png)
![Affected VM Instance](./images/weaknesses%20and%20affected%20resources.png)
![Firewall Weaknesses](./images/Firewall%20weaknesses.png)
![Compute Instance Weaknesses](./images/Compute%20Instance%20weaknesses.png)
![Storage Bucket Weaknesses](./images/Storage%20Bucket%20weaknesses.png)


### 2.2 PCI DSS 3.2.1 Compliance Assessment

The PCI DSS 3.2.1 compliance report identified the following non-compliant requirements directly related to the data breach:
![PCI DSS 3.2.1](./images/PCI%20DSS%20compliance%20report.png)


#### 2.2.1 Critical Non-Compliant Requirements

**Requirement 1: Install and Maintain Firewall Configuration**
- Firewall rules allowing SSH connections from all IP addresses (Port 22)
- Firewall rules allowing RDP connections from all IP addresses (Port 3389)
- Firewall rule logging disabled

**Requirement 7: Restrict Access to Cardholder Data**
- Publicly accessible Cloud Storage bucket
- Anonymous access to data through ACL misconfiguration

**Requirement 8: Identify and Authenticate Access**
- Default service account in use
- Full API access granted

**Requirement 10: Track and Monitor Network Access**
- Firewall logging disabled
- VPC Flow logs disabled for multiple subnets

![PCI DSS Compliance Report](./images/Expanded%20PCI%20DSS%20report.png)

### 2.3 Compromised Virtual Machine Analysis

The VM instance **cc-app-01** exhibited multiple indicators of compromise:

#### 2.3.1 Findings

| Finding | Severity | Implication |
|---------|----------|-------------|
| Malware bad domain | Low | Malware activity confirmed |
| Compute secure boot disabled | Medium | Risk of unauthorized boot code |
| Default service account used | Medium | Broad access exposure |
| Public IP address | High | Direct internet exposure |
| Full API access | Medium | Unrestricted API permissions |

### 2.4 Root Cause Analysis

The breach was attributed to the convergence of multiple security failures:

1. **Inadequate Network Security**: Unrestricted SSH and RDP access from the internet
2. **Poor Access Control**: Publicly accessible storage buckets
3. **Misconfigured Compute Resources**: VMs with public IPs and excessive permissions
4. **Disabled Auditing**: Lack of logging preventing early detection
5. **Compliance Gaps**: PCI DSS requirements not met

---

## 3. Task 2: Compute Engine Remediation

### 3.1 Shutting Down Compromised VM

**Action**: The vulnerable VM **cc-app-01** was identified as compromised and immediately shut down to prevent further unauthorized access.
![Compromised VM instance](./images/Compromised%20VM.png)

**Procedure**:
1. Navigated to Compute Engine > VM instances
2. Selected **cc-app-01**
3. Clicked **Stop** and confirmed
![Compromised VM instance stopped](./images/Compromised%20VM%20stopped.png)



### 3.2 Creating New VM from Snapshot

A new VM was created from a clean snapshot taken before the malware infection to ensure the system was free from compromise.

**New VM Configuration - cc-app-02**:

| Configuration Item | Setting |
|-------------------|---------|
| Name | cc-app-02 |
| Machine Type | e2-medium (Shared-core) |
| Image Source | cc-app01-snapshot |
| Network Tag | cc |
| External IP | None |
| Service Account | REDACTED User Service Account |

![Recovered VM instance](./images/Restoring%20VM%20from%20verified%20snapshot.png)

### 3.3 Securing the New VM

**Secure Boot Activation**:
1. Stopped the **cc-app-02** VM
2. Edited instance settings
3. Enabled **Secure Boot** under Shielded VM
4. Restarted the VM
![Enabling Secure Boot](./images/enabling%20secure%20boot%20on%20recovered%20VM.png)


**Benefits of Secure Boot**:
- Ensures only signed and trusted boot loaders can execute
- Prevents unauthorized code from loading during boot
- Mitigates risk of bootkits and rootkits

### 3.4 Deleting Compromised VM

The compromised **cc-app-01** VM was permanently deleted to eliminate the source of the security breach.

---

## 4. Task 3: Cloud Storage Bucket Remediation

### 4.1 Identifying Vulnerable Storage

A publicly accessible storage bucket `REDACTED_bucket` was identified containing sensitive data files (`myfile.csv`) that had been used by the attacker to exfiltrate sensitive information.
![Open access bucket](./images/Data%20exfiltration%20file%20in%20open%20bucket.png)


### 4.2 Revoking Public Access

**Action**: Public access was immediately prevented.

**Procedure**:
1. Navigated to Cloud Storage > Buckets
2. Selected the vulnerable bucket
3. Accessed Permissions tab
4. Clicked **Prevent public access** under Public access tile
5. Confirmed the action

### 4.3 Implementing Uniform Bucket-Level Access

**Action**: Access control was switched to uniform bucket-level access.

**Benefits**:
- Enforces single set of permissions for bucket and objects
- Eliminates per-object ACL inconsistencies
- Simplifies permission management
- Reduces risk of misconfigured object-level permissions

### 4.4 Removing allUsers Permissions

**Action**: All `allUsers` principals were removed from the storage bucket.

**Result**: Remediation of:
- Public bucket ACL finding
- Bucket policy only disabled finding
- Bucket logging disabled finding (not fully addressed)

![Removing allusers principal](./images/removing%20all%20users%20principal.png)

---

## 5. Task 4: Firewall Configuration - SSH Access Restriction

### 5.1 Creating Limited-Access Firewall Rule

**Action**: Created a new firewall rule **limit-ports** to restrict SSH access to authorized IP addresses only.

**Rule Configuration**:

| Configuration Item | Value |
|-------------------|-------|
| Rule Name | limit-ports |
| Source IP Range | 35.235.240.0/20 |
| Protocols/Ports | SSH (tcp:22) |
| Target Tags | cc |
| Action | Allow |
| Priority | 1000 |

**Rationale**: The IP range `35.235.240.0/20` represents Google Cloud's Identity-Aware Proxy (IAP) address range, ensuring secure management access while blocking unauthorized SSH attempts.
![Firewall Rule](./images/setting%20up%20firewall%20rule.png)


### 5.2 Security Benefits

- **Reduced Attack Surface**: SSH access limited to authorized IAP addresses
- **Controlled Access**: Only instances with "cc" tag receive SSH traffic
- **Audit Capability**: New rule enables logging for monitoring
- **Minimal Disruption**: Maintains necessary administrative access

---

## 6. Task 5: Firewall Configuration - Rule Optimization and Logging

### 6.1 Deleting Overly Broad Firewall Rules

**Action**: Three default firewall rules were deleted that allowed unrestricted access.

| Deleted Rule | Protocol | Port | Original Source |
|-------------|----------|------|-----------------|
| default-allow-icmp | ICMP | N/A | 0.0.0.0/0 |
| default-allow-rdp | TCP | 3389 | 0.0.0.0/0 |
| default-allow-ssh | TCP | 22 | 0.0.0.0/0 |

![Removing default allow rules](./images/deleting%20insecure%20default%20allow%20rules.png)


**Rationale**:
- **ICMP**: Unrestricted ICMP allows network reconnaissance
- **RDP**: RDP exposure creates remote access vulnerability
- **SSH**: Open SSH access allows brute-force and unauthorized login attempts

### 6.2 Enabling Firewall Logging

**Action**: Logging was enabled for remaining firewall rules.

**Rules with Logging Enabled**:

| Rule | Purpose |
|------|---------|
| limit-ports | SSH access restricted to IAP addresses |
| default-allow-internal | Internal VPC communication |

**Benefits of Firewall Logging**:
- Creates audit trail of network traffic
- Enables suspicious activity detection
- Supports compliance requirements
- Facilitates incident investigation

![Enabling firewall logging](./images/image%2019.png)


---

## 7. Task 6: Compliance Verification

### 7.1 Running Final Compliance Report

**Action**: PCI DSS 3.2.1 report was re-run to verify remediation effectiveness.

### 7.2 Remediation Results

| Finding | Pre-Remediation Status | Post-Remediation Status |
|---------|----------------------|-------------------------|
| Public bucket ACL | High - Active | <span style="color:green">**Resolved**</span> |
| Open SSH port | High - Active | <span style="color:green">**Resolved**</span> |
| Open RDP port | High - Active | <span style="color:green">**Resolved**</span> |
| Public IP address | High - Active | <span style="color:green">**Resolved**</span> |
| Full API access | Medium - Active | <span style="color:green">**Resolved**</span> |
| Default service account | Medium - Active | <span style="color:green">**Resolved**</span> |
| Secure boot disabled | Medium - Active | <span style="color:green">**Resolved**</span> |
| Firewall logging disabled | Medium - Active | <span style="color:green">**Resolved**</span> |
| Bucket policy only disabled | Medium - Active | <span style="color:green">**Resolved**</span> |

![Remediation Results](./images/confirming%20successfull%20remediation.png)


### 7.3 Remaining Findings

**Note**: The following low severity findings remain and were outside the scope of this remediation:

- VPC Flow logs disabled (lab environment related)
- Primitive roles used (project inheritance issue)
- Egress deny rule not set (organization policy)

---

## 8. Incident Response Summary

### 8.1 Key Achievements

1. **Identification**: Successfully identified all critical vulnerabilities using Security Command Center and PCI DSS compliance reports

2. **Containment**: Isolated affected systems by shutting down compromised VM and revoking public access

3. **Recovery**: Restored clean VM from snapshot and removed compromised system

4. **Remediation**:
   - Secured compute instances
   - Protected storage buckets
   - Hardened firewall rules
   - Enabled logging and monitoring

5. **Verification**: Confirmed remediation through compliance reporting

### 8.2 Security Improvements Implemented

| Area | Improvement |
|------|------------|
| Virtual Machines | Secure Boot enabled, no public IP, appropriate service accounts |
| Storage | Public access removed, uniform access control |
| Networking | Restricted SSH/RDP access, enabled logging |
| Monitoring | Firewall logging activated |
| Compliance | PCI DSS requirements met |

### 8.3 Lessons Learned

1. **Proactive Security**: Regular audits would have identified these vulnerabilities before exploitation
2. **Defense in Depth**: Multiple security layers are essential - network controls alone are insufficient
3. **Logging Importance**: Disabled logging significantly hindered early detection
4. **Least Privilege**: Default service accounts and full API access represent critical risks
5. **Regular Compliance Checks**: Continuous compliance monitoring prevents configuration drift

---

## 9. Recommendations

### 9.1 Immediate Actions

| Action | Priority | Responsibility |
|--------|----------|---------------|
| Implement VPC Flow Logs | High | Cloud Security Team |
| Review IAM permissions | High | Security/IT Team |
| Conduct security awareness training | High | HR/Security |
| Enable additional logging | Medium | Cloud Security Team |

### 9.2 Long-term Improvements

1. **Automated Security Scanning**: Implement continuous vulnerability scanning
2. **Infrastructure as Code**: Use templates with security baselines
3. **Regular Compliance Audits**: Schedule quarterly PCI DSS reviews
4. **Security Monitoring**: Implement 24/7 monitoring with alerting
5. **Incident Response Playbooks**: Document and test response procedures
6. **Data Encryption**: Ensure encryption at rest and in transit

---

## 10. Conclusion

The Cymbal Retail data breach remediation has been successfully completed. All high and medium severity vulnerabilities identified in the initial assessment have been addressed through systematic actions:

- The compromised VM was replaced with a secure instance
- Storage bucket access was restricted and made uniform
- Firewall rules were hardened and logging enabled
- Compliance with PCI DSS 3.2.1 has been restored

These actions have significantly enhanced the security posture of Cymbal Retail's Google Cloud environment. The incident underscores the critical importance of maintaining regular security audits, implementing least privilege access controls, ensuring comprehensive logging, and continuously monitoring for vulnerabilities.

**As a security analyst, it is crucial to maintain regular security audits and implement ongoing monitoring practices for continued protection against evolving threats and vulnerabilities.**

---

## Appendix A: Technical Details

### A.1 Resource Configuration Summary

| Resource | Pre-Remediation | Post-Remediation |
|----------|----------------|------------------|
| VM Instance | cc-app-01 (public IP) | cc-app-02 (no public IP) |
| Secure Boot | Disabled | Enabled |
| Service Account | Default | REDACTED User |
| Storage Bucket | Public access | Private/Uniform |
| SSH Rule | 0.0.0.0/0 | 35.235.240.0/20 |
| RDP Rule | 0.0.0.0/0 | Deleted |
| Firewall Logging | Disabled | Enabled |

### A.2 Tools Used

- **Google Cloud Security Command Center**: Vulnerability identification
- **PCI DSS 3.2.1 Compliance Report**: Compliance assessment
- **Google Cloud Console**: Remediation execution
- **Compute Engine**: VM management
- **Cloud Storage**: Storage access control
- **VPC Firewall**: Network traffic control

---

*Report prepared by: Danladi Galadima - Cloud Security Analyst*  
*Date: 23-06-2026*  
*Classification: Internal Security Document*