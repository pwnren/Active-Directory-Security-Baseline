## Active Directory Security Baseline

Enterprise and Segmented OT Environments

# Overview

This repository provides a structured Active Directory hardening baseline designed for enterprise and segmented Operational Technology environments.

The objective is to secure identity infrastructure through:
-	Tiered administrative architecture
-	Protocol hardening
-	Privilege restriction
-	Advanced auditing and DFIR visibility
-	Segmentation aware authentication controls
This baseline aligns with:
-	CIS Microsoft Windows Server Benchmarks
-	Microsoft Security Baselines
-	Purdue Model aligned architectures
________________________________________
# Architecture Model

| Tier   | Scope                  | Examples |
|--------|------------------------|----------|
| Tier 0 | Identity Control Plane | Domain Controllers, Enterprise Admins, KRBTGT |
| Tier 1 | Server Infrastructure  | Member Servers, Application Servers |
| Tier 2 | User and Workstations  | Standard endpoints |
________________________________________
# Enforcement Principles
-	Separate admin accounts per tier
-	No Domain Admin daily usage
-	No cross-tier logons (Tier 2 to Tier 0 prohibited)
-	Dedicated Privileged Access Workstations (PAWs)
-	Block NTLM where possible
-	Restrict lateral movement paths
________________________________________
# Identity and Authentication Hardening
# Protocol Security Controls
-	Enforce Kerberos AES encryption
-	Disable NTLMv1
-	Restrict NTLM authentication
-	Disable SMBv1
-	Require LDAP signing
-	Enforce LDAPS where possible
-	Enable channel binding if supported
-	Disable WDigest credential caching
________________________________________
# Account Security Controls
-	Implement Microsoft LAPS
-	Add privileged users to Protected Users group
-	Disable stale accounts (90+ days)
-	Rotate service account passwords
-	Protect KRBTGT account lifecycle
-	Enforce strong password policy
________________________________________
# Privilege Management
Least Privilege Domain Admin membership control
Role-Based Access Control (RBAC)
-	Just Enough Administration 
-	Just-In-Time elevation where supported
-	Separate service accounts from user accounts
________________________________________
# Administrative Safeguards
-	Monitor AdminSDHolder modifications
-	Audit changes to privileged groups
-	Use PAWs for Tier 0 administration
-	Prevent credential exposure across tiers
________________________________________
# Group Policy Hardening
Password and Lockout Policy
Setting	Baseline
Minimum Password Length	14+ characters
Password History	24
Account Lockout Threshold	3 attempts
Lockout Duration	15+ minutes
Maximum Password Age	60 days
________________________________________
# Advanced Audit Policy Configuration
Enable auditing for:
-	Account Logon
-	Logon and Logoff
-	Account Management
-	Directory Service Changes
-	Privilege Use
-	Detailed Tracking (Event ID 4688)
-	Policy Change
-	Object Access
________________________________________
## Critical Security Event IDs

| Event ID | Description | Detection Use Case |
|----------|------------|-------------------|
| 4624 | Successful logon | Lateral movement tracking |
| 4625 | Failed logon | Brute-force detection |
| 4672 | Special privileges assigned | Privilege escalation |
| 4688 | Process creation | Suspicious execution |
| 4720 | User account created | Unauthorized account creation |
| 4728 | User added to privileged group | Privilege escalation |
| 4732 | Member added to local group | Admin abuse detection |
________________________________________
# Active Directory in Segmented OT Environments
Domain Controller Placement Strategy
-	Full Domain Controllers remain at Level 5
-	Controlled replication to Level 3
-	RODCs for remote plants
-	No direct authentication path from Level 1 or 2
-	Firewall restricts LDAP and Kerberos flows
-	Jump hosts located in Level 3.5 (Industrial DMZ)
________________________________________
# OT Security Controls
-	No shared credentials between IT and OT
-	MFA required for remote administrative access
-	Restricted replication across trust boundaries
-	Dedicated administrative forest if required
-	Authentication flow validation through firewall policy
________________________________________
# Logging and DFIR Integration
-	Forward logs to centralized SIEM
-	Monitor Kerberos ticket anomalies
-	Alert on abnormal admin logons
-	Detect Pass the Hash and Pass the Ticket indicators
-	Enable PowerShell transcription logging
-	Enable command-line auditing
-	Alert on changes to Group Policy Objects


Validate Event ID logging

Confirm SIEM forwarding
