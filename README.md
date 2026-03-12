# Security-Compliance-Remediation-Plan
A security assessment report evaluating the Field Medical Center's cybersecurity framework, identifying critical gaps in access control, MFA implementation, endpoint protection, and PCI DSS compliance, with risk ratings and remediation recommendations to strengthen the organization's overall security posture.

## Security Gaps
* Least Privilege (AC-6): Access control policies do not enforce the principle of least privilege
* Multifactor Authentication: MFA is not implemented across the organization
* Outdated Systems: End-of-life systems remain in the network topology
* PCI DSS Non-Compliance: Outdated firewall, missing antivirus, and unchanged vendor defaults on POS systems
* Weak Endpoint Protection: Several workstations lack licensed antivirus solutions

## Risk Ratings
* AC-6 Least Privilege- High
* CA-5 Plans of Action & Milestone(POA&M)- Moderate
* CA-7 Continuous Monitoring- High
* RA-3 Risk Assessment- High
* RA-7 Risk Response- High

## Remediation Plans
* Role-Based Access Control (RBAC) and Privileged Access Management (PAM)
* POA&M tracking with deadlines and patch management integration
* SIEM and SOAR deployment for continuous monitoring
* Six-step risk assessment methodology
* Risk response decision framework (avoid / accept / transfer / mitigate)

## PCI DSS Policy
* Firewall – Replace end-of-life firewall; enforce proper configuration (IT Engineers)
* Vendor Defaults – Remove all default credentials/settings before network onboarding (System Administrators)
* Antivirus / Endpoint Protection – Deploy real-time AV on all POS stations with logging (Security Engineering Team)

Additional policy requirements cover employee training, third-party compliance, AES-256 encryption for cardholder data, and a periodic policy review cycle.

## Frameworks
* NIST 800-53
* FISMA – Federal Information Security Modernization Act
* PCI DSS – Payment Card Industry Data Security Standard
