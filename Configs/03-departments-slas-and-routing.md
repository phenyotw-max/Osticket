03-departments-slas-and-routing.md







**Departments, SLAs \& Ticket Routing**



To mirror an organized Tier 1 / Tier 2 service desk environment, tickets are segmented by team ownership, governed by Service Level Agreements (SLAs), and automatically routed based on issue category.







&#x20;1. Departments \& Role Structure

Configured functional departments under Admin Panel → Agents → Departments to separate general end-user triage from escalated infrastructure issues:



&#x20;1. Departments \& Role Structure

Configured functional departments under Admin Panel → Agents → Departments to separate general end-user triage from escalated infrastructure issues:



&#x20;Tier 1 – Service Desk

&#x20;  Scope \& Responsibilities: Initial triage, password resets, workstation issues, and basic software support

&#x20;  Default SLA: Standard SLA (24 Hours)

&#x20;Tier 2 – Systems \& Network

&#x20;  Scope \& Responsibilities: Linux server permissions, DNS/network connectivity, and escalated incidents

&#x20;  Default SLA: Priority SLA (8 Hours)

&#x20;Access \& Identity

&#x20;  Scope \& Responsibilities: New user onboarding, account lockouts, and role/permission requests

&#x20;  Default SLA: Standard SLA (24 Hours)

&#x20;Access Control: Configured agent roles and permissions so Tier 1 technicians can view, reply to, and transfer tickets, while administrative configuration changes remain restricted.







&#x20;2. Service Level Agreements (SLAs)

Created tiered SLA plans under Admin Panel → Manage → SLA Plans to track response and resolution targets:



&#x20;Urgent / Critical SLA (2 Hours): Applied to service outages or multi-user disruptions; triggers immediate overdue alerts if unacknowledged.

&#x20;Priority SLA (8 Hours): Applied to escalated technical issues or blocked workflows.

&#x20;Standard SLA (24 Hours): Default grace period for routine requests and general troubleshooting.

&#x20;Alerting: Enabled overdue ticket notifications to alert assigned agents and department managers before an SLA breach occurs.







&#x20;3. Help Topics \& Automated Routing

Configured Help Topics (Admin Panel → Manage → Help Topics) so users selecting a category on the support portal—or tickets matched by email filters—automatically route to the right queue:



&#x20;Account / Password Reset → Routes to Tier 1 – Service Desk | Priority: Normal | SLA: Standard (24h)

&#x20;Network / VPN / DNS Issue → Routes to Tier 2 – Systems \& Network | Priority: High | SLA: Priority (8h)

&#x20;System Outage / Service Down → Routes to Tier 2 – Systems \& Network | Priority: Emergency | SLA: Urgent (2h)







&#x20;4. Canned Responses (Standardized Triage)

Built reusable Canned Responses under Knowledgebase → Canned Responses to speed up initial triage and ensure consistent communication:

&#x20;Initial Acknowledgment \& Info Gathering: Requests OS version, error screenshots, or IP/hostname details when a user submits a vague ticket.

&#x20;Password Reset Confirmation: Provides temporary login steps and enforces password change on next sign-in.

&#x20;Ticket Resolution \& Closure: Summarizes the root cause and fix applied before closing the ticket.



