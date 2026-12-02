01-installation-and-stack.md



**Tech Stack:**



Host \& OS: Ubuntu Server (virtualized lab environment)

Ticketing Platform: osTicket

Web Server: Apache (`apache2`)

Database: MariaDB (`mariadb-server`)

Scripting / Runtime: PHP (`php` + required extensions)

Mail Integration: IMAP/SMTP with Gmail (email-to-ticket fetching)







**Installation Summary**



1\. System \& Web Stack

Updated package lists and installed Apache, MariaDB, and PHP along with the core modules needed by osTicket:



sudo apt update \&\& sudo apt upgrade -y

sudo apt install apache2 mariadb-server php libapache2-mod-php php-mysql php-imap php-xml php-mbstring php-intl php-gd php-curl unzip -y



2\. Database Setup:



Secured the database and created a dedicated database and user for osTicket:

sudo mysql\_secure\_installation

sudo mysql -u root -p



&#x09;SQL

&#x09;CREATE DATABASE osticket\_db CHARACTER SET utf8mb4 COLLATE utf8mb4\_unicode\_ci;

&#x09;CREATE USER 'osticket\_user'@'localhost' IDENTIFIED BY 'StrongPasswordHere';

&#x09;GRANT ALL PRIVILEGES ON osticket\_db. TO 'osticket\_user'@'localhost';

&#x09;FLUSH PRIVILEGES;

&#x09;EXIT;



3\. osTicket Deployment:

Downloaded the latest osTicket release, extracted it into the web root,set up ost-config.php. and adjusted file permissions for Apache:



cd /tmp

wget <osticket-release-url>.zip

unzip <osticket-release-archive>.zip -d osticket

sudo cp -r osticket/upload/ /var/www/html/osticket/

sudo cp /var/www/html/osticket/include/ost-sampleconfig.php /var/www/html/osticket/include/ost-config.php

sudo chown -R www-data:www-data /var/www/html/osticket/



enable rewrite and restarted Apache before finishing setup in the browser:

sudo a2enmod rewrite

sudo systemctl restart apache2



4\. Mail and Automation:

Configured outbound SMTP and inbound IMAP settings inside the osTicket admin panel using a dedicated Gmail account and app password.



Set up scheduled polling (cron.php / rcron.php) so incoming support emails automatically convert into ticket



5\. Auto break Scripts



\#!/usr/bin/env bash

set -euo pipefail



SCENARIO="${1:-}"

LAB\_USER="labuser"

SHARE\_DIR="/srv/team\_share"

REPORT\_FILE="/srv/team\_share/report.txt"

HOSTS\_FILE="/etc/hosts"



case "$SCENARIO" in

&#x20; 1)

&#x20;   echo "\[\*] Scenario 1: Locking ${LAB\_USER} account..."

&#x20;   id "$LAB\_USER" >/dev/null 2>\&1 || sudo useradd -m -s /bin/bash "$LAB\_USER"

&#x20;   sudo usermod -L "$LAB\_USER"

&#x20;   sudo chage -E 2020-01-01 "$LAB\_USER"

&#x20;   echo "\[+] Done. ${LAB\_USER} is locked and expired."

&#x20;   ;;



&#x20; 2)

&#x20;   echo "\[\*] Scenario 2: Stopping cron service..."

&#x20;   sudo systemctl stop cron

&#x20;   echo "\[+] Done. cron service stopped."

&#x20;   ;;



&#x20; 3)

&#x20;   echo "\[\*] Scenario 3: Setting 000 permissions on ${SHARE\_DIR} and ${REPORT\_FILE}..."

&#x20;   sudo mkdir -p "$SHARE\_DIR"

&#x20;   echo "Quarterly status report - lab test data" | sudo tee "$REPORT\_FILE" >/dev/null

&#x20;   sudo chmod 000 "$REPORT\_FILE"

&#x20;   sudo chmod 000 "$SHARE\_DIR"

&#x20;   echo "\[+] Done. Permissions set to 000."

&#x20;   ;;



&#x20; 4)

&#x20;   echo "\[\*] Scenario 4: Starting background 'yes' CPU load..."

&#x20;   nohup yes > /dev/null 2>\&1 \&

&#x20;   echo "\[+] Done. Background 'yes' process started (PID: $!)."

&#x20;   ;;



&#x20; 5)

&#x20;   echo "\[\*] Scenario 5: Injecting bad 127.0.0.99 intranet.local entry into ${HOSTS\_FILE}..."

&#x20;   sudo cp "$HOSTS\_FILE" "${HOSTS\_FILE}.bak.lab"

&#x20;   sudo sed -i '/intranet\\.local/d' "$HOSTS\_FILE"

&#x20;   echo "127.0.0.99 intranet.local" | sudo tee -a "$HOSTS\_FILE" >/dev/null

&#x20;   echo "\[+] Done. Bad hosts entry added."

&#x20;   ;;



&#x20; reset)

&#x20;   echo "\[\*] Resetting lab fault states..."

&#x20;   sudo pkill -f "^yes" 2>/dev/null || true

&#x20;   sudo systemctl start cron 2>/dev/null || true

&#x20;   if id "$LAB\_USER" >/dev/null 2>\&1; then

&#x20;     sudo usermod -U "$LAB\_USER" 2>/dev/null || true

&#x20;     sudo chage -E -1 "$LAB\_USER" 2>/dev/null || true

&#x20;   fi

&#x20;   if \[ -d "$SHARE\_DIR" ]; then

&#x20;     sudo chmod 755 "$SHARE\_DIR"

&#x20;     \[ -f "$REPORT\_FILE" ] \&\& sudo chmod 644 "$REPORT\_FILE"

&#x20;   fi

&#x20;   if \[ -f "${HOSTS\_FILE}.bak.lab" ]; then

&#x20;     sudo mv "${HOSTS\_FILE}.bak.lab" "$HOSTS\_FILE"

&#x20;   else

&#x20;     sudo sed -i '/127\\.0\\.0\\.99\[\[:space:]]\\+intranet\\.local/d' "$HOSTS\_FILE"

&#x20;   fi

&#x20;   echo "\[+] Reset complete."

&#x20;   ;;



&#x20; \*)

&#x20;   echo "Usage: $0 {1|2|3|4|5|reset}"

&#x20;   echo "  1 - Lock ${LAB\_USER} account"

&#x20;   echo "  2 - Stop cron service"

&#x20;   echo "  3 - Set 000 permissions on ${SHARE\_DIR} and report.txt"

&#x20;   echo "  4 - Spawn background 'yes' high-CPU process"

&#x20;   echo "  5 - Add 127.0.0.99 intranet.local to /etc/hosts"

&#x20;   echo "  reset - Revert lab fault changes"

&#x20;   exit 1

&#x20;   ;;

esac



&#x09;for specific Scenes; .\\Break-WindowsVM.ps1 -Scenario 4



Windows Version 


@echo off

setlocal EnableDelayedExpansion



set "SCENARIO=%\~1"

set "LABUSER=labuser"

set "TASKNAME=LabScheduledJob"

set "SHAREDIR=C:\\LabShare"

set "REPORTFILE=C:\\LabShare\\report.txt"

set "HOSTSFILE=%windir%\\System32\\drivers\\etc\\hosts"



if "%SCENARIO%"=="" goto :usage



if /i "%SCENARIO%"=="1" (

&#x20;   echo \[\*] Scenario 1: Disabling local user %LABUSER%...

&#x20;   net user %LABUSER% >nul 2>\&1 || net user %LABUSER% TempPass!123 /add

&#x20;   net user %LABUSER% /active:no

&#x20;   echo \[+] Done. %LABUSER% is disabled.

&#x20;   goto :end

)



if /i "%SCENARIO%"=="2" (

&#x20;   echo \[\*] Scenario 2: Disabling scheduled task %TASKNAME%...

&#x20;   schtasks /query /tn "%TASKNAME%" >nul 2>\&1 || schtasks /create /tn "%TASKNAME%" /tr "cmd /c echo Lab job ran" /sc once /st 23:59 /f >nul 2>\&1

&#x20;   schtasks /change /tn "%TASKNAME%" /disable

&#x20;   echo \[+] Done. Scheduled task %TASKNAME% is disabled.

&#x20;   goto :end

)



if /i "%SCENARIO%"=="3" (

&#x20;   echo \[\*] Scenario 3: Denying access on %SHAREDIR% and %REPORTFILE%...

&#x20;   if not exist "%SHAREDIR%" mkdir "%SHAREDIR%"

&#x20;   echo Lab report content>"%REPORTFILE%"

&#x20;   icacls "%SHAREDIR%" /deny "%USERNAME%:(OI)(CI)(R)" >nul

&#x20;   icacls "%REPORTFILE%" /deny "%USERNAME%:(R)" >nul

&#x20;   echo \[+] Done. Deny permission applied for %USERNAME%.

&#x20;   goto :end

)



if /i "%SCENARIO%"=="4" (

&#x20;   echo \[\*] Scenario 4: Starting background high-CPU loop...

&#x20;   start /b cmd /c "for /l %%x in (1,0,2) do set /a a=12345\*67890 >nul"

&#x20;   echo \[+] Done. Background CPU loop started.

&#x20;   goto :end

)



if /i "%SCENARIO%"=="5" (

&#x20;   echo \[\*] Scenario 5: Adding 127.0.0.99 intranet.local to hosts file...

&#x20;   copy /y "%HOSTSFILE%" "%HOSTSFILE%.labbak" >nul

&#x20;   findstr /v /i "intranet.local" "%HOSTSFILE%.labbak" > "%HOSTSFILE%"

&#x20;   echo 127.0.0.99 intranet.local>>"%HOSTSFILE%"

&#x20;   ipconfig /flushdns >nul

&#x20;   echo \[+] Done. Bad hosts entry added and DNS cache flushed.

&#x20;   goto :end

)



if /i "%SCENARIO%"=="reset" (

&#x20;   echo \[\*] Resetting Windows lab fault states...

&#x20;   taskkill /f /fi "WINDOWTITLE eq LabCpuHog\*" >nul 2>\&1

&#x20;   for /f "tokens=2" %%p in ('wmic process where "name='cmd.exe' and commandline like '%%12345\*67890%%'" get processid 2^>nul ^| findstr /r "\[0-9]"') do taskkill /f /pid %%p >nul 2>\&1

&#x20;   schtasks /change /tn "%TASKNAME%" /enable >nul 2>\&1

&#x20;   net user %LABUSER% /active:yes >nul 2>\&1

&#x20;   if exist "%SHAREDIR%" (

&#x20;       icacls "%SHAREDIR%" /remove:d "%USERNAME%" >nul 2>\&1

&#x20;       icacls "%SHAREDIR%" /inheritance:e >nul 2>\&1

&#x20;   )

&#x20;   if exist "%REPORTFILE%" (

&#x20;       icacls "%REPORTFILE%" /remove:d "%USERNAME%" >nul 2>\&1

&#x20;       icacls "%REPORTFILE%" /inheritance:e >nul 2>\&1

&#x20;   )

&#x20;   if exist "%HOSTSFILE%.labbak" (

&#x20;       move /y "%HOSTSFILE%.labbak" "%HOSTSFILE%" >nul

&#x20;       ipconfig /flushdns >nul

&#x20;   )

&#x20;   echo \[+] Reset complete.

&#x20;   goto :end

)



:usage

echo Usage: %\~nx0 {1^|2^|3^|4^|5^|reset}

echo   1 - Disable %LABUSER% account

echo   2 - Disable %TASKNAME% scheduled task

echo   3 - Deny read access on %SHAREDIR% and report.txt

echo   4 - Start background high-CPU loop

echo   5 - Add 127.0.0.99 intranet.local to hosts file

echo   reset - Revert lab fault changes



:end

endlocal



&#x09;To run a specific script: break-windows-vm.bat 4



