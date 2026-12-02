email-filter-rules.md

 Ticket Filter Rules Configuration

Configured under Admin Panel → Manage → Ticket Filters to automatically triage, route, and prioritize incoming email tickets before manual agent review.

 Ticket Filter Rules Configuration

Configured under Admin Panel → Manage → Ticket Filters to automatically triage, route, and prioritize incoming email tickets before manual agent review.

 Rule 1: Block Auto-Replies & Noise
 Execution Order: 1
 Target Channel: Emails
 Match Condition: Email contains no-reply@ OR Subject contains Out of Office
 Automated Action: Reject Ticket (prevent ticket spam)
 Status: Active

 Rule 2: Critical Outage Triage
 Execution Order: 2
 Target Channel: Emails
 Match Condition: Issue Summary contains outage, server down, or offline
 Automated Actions:
   Priority: Emergency
   Department: Tier 2 – Systems & Network
   Help Topic: System Outage
 Status: Active

 Rule 3: Account Lockout & Password
 Execution Order: 3
 Target Channel: Emails
 Match Condition: Issue Summary contains locked out, password reset, or cannot login
 Automated Actions:
   Priority: High
   Department: Access & Identity
   Help Topic: Account / Password Reset
 Status: Active

 Rule 4: Network & VPN Escalation
 Execution Order: 4
 Target Channel: Emails
 Match Condition: Issue Summary contains VPN, DNS, or no internet
 Automated Actions:
   Priority: High
   Department: Tier 2 – Systems & Network
   Help Topic: Network / VPN / DNS Issue
 Status: Active
