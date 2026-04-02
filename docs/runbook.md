Theme

A simulated Network Operations Center (NOC) environment using Zabbix as an enterprise-grade monitoring platform.
This lab simulates a real-time infrastructure monitoring workflow, including incident detection and recovery validation.

Main Objectives
Install and configure the complete Zabbix stack (MySQL + Zabbix Server + Frontend + Agent) on Ubuntu 22.04
Set up local host monitoring for CPU, Memory, Disk, and Apache metrics
Simulate a service outage incident and verify alert detection on the dashboard
Document the entire workflow as a portfolio project for NOC / Monitoring Engineer roles
Expected Outcomes
Zabbix server is running and accessible through the web interface
The localhost is actively monitored with system and Apache metrics
Apache downtime alerts are successfully detected and resolved in the Zabbix dashboard
8 screenshots as end-to-end workflow evidence
Workflow & Commands
1. System Preparation
sudo apt update && sudo apt upgrade -y

Ensure all Ubuntu packages are up to date before installation.

2. Download Zabbix Repository
wget https://repo.zabbix.com/zabbix/7.0/ubuntu/pool/main/z/zabbix-release/zabbix-release_7.0-2+ubuntu22.04_all.deb

Download the Zabbix 7.0 repository package for Ubuntu 22.04 (Jammy).

sudo dpkg -i zabbix-release_7.0-2+ubuntu22.04_all.deb
sudo apt update

Install the repository and refresh the package list so apt recognizes Zabbix packages.

3. Install Zabbix Stack
sudo apt install zabbix-server-mysql zabbix-frontend-php zabbix-apache-conf zabbix-sql-scripts zabbix-agent -y

Install all Zabbix components at once:

zabbix-server-mysql — core Zabbix server with MySQL backend
zabbix-frontend-php — PHP-based web interface
zabbix-apache-conf — Apache configuration for the Zabbix frontend
zabbix-sql-scripts — database initialization schema
zabbix-agent — agent for local host monitoring
4. MySQL Database Setup
sudo mysql -uroot -p

Log in to MySQL as root.

CREATE DATABASE zabbix CHARACTER SET utf8mb4 COLLATE utf8mb4_bin;
CREATE USER zabbix@localhost IDENTIFIED BY 'zabbix123';
GRANT ALL PRIVILEGES ON zabbix.* TO 'zabbix'@'localhost';
SET GLOBAL log_bin_trust_function_creators = 1;
quit;
Create the zabbix database with utf8mb4 encoding (required by Zabbix)
Create the zabbix user with a password
Grant full privileges to the database
Enable function creators for schema import
5. Import Database Schema
zcat /usr/share/zabbix-sql-scripts/mysql/server.sql.gz | mysql --default-character-set=utf8mb4 -uzabbix -pzabbix123 zabbix

Import the table structure and initial data (including the default Admin user) into the Zabbix database.
If successful, no output will be shown and the prompt will return.

After the import, disable log_bin_trust_function_creators:

sudo mysql -uroot -p
SET GLOBAL log_bin_trust_function_creators = 0;
quit;
6. Configure Zabbix Server
sudo nano /etc/zabbix/zabbix_server.conf

Edit the configuration file and add the database password:

DBPassword=zabbix123

Without this, Zabbix will attempt to connect to MySQL without a password and fail authentication.

7. Create Frontend Configuration File Manually
sudo nano /etc/zabbix/web/zabbix.conf.php

Content:

<?php
$DB['TYPE']     = 'MYSQL';
$DB['SERVER']   = 'localhost';
$DB['PORT']     = '0';
$DB['DATABASE'] = 'zabbix';
$DB['USER']     = 'zabbix';
$DB['PASSWORD'] = 'zabbix123';
$DB['SCHEMA']   = '';
$DB['ENCRYPTION']       = false;
$DB['KEY_FILE']         = '';
$DB['CERT_FILE']        = '';
$DB['CA_FILE']          = '';
$DB['VERIFY_HOST']      = false;
$DB['CIPHER_LIST']      = '';
$ZBX_SERVER      = 'localhost';
$ZBX_SERVER_PORT = '10051';
$ZBX_SERVER_NAME = 'Zabbix Server';
$IMAGE_FORMAT_DEFAULT = IMAGE_FORMAT_PNG;

This file is required because the setup wizard was unable to save the configuration automatically.

Set permissions:

sudo chown www-data:www-data /etc/zabbix/web/zabbix.conf.php
sudo chmod 640 /etc/zabbix/web/zabbix.conf.php
8. Start and Enable All Services
sudo systemctl restart zabbix-server zabbix-agent apache2
sudo systemctl enable zabbix-server zabbix-agent apache2

Restart all services and enable auto-start on VM reboot.

9. Access Web Interface
http://IP_UBUNTU/zabbix/index.php

Login credentials:

Username: Admin
Password: zabbix
10. Set Up Host Monitoring

In the Zabbix dashboard:

Data collection → Hosts → Create host
Host name: Zabbix-Server-Local
Groups: Linux servers
Interface: Agent, IP 127.0.0.1, port 10050
Templates: Linux by Zabbix agent + Apache by Zabbix agent
11. Incident Simulation
sudo systemctl stop apache2

Stop Apache to simulate a service outage.
Wait 2–3 minutes and an alert will appear in Monitoring → Problems.

sudo systemctl start apache2

Restart Apache for recovery.
The alert status will change to Resolved.

Issues & Troubleshooting
Problem 1: Broken Packages During Zabbix Installation

Error:

E: unable to correct problems, you have held broken packages
zabbix-agent: depends: libc6 (>= 2.38) but 2.35 is to be installed

Cause:
The Zabbix repository downloaded was for Ubuntu 24.04 (Noble), while the system was running Ubuntu 22.04 (Jammy).
This caused a library compatibility issue.

How to check Ubuntu version:

lsb_release -a

The output shows:

Release: 22.04
Codename: jammy

Solution:

sudo rm /etc/apt/sources.list.d/zabbix.list
wget https://repo.zabbix.com/zabbix/7.0/ubuntu/pool/main/z/zabbix-release/zabbix-release_7.0-2+ubuntu22.04_all.deb
sudo dpkg -i zabbix-release_7.0-2+ubuntu22.04_all.deb
sudo apt update

Download the repository that matches the correct Ubuntu version.

Problem 2: Database Error in Web Interface

Error:

Cannot connect to the database.
* Unable to select configuration.

Cause:
The zabbix.conf.php file was missing or the setup wizard failed to save it.

Diagnosis:

cat /etc/zabbix/web/zabbix.conf.php
# Output: No such file or directory

Solution:
Create the configuration file manually (see Step 7 above).

Problem 3: Zabbix Server Failed to Start

Error:

Job for zabbix-server.service failed

Diagnosis:

sudo tail -50 /var/log/zabbix/zabbix_server.log

Output:

Access denied for user 'zabbix'@'localhost' (using password: NO)

This means Zabbix attempted to connect to MySQL without a password.

Further diagnosis:

sudo grep -n DBPassword /etc/zabbix/zabbix_server.conf

A typo was found in the Include line:

Include=/etc/zabbix/zabbix_server .d/*.conf

There was an extra space between zabbix_server and .d, causing the config file not to load properly.

Solution:

sudo nano /etc/zabbix/zabbix_server.conf
# Fix: Include=/etc/zabbix/zabbix_server.d/*.conf
sudo systemctl restart zabbix-server
Problem 4: Zabbix Server Error "users table is empty"

Log error:

Cannot use database 'zabbix': its "users" table is empty (is this the zabbix proxy database?)

Cause:
The schema import was incomplete or failed midway.

Diagnosis:

sudo mysql -uroot -p
use zabbix;
show tables;
# Output: Empty set

Solution:
Drop the database and re-import everything from scratch:

sudo mysql -uroot -p
DROP DATABASE zabbix;
CREATE DATABASE zabbix CHARACTER SET utf8mb4 COLLATE utf8mb4_bin;
GRANT ALL PRIVILEGES ON zabbix.* TO 'zabbix'@'localhost';
SET GLOBAL log_bin_trust_function_creators = 1;
quit;

zcat /usr/share/zabbix-sql-scripts/mysql/server.sql.gz | mysql --default-character-set=utf8mb4 -uzabbix -pzabbix123 zabbix
