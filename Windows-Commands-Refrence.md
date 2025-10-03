## Command List

This reference is designed to help threat hunters and analysts quickly identify and interpret common Windows command outputs. Each command includes a short description of its purpose and a sample of expected output. Since you may not always have direct access to the endpoint, administrators may need to run these commands and provide you with results. By knowing what the correct output should look like, you can verify that the data returned is accurately



### **1. ``cmd``** <br>
Opens the Windows command
```powershell
Microsoft Windows [Version 10.0.19045.3448]
(c) Microsoft Corporation. All rights reserved.

C:\Users\Alice>
```
### **2. ``certutil``** <br>
Certificate utility — view/manage certificates, dump encoded files, or compute hashes. (Admin for some operations.) <br>
(example of a cert store list):
```powershell
C:\> certutil -store My

My "Personal"
Serial Number: 01 23 45 67 ...
Issuer: CN=Example CA
NotBefore: 1/1/2024 12:00 
Subject: CN=host.example.com
-----BEGIN CERTIFICATE-----
...base64...
-----END CERTIFICATE-----

CertUtil: -store command completed successfully.
```
### **3. ``dnscmd``** <br>
Manage Microsoft DNS server (zones, records). Requires DNS role / admin on DNS server. <br>
(example listing records in a zone)
```powershell
C:\> dnscmd DC01 /enumrecords example.com @
RecordName: host1
Type: A
IP Address: 10.0.0.5
RecordName: _msdcs
Type: NS

```
### **4. ``ldifde``**
Import/export Active Directory data in LDIF format. Commonly used to export user objects or attributes. Requires AD permissions. <br>
(example of exporting users)
```powershell
C:\> ldifde -f export.ldf -s DC01 -d "DC=example,DC=com" -p subtree
Exporting the directory to export.ldf
Total entries processed: 124

```
### **5. ``makecab``** <br>
Creates a .cab file (compression). Useful for packaging logs. No admin required for basic use. <br>
(Example of creating a cab)
```powershell
C:\> makecab system.log system.cab
Microsoft (R) Cabinet Maker
Copyright (C) Microsoft Corp.
Compressing: system.log -> system.cab
1 file(s) processed.

```

### **6. ``net user``** <br>
Query or manage local or domain user accounts. Running without args lists local users. Admin required for user creation/deletion.
Example output (list local users):
```sql
C:\>net user
User accounts for \\HOSTNAME

-------------------------------------------------------------------------------
Administrator            Guest                  alice
bob                     svc_backup
The command completed successfully.
```
### **7. ``net group``** <br>
(On domain controllers) view/manage domain groups. net localgroup for local groups. Requires appropriate privileges.
Example output (domain groups):
``` pgsql 
C:\>net group /domain
Global Group accounts for \\EXAMPLE

-------------------------------------------------------------------------------
Domain Admins
Domain Users
HelpDesk
The command completed successfully.

```

### **8. ``net use``** <br>
Shows/creates network share connections (mapped drives). Useful to validate user share mappings and session status.
example output of listing mappings:
``` pgsql
C:\>net use
New connections will be remembered.

Status       Local     Remote                    Network
-------------------------------------------------------------------------------
OK           Z:        \\fileserver\share       Microsoft Windows Network
The command completed successfully.

```

### **9. ``netsh``** <br>
Network shell — query/configure many network settings (firewall, interfaces, routing). Admin for most actions.|
example showing IP config for interfaces:
```vbnet
C:\>netsh interface ipv4 show addresses "Ethernet"
Config for interface "Ethernet"
    DHCP enabled:                         Yes
    IP Address:                           10.0.0.34
    Subnet Prefix:                        10.0.0.0/24 (mask 255.255.255.0)
    Default Gateway:                      10.0.0.1
```

### **10. ``nltest``** <br>
Netlogon testing tool — test DC discovery, trust relationships, and secure channel status. Requires network connectivity to DC.
example output of query DC for domain:
```powershell
C:\>nltest /dsgetdc:EXAMPLE
DSGetDCName returned:
   Domain: EXAMPLE
   Domain Guid: {....}
   DC: DC01.EXAMPLE.LOCAL
   DnsForestName: example.local
   Flags: 0x00000001

```
### **11. ``netstat``** <br>
 Network statistics - displays active network connections, listening ports, and routing tables. Essential for detecting malicious network activity and C2 communications.
```powershell
C:\Users\Administrator>netstat -ano

 Active Connections
   Proto  Local Address          Foreign Address        State           PID
   TCP    0.0.0.0:135            0.0.0.0:0              LISTENING       1084
   TCP    127.0.0.1:5354         0.0.0.0:0              LISTENING       3216

```
### **12. ``ntdsutil``** <br>
 Active Directory Database Utility - manages AD DS database, performs metadata cleanup, seizes FSMO roles, and creates snapshots. Powerful tool requiring elevated privileges.
examp starting ntdsutil and listing commands:
 ```makefile
 C:\>ntdsutil
ntdsutil: activate instance ntds
ntdsutil: files
File maintenance: Type "help" for a list of commands.
Metadata cleanup: list sites

 ```
### **13. ``ping``** <br>
Tests network connectivity
```HTML
C:\Users\Administrator>ping 8.8.8.8

Pinging 8.8.8.8 with 32 bytes of data:
Reply from 8.8.8.8: bytes=32 time=14ms TTL=117

Ping statistics for 8.8.8.8:
     Packets: Sent = 4, Received = 4, Lost = 0 (0% loss),
 Approximate round trip times in milli-seconds:
     Minimum = 13ms, Maximum = 15ms, Average = 14ms
```
### **14. ``powerShell``** <br>
Scripting shell. Use -Command or run scripts; can run many administrative queries.
example Get-Process
```powershell
PS C:\> Get-Process | Select-Object -First 3 | Format-Table -AutoSize

Handles  NPM(K)    PM(K)      WS(K) VM(M)  CPU(s) ProcessName
-------  ------    -----      ----- -----  ------ -----------
    123      10    20348      32560   120    12.34  explorer
    200      12   120000     150400   300     5.12  chrome
     45       3     5120       9200    20     0.05  notepad

```
### **15. ``quser``** <br>
Lists interactive sessions on a machine (who is logged on / RDP sessions). No admin for local; remote may require rights.
```powershell
C:\Users\Administrator>quser
  USERNAME              SESSIONNAME        ID  STATE   IDLE TIME  LOGON TIME
 >administrator         rdp-tcp#2           1  Active          .  10/2/2024 8:00 AM
  jsmith                rdp-tcp#5           3  Active       1:23  10/2/2024 7:15 AM
  bdavis                                    4  Disc         2+05  9/30/2024 3:42 PM
 ```

### **16. ``reg query``** <br>
Queries registry keys and values - reads Windows registry for configuration and persistence mechanisms. Critical for detecting malware persistence and configuration changes.
```powershell
C:\>reg query "HKLM\Software\Microsoft\Windows\CurrentVersion\Run"
HKEY_LOCAL_MACHINE\Software\Microsoft\Windows\CurrentVersion\Run
"OneDrive"    REG_SZ    "C:\Program Files\OneDrive\OneDrive.exe /background"
"mypersist"   REG_SZ    "C:\Windows\system32\bad.exe"

```
### **17. ``reg save`` ** <br>
```pgsql
C:\>reg save HKLM\SYSTEM C:\temp\SYSTEM.hiv
The operation completed successfully.

```
### **18. ``systeminfo``** <br>
Shows OS/patch/hostname/BIOS and boot info. Good for asset details. No admin required for basic output
```pgsql
C:\>systeminfo
Host Name:                 HOSTNAME
OS Name:                   Microsoft Windows 10 Pro
OS Version:                10.0.19045 N/A Build 19045
System Manufacturer:       Dell Inc.
System Boot Time:          9/30/2025, 8:07:12 AM
Hotfix(s):                 12 Hotfix(s) Installed.

```
### **19. ``tasklist``** <br>
Lists running processes (like ps). Useful to identify suspicious processes; tasklist /svc shows services; /v for verbose.
```mathematica
C:\>tasklist
Image Name                     PID Session Name   Session# Mem Usage
========================= ======== ============ ======= ==========
explorer.exe                  4676 Console           1   98,432 K
svchost.exe                   1204 Services          0    9,012 K
malware.exe                   9220 Console           1  150,320 K

```
### **20. ``wevtutil``** <br>
Query/manage Windows Event Logs (export logs//clear logs//query events). Admin required to read some logs remotely.
example showing grabbing enum-logs
```vbnet
C:\>wevtutil enum-logs
Application
Security
System
Microsoft-Windows-TerminalServices-LocalSessionManager/Operational
```
**Saved to export log:**
```yaml
C:\>wevtutil qe System /f:text /c:5
Event[0]:
  Log Name: System
  Source: Microsoft-Windows-Eventlog
  Date: 2025-09-30T12:34:56.000
  Event ID: 6005
  Message: The Event log service was started.
```

### **21. ``whoami``** <br>
Shows current user and group membership info; whoami /groups shows SIDs and privileges. No admin required.
```
C:\>whoami
domain\alice

C:\>whoami /groups
GROUP INFORMATION
-----------------
Group Name: BUILTIN\Administrators
    Attributes: Enabled
Group Name: Everyone
    Attributes: Enabled

```
### **22. ``wmic``** <br>
WMI command-line tool — query hardware, services, processes. Deprecated in newer Windows but still present on many systems. Admin often required for some classes.
showing listing of running processes:
```powershell
C:\>wmic process get Caption,Processid,Commandline
Caption              CommandLine                         ProcessId
explorer.exe         C:\Windows\explorer.exe             4676
cmd.exe              C:\Windows\System32\cmd.exe /c ...  8232

```
### **23. ``xcopy`` <br>
File copy utility (supports copy directories and attributes). Use robocopy for more advanced copy/forensic collection. No admin for reading files unless permissions restrict.
showing copying of folder
```mathematica
C:\>xcopy C:\logs \\collector\share\logs /E /I
C:\logs\file1.log
C:\logs\subdir\file2.log
2 File(s) copied
```

