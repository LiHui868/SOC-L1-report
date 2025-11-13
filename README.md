# SOC-L1-report
how to write report


═══════════════════════════════════════════
        ALERT TRIAGE REPORT
═══════════════════════════════════════════

1. ALERT INFORMATION
───────────────────────────────────────────
Alert ID:           ALT-2025-001234
Alert Name:         Unusual VPN Login Location
Severity:           Medium
Triggered Time:     2025-11-13 14:32:15 UTC
Assigned To:        Kris (SOC L1)
Status:             Closed

2. ALERT SUMMARY
───────────────────────────────────────────
User account "john.smith@company.co.nz" logged in via VPN 
from an unusual geographic location (Sydney, Australia) 
that differs from their typical login pattern (Auckland, 
New Zealand).

3. INVESTIGATION DETAILS
───────────────────────────────────────────
Actions Taken:
- Reviewed user's recent login history (past 30 days)
- Checked VPN logs for the specific session
- Contacted user via email to verify login attempt
- Reviewed user's recent travel requests in HR system

Findings:
- User confirmed they are on business trip in Sydney
- Login time matches user's provided travel dates
- No other suspicious activity on the account
- VPN connection used company-issued laptop (verified by device ID)
- No failed login attempts before successful connection

Evidence:
- VPN logs: session ID 78945612
- User confirmation email (received 2025-11-13 15:10)
- HR travel approval: TA-2025-0456
- Device fingerprint matches registered device

4. VERDICT & CLASSIFICATION
───────────────────────────────────────────
Classification:     FALSE POSITIVE
Confidence Level:   High
Threat Level:       None

Justification:
User's login from Sydney was legitimate business travel.
All authentication factors matched expected patterns.
User confirmed the activity. No indicators of compromise.

5. ACTIONS TAKEN
───────────────────────────────────────────
Immediate Actions:
- Verified login with user
- Confirmed travel authorization
- No remediation required

Follow-up Actions:
- None required
- Updated user travel whitelist to include Sydney

6. RECOMMENDATIONS
───────────────────────────────────────────
- Consider implementing automated travel calendar 
  integration to reduce false positives
- User education: remind to notify IT Security before 
  international travel

7. TIMELINE
───────────────────────────────────────────
14:32 - Alert triggered
14:35 - Alert assigned to analyst
14:40 - Initial investigation started
14:55 - User contacted via email
15:10 - User confirmation received
15:20 - Investigation completed
15:25 - Alert closed as False Positive

8. ANALYST NOTES
───────────────────────────────────────────
This is a common false positive for our detection rule.
Recommend tuning the rule to check HR travel calendar
before triggering for known business travel destinations.

═══════════════════════════════════════════
Analyst: Kris
Date: 2025-11-13
Report Time: 15:30 UTC
═══════════════════════════════════════════






True Positive 
═══════════════════════════════════════════
ALERT: Windows RDP Brute Force Attack
VERDICT: TRUE POSITIVE - CONFIRMED THREAT
═══════════════════════════════════════════

EXECUTIVE SUMMARY:
Detected and blocked brute force attack targeting RDP 
service on server WIN-DB-01. Attack originated from 
malicious IP 185.220.101.X (known Tor exit node). 
ESCALATED to IR team for further investigation.

TECHNICAL DETAILS:
- Target: WIN-DB-01 (10.10.50.25)
- Attack Source: 185.220.101.X (Russia)
- Failed Attempts: 1,247 over 15 minutes
- Usernames Targeted: administrator, admin, root, backup
- Attack Pattern: Dictionary-based credential stuffing

INDICATORS OF COMPROMISE:
- Source IP in multiple threat feeds (AbuseIPDB score: 95/100)
- Automated tool signature detected (Hydra/Medusa)
- No legitimate business reason for this traffic

IMMEDIATE ACTIONS TAKEN:
✓ Blocked source IP at firewall (14:45 UTC)
✓ Verified no successful authentications occurred
✓ Alerted server owner
✓ Escalated to Incident Response team

RECOMMENDATIONS:
- Disable RDP internet exposure (move to VPN-only access)
- Implement account lockout policy (5 attempts)
- Enable Network Level Authentication (NLA)
- Deploy MFA for all admin accounts

STATUS: ESCALATED to IR-TEAM-001
RISK LEVEL: HIGH



═══════════════════════════════════════════
        DAILY SOC SHIFT SUMMARY
═══════════════════════════════════════════

Shift Date: 2025-11-13
Shift Time: 08:00 - 16:00 NZDT
Analyst: Kris (SOC L1)

SHIFT STATISTICS:
───────────────────────────────────────────
Total Alerts Reviewed:        45
├─ True Positives:             3
├─ False Positives:           38
├─ Escalated:                  2
└─ Still Investigating:        2

NOTABLE INCIDENTS:
───────────────────────────────────────────
1. [HIGH] RDP Brute Force Attack
   Status: Escalated to IR Team
   Ticket: INC-2025-1234

2. [MEDIUM] Suspicious Email with Malicious Link
   Status: Blocked, user educated
   Ticket: ALT-2025-5678

3. [LOW] Unusual Login Times
   Status: Closed as False Positive
   Ticket: ALT-2025-5690

ONGOING MONITORING:
───────────────────────────────────────────
- Monitoring potential data exfiltration case (ALT-2025-5701)
- Tracking failed VPN authentication spike

SHIFT HANDOVER NOTES:
───────────────────────────────────────────
- Incident INC-2025-1234 needs follow-up by night shift
- Server WIN-DB-01 still under investigation by IR team
- Recommend monitoring for any lateral movement attempts

TEAM COLLABORATION:
───────────────────────────────────────────
- Coordinated with IT Team on firewall rule update
- Briefed incoming shift on active incidents
- Updated detection rule documentation

═══════════════════════════════════════════
