# Tiered Administration Model – Quick Reference

------------------------------------------------------------
TIERED ADMINISTRATIVE ARCHITECTURE OVERVIEW
------------------------------------------------------------

Tier 0  | Identity Control Plane
        | Domain Controllers
        | Enterprise Admins
        | KRBTGT
        | Forest / Domain Configuration
        | Highly privileged security groups

Tier 1  | Server Infrastructure
        | Member Servers
        | Application Servers
        | Infrastructure Services
        | Server Admin Accounts

Tier 2  | User and Workstations
        | Standard Endpoints
        | Helpdesk Accounts
        | User Sessions
        | Non-privileged administrative roles

------------------------------------------------------------
SECURITY ENFORCEMENT RULES
------------------------------------------------------------

- Separate admin accounts per tier
- No cross-tier logons (Tier 2 -> Tier 0 prohibited)
- No daily usage of Domain Admin accounts
- Use Privileged Access Workstations (PAWs) for Tier 0
- Prevent credential exposure across tiers
- Block lateral movement pathways

------------------------------------------------------------
RISK MODEL
------------------------------------------------------------

If Tier 0 is compromised:
- Entire domain and forest integrity is lost

If Tier 1 is compromised:
- Server-level persistence possible
- Potential pivot to Tier 0 if controls fail

If Tier 2 is compromised:
- User-level compromise
- Lateral movement risk
- Credential harvesting risk

------------------------------------------------------------
PRINCIPLE
------------------------------------------------------------

Protect Tier 0 at all costs.
Enforce isolation technically, not just by policy.
Identity is the security control plane.
