# Metasploit
Some more detailed Metasploit commands can be found here.

```bash
# Database Usage
## Start DB
systemctl start postgresql

# Init Metasploit database
msfdb init

# Start Metasploit
msfconsole

# Check DB Status prüfen
db_status

# Add Workspace
workspace -a <workspace name>

# NMAP directly write to DB
db_nmap -sS -sV -A -O -Pn <IP>

# Check Results from DB
hosts
services

# Add Results from DB to OPTIONS
hosts -R

# Search for a service inside DB
services -S <servicename>
```