02-email-integration.md



**Email-to-Ticket Integration \& Automation**



To simulate a real-world service desk workflow, osTicket was integrated with one of my lesser used email handles in order to make its setup easier, so incoming support requests automatically convert into tracked tickets and send replies back to users.







&#x20;1. Mail Account \& Security Prep

&#x20;Created a dedicated Gmail inbox (`support-lab@gmail.com`) to handle incoming and outgoing helpdesk mail.

&#x20;Enabled 2-Step Verification on the Google account and generated a 16-character App Password so osTicket can authenticate securely over IMAP and SMTP without storing the main account password.







2\. Inbound \& Outbound Mail Settings (Admin Panel)

Configured the system email under Admin Panel → Emails → Emails:



Incoming Mail (IMAP):

&#x20; Status: Enable

&#x20; Hostname: `imap.gmail.com`

&#x20; Port: `993`

&#x20; Authentication: Basic Authentication (Gmail address + App Password)

&#x20; Fetched Email Folder: `INBOX` (moves processed messages to `Processed` or deletes them to prevent duplicate tickets)

Outgoing Mail (SMTP):

&#x20; Status: Enable

&#x20; Hostname: `smtp.gmail.com`

&#x20; Port: `587` (TLS) 

&#x20; Authentication: Same as Incoming Mail







3\. Automated Polling via Cron Job

Because osTicket only fetches emails automatically when a scheduler triggers it, a local Linux cron job was configured to run `cron.php` every 2 minutes:





sudo crontab -u www-data -e



Then I used this line to immediately pull any tickets that i had straight into osTicket

/2     /usr/bin/php /var/www/html/osticket/api/cron.php

Result: Emails sent to the support address automatically generate a new ticket in the default queue within 2 minutes, and end users receive an automated confirmation email with their ticket number.



4\. Ticket Filters \& Auto-Routing

Configured Ticket Filters (Admin Panel → Manage → Ticket Filters) to triage incoming emails before they reach an agent:



Rule Example (Urgent / Outage Triage):



Match Criteria: Issue Summary / Subject contains down, outage, or locked out



Automated Actions: Set Priority to High, assign to the IT Support department, and apply the System Outage Help Topic.



Noise Filtering: Blocked automated no-reply bounce messages so spam and system notifications do not open unnecessary tickets.



