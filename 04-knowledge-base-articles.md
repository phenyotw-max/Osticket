04-knowledge-base-articles.md



Taking what I've learned from my time studying A+ , i found that have a well documented knowledge base and Frequently asked question(FAQ) make solving tickets exponentially easier for those who will come after you, hence I felt really happy making this as id know that in a real work environment it would help those who would come after me.



I chose to structure it in the format of problem/solution, so that user can identify whatever problem they may be facing and then look at the solution under it so to see how it can be fixed.



**Scenario** 1: Locked labuser account preventing login

&#x09;Linux:  Why This Happens \& Where It Stems From



On a Linux system, a user account like labuser typically gets locked or blocked from logging in for a few everyday reasons:



&#x20;Expired password: Password aging policies (chage) force a reset after a set number of days, and the user hasn't updated it.

&#x20;Account lock (passwd -l / usermod -L): An admin locked the account manually, or failed login attempts triggered a lock policy.

&#x20;Expired account date: The account itself has an expiration date in the past.



In real helpdesk work, a Tier 1/2 tech handles this by checking the account status first, unlocking or resetting the password as needed, and confirming the user can sign back in—clean, standard admin commands that don't raise eyebrows.







&#x20;Step-by-Step Resolution (labuser Locked Out)



1\. Check the account and password status

Run this to see if the account is locked, expired, or has an expired password:



Cli

sudo passwd -S labuser

sudo chage -l labuser





Look for L (locked) in passwd -S or a past date under Password expires / Account expires in chage -l.



2\. Unlock the account (if locked)

If the account shows as locked, unlock it:



Cli

sudo usermod -U labuser





(Alternatively, sudo passwd -u labuser unlocks the password hash.)



3\. Reset the password and/or clear expiration

Set a fresh password for labuser:



Cli

sudo passwd labuser



If password aging was blocking login, extend or reset the max password age (for example, to 90 days):

Cli

sudo chage -M 90 labuser



(If the account itself had an expiration date in the past, clear it with sudo chage -E -1 labuser.)



4\. Verify the account can log in

Check status again to confirm it's no longer locked (P usually indicates a usable password):



Cli

sudo passwd -S labuser



Test switching to the user or have labuser log in and confirm access is restored before closing the ticket.



&#x09;Windows:  Why This Happens \& Where It Stems From



On Windows, a local or domain user account typically gets locked out because of repeated failed sign-in attempts (such as a mistyped password after a password change), a cached credential mismatch after a password reset, or an account policy setting that disables or expires the account.



A helpdesk technician with about a year of experience resolves this by checking the account status first, unlocking or clearing the lockout state, and verifying sign-in using standard built-in Windows tools (net user, Get-ADUser if on a domain, or lusrmgr.msc on supported Windows editions).







&#x20;Step-by-Step Resolution (Windows Account Lockout)



1\. Check the account status:



Open Command Prompt or PowerShell as Administrator and inspect the user account details:

net user labuser

Look at Account active (Yes or No) and check whether sign-in is blocked or failing due to a bad password.

Verification: The command outputs the account profile for labuser without an error such as The user name could not be found.





2\. Enable or reset the password if needed:



If the account is inactive or the user cannot remember their password, set a new password and ensure the account is active:

net user labuser 

net user labuser /active:yes

Type the new password when prompted, then confirm it.

Verification: Running net user labuser again shows Account active set to Yes and no syntax or access errors occurred.





3\. Check domain lockouts if part of Active Directory:



If the Windows VM is joined to an Active Directory domain rather than using a standalone local account, check and unlock the domain account from an elevated session with RSAT/AD tools if applicable:

Get-ADUser -Identity labuser -Properties LockedOut

Unlock-ADAccount -Identity labuser

Verification: Get-ADUser -Identity labuser -Properties LockedOut returns LockedOut : False.





4\. Test login and confirm access:



Have the user sign in on the Windows VM (or test the session/credential prompt) with the updated credentials and confirm they reach the desktop or requested resource cleanly before closing the ticket.

Verification: The user logs in successfully without a lockout or invalid-credential prompt.





**Scenario** 2: Stopped cron service halting scheduled jobs

&#x09;Linux: Why This Happens \& Where It Stems From



On Linux, scheduled tasks (like backups, log rotation, or email-to-ticket fetching in osTicket) rely on the cron daemon (cron on Ubuntu/Debian or crond on RHEL/CentOS). When it stops running, scheduled jobs pile up or simply do not execute on time.



Common causes include:



&#x20;Manual stop or maintenance: Someone stopped the service during troubleshooting or system updates and forgot to start it back up.

&#x20;Crash or failed unit: A configuration issue or unexpected daemon exit left the service inactive.

&#x20;Disabled at boot: The service was disabled so it did not start after a VM reboot.



A technician with around a year of experience resolves this by checking service status, starting/enabling the daemon, and confirming scheduled execution resumes—standard systemctl and log checks that fit right into normal sysadmin work.







&#x20;Step-by-Step Resolution (Stopped cron Service on Linux)



1\. Check the cron service status:



Connect over SSH and inspect whether the scheduler daemon is active:

sudo systemctl status cron

(On RHEL-based distros, use sudo systemctl status crond if cron is not found.)

Verification: Look for active (running) in the status output; if it says inactive (dead) or failed, the service is stopped.





2\. Start and enable the cron service:



Start the daemon immediately and ensure it starts automatically on future reboots:

sudo systemctl start cron

sudo systemctl enable cron

Verification: Run sudo systemctl is-active cron and sudo systemctl is-enabled cron—both should return active and enabled.





3\. Verify scheduled jobs are running:



Check recent cron log entries or confirm your specific job runs as expected:

grep CRON /var/log/syslog | tail -n 10

(If your distro uses journald instead of /var/log/syslog, run sudo journalctl -u cron -n 10.)

Verification: Recent CRON entries appear with current timestamps, and your scheduled task or ticket fetch executes normally.







&#x09;Windows: Why This Happens \& Where It Stems From



On Windows, automated jobs (like backup scripts, log cleanups, or scheduled polling scripts) rely on the Task Scheduler service (Schedule) and the individual task entry inside Task Scheduler. When automated jobs suddenly stop running, it usually stems from one of three everyday issues:



&#x20;Disabled scheduled task: An admin or troubleshooting script disabled the specific task during maintenance and forgot to re-enable it.

&#x20;Stopped underlying service: A dependent Windows service required by the job was stopped manually or failed to start after a reboot.

&#x20;Stale or expired credentials: The task was configured to run under a service or user account whose password recently changed or expired.



A technician with around a year of experience resolves this using standard PowerShell or Command Prompt commands (Get-ScheduledTask, Enable-ScheduledTask, Get-Service, Start-Service) to inspect the state, bring the task or service back online, and trigger a test run.







&#x20;Step-by-Step Resolution (Windows Scheduled Task or Service)



1\. Check the scheduled task status

Open PowerShell as Administrator and check the state of the task (replace <TaskName> with your lab task name, or omit -TaskName to list all tasks):

powershell

Get-ScheduledTask -TaskName "<TaskName>" | Select-Object TaskName, State



Look at the State column—if it shows Disabled, the task will not trigger on schedule.

Verification: PowerShell displays the task's current state (Ready, Running, or Disabled) without a No MSFT\_ScheduledTask objects found error.



2\. Enable the task and check its last run result



If the task is disabled, re-enable it and inspect its history/exit code:

powershell

Enable-ScheduledTask -TaskName "<TaskName>"

Get-ScheduledTaskInfo -TaskName "<TaskName>" | Select-Object LastRunTime, LastTaskResult, NextRunTime



A LastTaskResult of 0 indicates success; a non-zero code (such as 267011 or 2147943726) points to an unrun task or credential failure.

Verification: Get-ScheduledTask shows the state as Ready, and NextRunTime displays an upcoming timestamp.



3\. Verify the underlying Windows service is running

Check that the Task Scheduler service (Schedule)—and any specific service your job depends on—is active and set to start automatically:

powershell

Get-Service -Name "Schedule" | Select-Object Name, Status, StartType



If your job relies on a separate background service that was stopped (for example <ServiceName>), start it and set its startup type to automatic:

powershell

Set-Service -Name "<ServiceName>" -StartupType Automatic

Start-Service -Name "<ServiceName>"



Verification: Get-Service reports Status as Running and StartType as Automatic.



4\. Trigger a manual test run and confirm execution



Force the scheduled task to run immediately so you do not have to wait for the next timer interval:

powershell

Start-ScheduledTask -TaskName "<TaskName>"

Get-ScheduledTaskInfo -TaskName "<TaskName>" | Select-Object LastRunTime, LastTaskResult



Verification: LastRunTime updates to the current time and LastTaskResult returns 0 before you close the ticket.





**Scenario** 3: Restricted permissions (000) on /srv/team\_share and /srv/team\_share/report.txt causing Permission denied

&#x09;Linux: Why This Happens \& Where It Stems From



When /srv/team\_share or /srv/team\_share/report.txt has 000 permissions (-), nobody—not even the file's owner or group—has read, write, or execute access to it (root can still read/write, and sudo is needed for changes).



In day-to-day Linux support, this usually happens because of:



&#x20;An overly aggressive chmod command: Someone ran chmod 000 (or chmod -R 000) to lock down a file or folder temporarily and forgot to revert it.

&#x20;A botched deployment or cleanup script: A script reset permissions on a shared folder without setting proper group or user access afterward.

&#x20;Folder vs. file confusion: On Linux, a directory needs execute (x) permission so users can traverse into it and read files inside, while files need read/write (r/w) permissions.



A technician with around a year of experience resolves this by checking current permissions and ownership first, restoring sensible permissions on both the directory and the file, and confirming the user can read or edit report.txt.







&#x20;Step-by-Step Resolution (000 Permissions on /srv/team\_share)



1\. Inspect current permissions and ownership:



Connect over SSH and check the current mode and owner/group on both the folder and the file:

ls -ld /srv/team\_share

ls -l /srv/team\_share/report.txt

Verification: Both commands output permission strings and ownership details; - confirms 000 permissions are set.





2\. Restore directory and file permissions:



Apply standard directory permissions (755 for owner read/write/execute and group/others read/execute, or 775 if a shared team group needs write access) and file permissions (644 for owner read/write and group/others read, or 664 for group write):

sudo chmod 755 /srv/team\_share

sudo chmod 644 /srv/team\_share/report.txt

(If a team group owns the folder and needs to edit report.txt, use sudo chmod 775 /srv/team\_share and sudo chmod 664 /srv/team\_share/report.txt.)

Verification: Running ls -ld /srv/team\_share and ls -l /srv/team\_share/report.txt shows drwxr-xr-x (or drwxrwxr-x) and -rw-r--r-- (or -rw-rw-r--) instead of -.





3\. Verify ownership if needed:



Confirm the right user and group own the shared directory and file:

sudo chown -R root:team\_share\_group /srv/team\_share (adjust user/group to match your lab setup)

Verification: ls -ld /srv/team\_share /srv/team\_share/report.txt displays the expected owner and group names.





4\. Test access as the affected user:



Switch to the affected user account (or test from that session) and verify listing and reading report.txt:

su - labuser -c "ls -la /srv/team\_share \&\& head -n 5 /srv/team\_share/report.txt"

Verification: The command lists /srv/team\_share and prints the contents of report.txt without a Permission denied error.







&#x09;Windows: Why This Happens \& Where It Stems From



On Windows, when a user cannot access a shared folder or file and sees an "Access is denied" error, it usually stems from a few everyday permission issues:



&#x20;Explicitly denied permissions: Someone set a Deny entry on the folder or file (for example, denying Read or Write to everyone or a specific user), which overrides any Allow permission.

&#x20;Broken inheritance or restricted ACL: Permissions on the file or folder were stripped back or inheritance was turned off without granting the user/group access.

&#x20;Share vs. NTFS mismatch: A network share allows access, but the underlying NTFS folder permissions block the user—or vice versa.



A technician with around a year of experience handles this by checking effective permissions (icacls), removing blocking entries or restoring standard access, and testing read/write access on the file.







&#x20;Step-by-Step Resolution (Restricted File/Folder Access on Windows)



1\. Check current permissions on the folder and file:



Open PowerShell or Command Prompt as Administrator and inspect the Access Control List (ACL) on the target folder and file (replace <FolderPath> and <FilePath> with your lab paths):

icacls "<FolderPath>"

icacls "<FilePath>"

Verification: Both commands print permission entries (such as (OI)(CI)(F) or (R)) without an error like The system cannot find the file specified.





2\. Remove any blocking Deny entries or reset inheritance:



If a Deny entry is blocking access or permissions were heavily altered, re-enable inheritance and grant the user or group standard access:

icacls "<FolderPath>" /inheritance:e

icacls "<FolderPath>" /grant:r "labuser:(OI)(CI)(M)"

icacls "<FilePath>" /grant:r "labuser:M"

(Use (OI)(CI)(R) and :R instead of M if the user should only read and not modify.)

Verification: Running icacls "<FolderPath>" and icacls "<FilePath>" shows labuser listed with M (Modify) or R (Read) and no Deny rule blocking them.





3\. Check share permissions if accessed over the network:



If the user connects over an SMB/network share (\\\\<ServerOrVM>\\<ShareName>), check the share's permissions as well:

Get-SmbShareAccess -Name "<ShareName>"

If labuser (or their group) lacks access on the share, grant it:

Grant-SmbShareAccess -Name "<ShareName>" -AccountName "labuser" -AccessRight Change -Force

Verification: Get-SmbShareAccess -Name "<ShareName>" lists labuser with Change (or Read) access allowed.





4\. Verify file access as the user:



Test opening or reading the file in the user's session or via a quick check:

Get-Content -Path "<FilePath>" -TotalCount 5

Verification: The first lines of the file display cleanly with no Access to the path is denied error before you close the ticket.



**Scenario** 4: Background yes process driving high CPU usage

&#x09;Linux: Why This Happens \& Where It Stems From



On Linux, the yes command continuously outputs a string (by default y) in a tight loop until stopped. Because it runs as fast as the CPU allows without sleeping, a single background yes process can peg a CPU core at near 100% utilization.



In day-to-day support or fault-injection labs, this usually happens because of:



&#x20;An interactive prompt script left running in the background: Someone started yes (for example, yes | apt ... or yes > /dev/null \&) to auto-answer prompts or test CPU load and left it running.

&#x20;A runaway loop or test script: A shell script or loop accidentally spawned a background yes process without piping to a finite command like head.



A helpdesk or junior sysadmin handles this cleanly by identifying the exact process ID (PID), stopping it safely, and verifying CPU usage returns to normal.







&#x20;Step-by-Step Resolution (Background yes Process High CPU)



1\. Identify the running yes process and its PID:



Connect over SSH and check active yes processes along with their CPU usage and process IDs:

ps -eo pid,ppid,user,%cpu,%mem,cmd | grep -E "\[y]es|PID"

Verification: The command lists matching process rows showing the PID and high %CPU value; if nothing appears, no yes process is currently running.





2\. Terminate the process cleanly:



Stop the runaway process using its PID (or pkill if multiple yes instances belong to the test):

sudo kill <PID>

(If <PID> does not exit within a couple of seconds, force-stop it with sudo kill -9 <PID>.)

Verification: Re-running ps -eo pid,ppid,user,%cpu,%mem,cmd | grep "\[y]es" returns no output.





3\. Confirm CPU utilization drops back to normal:



Check current load averages and top CPU consumers:

uptime

ps -eo pid,user,%cpu,comm --sort=-%cpu | head -n 6

Verification: yes no longer appears in the top CPU list, and CPU usage or load average trends downward.







&#x09;Windows: Why This Happens \& Where It Stems From



On Windows, a background process driving high CPU usage typically happens when a script, loop, or service gets stuck consuming processor cycles without yielding. Common culprits include:



&#x20;Runaway script or loop: A PowerShell/Command Prompt loop, test script, or continuous workload left running in the background.

&#x20;Stuck background app or service: A desktop app, updater, or service hanging while indexing, compiling, or retrying a failed operation.



A helpdesk technician with around a year of experience resolves this using built-in Windows tools (Get-Process, Stop-Process, or taskkill) to pinpoint the process, stop it safely, and verify that CPU utilization settles back down.







&#x20;Step-by-Step Resolution (Background Process High CPU on Windows)



1\. Identify the high-CPU process and its PID:



Open PowerShell as Administrator and list the top CPU-consuming processes along with their Process IDs (Id):

Get-Process | Sort-Object CPU -Descending | Select-Object -First 8 Name, Id, CPU, WorkingSet

Verification: PowerShell prints a table of processes with Name and Id (PID) values; spot the background process or script hogging CPU.





2\. Stop the offending process:



End the process using its Id (replace <PID> with the target process ID):

Stop-Process -Id <PID> -Force

(If you want to stop all instances of a specific process name such as powershell or a test script host, verify the name carefully first before running Stop-Process -Name "<ProcessName>" -Force.)

Verification: Re-running Get-Process -Id <PID> -ErrorAction SilentlyContinue returns no output, confirming the process is gone.





3\. Confirm CPU usage returns to normal:



Check current processor load across cores in PowerShell:

Get-CimInstance Win32\_Processor | Select-Object Name, LoadPercentage

Verification: LoadPercentage drops to a normal idle or light-load level and the offending process no longer appears in your top CPU list.



**Scenario** 5: Incorrect 127.0.0.99 intranet.local mapping in /etc/hosts breaking name resolution

&#x09;Linux: Why This Happens \& Where It Stems From



On Linux, /etc/hosts is checked before DNS for local hostnames. A bad entry like 127.0.0.99 intranet.local points intranet.local to a non-standard local address instead of the real server IP (or DNS), causing connection timeouts, refused connections, or requests hitting the wrong host.



In day-to-day support or lab fault injection, this happens when:



&#x20;A stale test or staging override is left behind: Someone adds a temporary hostname mapping during local testing and forgets to remove or update it.

&#x20;A typo or wrong IP is entered: A manual edit or script writes the wrong IP address next to intranet.local.



A technician with around a year of experience resolves this by inspecting /etc/hosts, removing or fixing the bad 127.0.0.99 line cleanly, and verifying that intranet.local resolves and responds as expected.







&#x20;Step-by-Step Resolution (Bad 127.0.0.99 intranet.local Entry in /etc/hosts)



1\. Inspect /etc/hosts and test current resolution:



Connect over SSH and check /etc/hosts along with how intranet.local currently resolves:

grep -n "intranet.local" /etc/hosts

getent hosts intranet.local

Verification: The first command shows the line number and entry containing 127.0.0.99 intranet.local, and getent hosts confirms it resolves to 127.0.0.99.





2\. Back up and remove or fix the bad entry:



Make a quick backup of /etc/hosts, then remove the 127.0.0.99 line (or update it if you use a static lab IP for intranet.local):

sudo cp /etc/hosts /etc/hosts.bak

sudo sed -i '/127\\.0\\.0\\.99\[\[:space:]]\\+intranet\\.local/d' /etc/hosts

(If your lab maps intranet.local to a specific server IP in /etc/hosts, add or update that line cleanly instead—for example, echo "<Server-IP> intranet.local" | sudo tee -a /etc/hosts.)

Verification: Running grep "intranet.local" /etc/hosts shows no 127.0.0.99 entry (or only your intended IP mapping).





3\. Verify hostname resolution and connectivity:



Check that intranet.local now resolves properly and reaches the target service:

getent hosts intranet.local

ping -c 3 intranet.local

Verification: getent hosts intranet.local returns the expected IP address instead of 127.0.0.99, and ping replies without pointing to a dead local address.





&#x09;Windows:On Windows, the local hosts file (C:\\Windows\\System32\\drivers\\etc\\hosts) overrides DNS lookups for matching hostnames. A bad entry—such as 127.0.0.99 intranet.local—points intranet.local to the wrong IP address, causing failed connections, timeouts, or requests hitting the wrong target.



Common reasons this happens in day-to-day support or lab Scenarios include:



&#x20;Leftover test or lab overrides: Someone added a temporary hostname mapping during testing and did not remove or update it.

&#x20;Typo or wrong IP assignment: A manual edit or script wrote an incorrect IP address next to intranet.local.

&#x20;Stale DNS cache: Even after fixing the hosts file, Windows may still hold onto an older cached resolution briefly.



A technician with around a year of experience resolves this using standard Windows commands (findstr, PowerShell, Resolve-DnsName / ping, and ipconfig /flushdns) to locate the bad entry, clean it up safely, and verify name resolution.







&#x20;Step-by-Step Resolution (Bad hosts Entry for intranet.local on Windows)



1\. Check the hosts file and test current resolution:



Open PowerShell or Command Prompt as Administrator and search the hosts file for intranet.local:

findstr /i "intranet.local" C:\\Windows\\System32\\drivers\\etc\\hosts

Test how Windows currently resolves the name:

ping -n 2 intranet.local

Verification: findstr displays any line containing intranet.local, and ping shows which IP address Windows is currently resolving it to.





2\. Back up and remove or update the bad entry:



Create a backup copy of hosts before editing it:

copy C:\\Windows\\System32\\drivers\\etc\\hosts C:\\Windows\\System32\\drivers\\etc\\hosts.bak

Remove the bad line (for example, one containing 127.0.0.99 or intranet.local) using PowerShell:

(Get-Content C:\\Windows\\System32\\drivers\\etc\\hosts) | Where-Object { $\_ -notmatch 'intranet\\.local' } | Set-Content C:\\Windows\\System32\\drivers\\etc\\hosts

(If your lab requires a valid static mapping for intranet.local, add it cleanly afterward with Add-Content -Path C:\\Windows\\System32\\drivers\\etc\\hosts -Value "<Server-IP> intranet.local".)

Verification: Running findstr /i "intranet.local" C:\\Windows\\System32\\drivers\\etc\\hosts returns no bad entry (or only your intended IP mapping).





3\. Flush DNS cache and verify resolution:



Clear the Windows DNS resolver cache and test intranet.local again:

ipconfig /flushdns

ping -n 3 intranet.local

Verification: ipconfig /flushdns reports Successfully flushed the DNS Resolver Cache, and ping resolves to the expected IP address or DNS target without hitting the wrong address.





&#x20;tickets:



And based on the Ticket heres how each would sound from the user:



Hey IT, the Ubuntu VM has high CPU usage. Investigate active processes (hint: PID 35252 started).

Hello Support, our automated background tasks stopped running on the Ubuntu box since this morning. Can someone inspect the system services and get it back up?

Hi Helpdesk, nobody can open or list files inside /srv/team\_share anymore. We get Permission Denied immediately. Please restore standard read/write access.

Hi IT Support,

Hi Support, whenever we try to reach intranet.local from this machine it refuses to connect or points to the wrong address. Please troubleshoot name resolution.

I forgot the password for user "testuser" on this Ubuntu VM and cannot log in. Please reset or unlock the account.









