<html><body>
<!--StartFragment--><html><head></head><body><h1>Windows 11 Threat Hunting Baseline Commands</h1>
<h2>Overview</h2>
<p>This document contains native Windows commands (LOLBINs - Living Off the Land Binaries) used to create a baseline dataset for threat hunting. These commands help establish what "normal" looks like on a Windows system, making it easier to identify anomalies during security investigations.</p>
<hr>
<h2>User and Authentication Commands</h2>
<h3>1. Current Authenticated User</h3>
<pre><code class="language-cmd">whoami &gt; %COMPUTERNAME%_enumerate-whoami.txt
</code></pre>
<p><strong>Description:</strong> Displays the current logged-in username in the format DOMAIN\USERNAME. This helps identify which user account is currently active on the system.</p>
<h3>2. User Privileges</h3>
<pre><code class="language-cmd">whoami /priv &gt; %COMPUTERNAME%_enumerate-privileges.txt
</code></pre>
<p><strong>Description:</strong> Lists all privileges assigned to the current user token, showing both enabled and disabled privileges. Critical for understanding what administrative actions the user can perform.</p>
<h3>3. System Hostname</h3>
<pre><code class="language-cmd">hostname &gt; %COMPUTERNAME%_enumerate-hostname.txt
</code></pre>
<p><strong>Description:</strong> Returns the NetBIOS name of the computer. Essential for identifying the specific system in a network environment.</p>
<hr>
<h2>Network Information Commands</h2>
<h3>4. Open Network Sockets</h3>
<pre><code class="language-cmd">netstat -an &gt; %COMPUTERNAME%_enumerate-networksockets.txt
</code></pre>
<p><strong>Description:</strong> Displays all active network connections and listening ports with numerical addresses. Shows TCP and UDP connections in various states (LISTENING, ESTABLISHED, TIME_WAIT, etc.).</p>
<h3>5. Network Protocol Statistics</h3>
<pre><code class="language-cmd">netstat -s &gt; %COMPUTERNAME%_enumerate-networkstats.txt
</code></pre>
<p><strong>Description:</strong> Shows detailed statistics for each network protocol (IPv4, IPv6, ICMP, TCP, UDP). Useful for identifying unusual network behavior patterns.</p>
<h3>6. Network Sockets with Process Paths</h3>
<pre><code class="language-cmd">netstat -anb &gt; %COMPUTERNAME%_enumerate-socketpaths.txt
</code></pre>
<p><strong>Description:</strong> Lists all network connections with the associated executable that created each connection. <strong>Requires Administrator privileges.</strong> Critical for identifying potentially malicious network connections.</p>
<hr>
<h2>Process Information Commands</h2>
<h3>7. Running Processes (Basic)</h3>
<pre><code class="language-cmd">tasklist &gt; %COMPUTERNAME%_enumerate-processes.txt
</code></pre>
<p><strong>Description:</strong> Lists all currently running processes with their Process ID (PID), session name, session number, and memory usage. Basic process enumeration tool.</p>
<h3>8. Processes with Full Paths</h3>
<pre><code class="language-powershell">Get-Process | Select-Object Name, Path | Out-File "$env:COMPUTERNAME`_enumerate-processpaths.txt"
</code></pre>
<p><strong>Description:</strong> Lists all running processes with their complete executable file paths. Essential for identifying processes running from unusual locations (potential malware indicators).</p>
<h3>9. Process Owners</h3>
<pre><code class="language-powershell">Get-Process -IncludeUserName | Select-Object Name, Id, UserName | Out-File "$env:COMPUTERNAME`_enumerate-processowners.txt"
</code></pre>
<p><strong>Description:</strong> Shows which user account owns each running process. <strong>Requires Administrator privileges.</strong> Helps identify processes running under suspicious or unexpected user contexts.</p>
<h3>10. Loaded Modules/DLLs</h3>
<pre><code class="language-cmd">tasklist /m &gt; %COMPUTERNAME%_enumerate-modules.txt
</code></pre>
<p><strong>Description:</strong> Lists all loaded DLL modules for each running process. Useful for identifying injected DLLs or unusual module loads that might indicate process injection attacks.</p>
<h3>11. Process-to-Service Mapping</h3>
<pre><code class="language-cmd">tasklist /svc &gt; %COMPUTERNAME%_enumerate-processservices.txt
</code></pre>
<p><strong>Description:</strong> Shows which Windows services are running within each process (particularly svchost.exe instances). Helps identify suspicious services or service host anomalies.</p>
<hr>
<h2>User and Group Management Commands</h2>
<h3>12. Password Policy</h3>
<pre><code class="language-cmd">net accounts &gt; %COMPUTERNAME%_enumerate-passwordpolicy.txt
</code></pre>
<p><strong>Description:</strong> Displays the current password and account lockout policies including minimum password length, maximum password age, and lockout threshold settings.</p>
<h3>13. Local Users</h3>
<pre><code class="language-cmd">net user &gt; %COMPUTERNAME%_enumerate-users.txt
</code></pre>
<p><strong>Description:</strong> Lists all local user accounts on the system. Important for identifying unauthorized or suspicious user accounts that might have been created by attackers.</p>
<h3>14. Local Groups</h3>
<pre><code class="language-cmd">net localgroup &gt; %COMPUTERNAME%_enumerate-groups.txt
</code></pre>
<p><strong>Description:</strong> Lists all local security groups on the system. Helps identify custom groups or unexpected group configurations.</p>
<h3>15. Group Membership</h3>
<pre><code class="language-cmd">for /f "skip=4 tokens=1* delims= " %i in ('net localgroup') do @(echo Group: %i &amp; net localgroup "%i" 2&gt;nul) &gt;&gt; %COMPUTERNAME%_enumerate-groupmembers.txt
</code></pre>
<p><strong>Description:</strong> Iterates through all local groups and lists their members. Critical for identifying privilege escalation through group membership modifications.</p>
<hr>
<h2>Windows Services Commands</h2>
<h3>16. All Registered Services</h3>
<pre><code class="language-cmd">sc query state=all &gt; %COMPUTERNAME%_enumerate-allservices.txt
</code></pre>
<p><strong>Description:</strong> Lists all Windows services (running, stopped, and disabled) registered on the system. Comprehensive service inventory for baseline comparison.</p>
<h3>17. Running Services</h3>
<pre><code class="language-cmd">sc query &gt; %COMPUTERNAME%_enumerate-runningservices.txt
</code></pre>
<p><strong>Description:</strong> Lists only currently running services with their status information. Helps identify active services that might be malicious or unnecessary.</p>
<h3>18. Stopped Services</h3>
<pre><code class="language-cmd">sc query state=inactive &gt; %COMPUTERNAME%_enumerate-stoppedservices.txt
</code></pre>
<p><strong>Description:</strong> Lists all stopped/inactive services. Useful for identifying disabled security services or normally-running services that have been stopped.</p>
<h3>19. Service Executable Paths</h3>
<pre><code class="language-powershell">Get-CimInstance Win32_Service | Select-Object Name, PathName | Out-File "$env:COMPUTERNAME`_enumerate-servicepaths.txt"
</code></pre>
<p><strong>Description:</strong> Lists all services with their complete executable file paths. Critical for identifying services running from unusual locations or with suspicious command-line parameters.</p>
<hr>
<h2>File System Permissions Commands</h2>
<h3>20. Program Files Permissions</h3>
<pre><code class="language-cmd">icacls "C:\Program Files\*" &gt; %COMPUTERNAME%_enumerate-programfilespermissions.txt
</code></pre>
<p><strong>Description:</strong> Displays NTFS permissions for all folders under Program Files. Helps identify folders with weak permissions that could be exploited for privilege escalation.</p>
<h3>21. Public Folder Permissions</h3>
<pre><code class="language-cmd">icacls "C:\Users\Public\*" &gt; %COMPUTERNAME%_enumerate-publicpermissions.txt
</code></pre>
<p><strong>Description:</strong> Shows permissions for the Public user folder and its immediate subdirectories. This shared folder is often targeted for lateral movement and data staging.</p>
<h3>22. ProgramData Permissions</h3>
<pre><code class="language-cmd">icacls "C:\ProgramData\*" &gt; %COMPUTERNAME%_enumerate-programdatapermissions.txt
</code></pre>
<p><strong>Description:</strong> Lists permissions for ProgramData subdirectories. This location often contains application data and is a common persistence location for malware.</p>
<hr>
<h2>System Configuration Commands</h2>
<h3>23. Scheduled Tasks</h3>
<pre><code class="language-cmd">schtasks /query /fo list /v &gt; %COMPUTERNAME%_enumerate-scheduledtasks.txt
</code></pre>
<p><strong>Description:</strong> Lists all scheduled tasks with verbose details including triggers, actions, and run-as user. Common persistence mechanism for malware and legitimate administrative tools.</p>
<h3>24. System Information</h3>
<pre><code class="language-cmd">systeminfo &gt; %COMPUTERNAME%_enumerate-systeminfo.txt
</code></pre>
<p><strong>Description:</strong> Comprehensive system configuration including OS version, hardware details, hotfixes installed, network adapters, and domain membership. Provides context for the entire baseline.</p>
<h3>25. File System Tree</h3>
<pre><code class="language-cmd">tree c:\ /f &gt; %COMPUTERNAME%_enumerate-tree.txt
</code></pre>
<p><strong>Description:</strong> Creates a hierarchical tree view of all folders and files on the C: drive. <strong>Warning:</strong> Creates a very large output file. Useful for identifying unusual folder structures or hidden directories.</p>
<hr>
<h2>Data Compression and Extraction</h2>
<h3>26a. Compress Files</h3>
<pre><code class="language-cmd">for %i in (%COMPUTERNAME%_enumerate-*.txt) do makecab %i %i.cab
</code></pre>
<p><strong>Description:</strong> Compresses each enumeration file into a cabinet (.cab) file using the native Windows makecab utility. Demonstrates LOLBIN usage for file compression without third-party tools.</p>
<h3>26b. Decompress Files</h3>
<pre><code class="language-cmd">expand %COMPUTERNAME%_enumerate-whoami.txt.cab %COMPUTERNAME%_enumerate-whoami-extracted.txt
</code></pre>
<p><strong>Description:</strong> Extracts a compressed .cab file back to its original format. Shows how threat actors might use native tools for data exfiltration and staging.</p>
<hr>
<h2>Third-Party Tool Commands</h2>
<h3>Sysinternals - List DLLs</h3>
<pre><code class="language-cmd">listdlls.exe &gt; dll_list.txt
</code></pre>
<p><strong>Description:</strong> Lists all currently loaded DLLs system-wide with their version information and full paths. More detailed than tasklist /m, showing all DLLs including those not associated with visible processes.</p>
<h3>Sysinternals - Autoruns</h3>
<pre><code class="language-cmd">autorunsc.exe -a * &gt; autoruns_output.txt
</code></pre>
<p><strong>Description:</strong> Comprehensive listing of all auto-start programs including registry entries, scheduled tasks, services, drivers, and more. The most thorough persistence detection tool available.</p>
<h3>Registry Query for Autostart Locations</h3>
<pre><code class="language-cmd">reg query "HKLM\SOFTWARE\Microsoft\Windows\CurrentVersion\Run"
reg query "HKCU\SOFTWARE\Microsoft\Windows\CurrentVersion\Run"
reg query "HKLM\SOFTWARE\Microsoft\Windows\CurrentVersion\RunOnce"
</code></pre>
<p><strong>Description:</strong> Queries common registry keys used for program persistence. These locations are checked by Windows at startup to launch programs automatically.</p>
<h3>Copy Browser Cache (Example for Edge)</h3>
<pre><code class="language-cmd">robocopy "%LocalAppData%\Microsoft\Edge\User Data\Default\Cache" "C:\Users\%USERNAME%\Desktop\TH_Collection\EdgeCache" /E
</code></pre>
<p><strong>Description:</strong> Creates a forensic copy of browser cache data for analysis. Browser artifacts can reveal user activity, downloaded files, and potentially malicious web interactions.</p>
<hr>
<h2>Important Notes</h2>
<p>⚠️ <strong>Administrative Privileges Required:</strong> Commands marked with administrator requirements must be run from an elevated command prompt.</p>
<p>📝 <strong>LOLBINS Context:</strong> These native Windows commands are called "Living Off the Land Binaries" because threat actors use them to blend in with normal system activity and avoid detection.</p>
<p>🔍 <strong>Baseline Purpose:</strong> This baseline represents a "known good" state. Any deviations found during incident response or threat hunting should be investigated as potential indicators of compromise.</p>
<p>💾 <strong>Data Storage:</strong> Store baseline data securely and update it regularly, especially after legitimate system changes like software installations or Windows updates.</p>
<p>🎯 <strong>Threat Hunting Application:</strong> Compare suspected compromised systems against this baseline to quickly identify:</p>
<ul>
<li>New user accounts or group memberships</li>
<li>Unusual processes or services</li>
<li>Modified file permissions</li>
<li>Unexpected network connections</li>
<li>Suspicious scheduled tasks</li>
<li>Abnormal autostart entries</li>
</ul>
<hr>
<h2>Quick Reference Script</h2>
<h3>Batch Script for All Commands</h3>
<p>Save this as <code>baseline_enum.bat</code> and run as Administrator:</p>
<pre><code class="language-batch">@echo off
echo Starting Windows 11 Baseline Enumeration...
echo ==========================================

REM User and Authentication
whoami &gt; %COMPUTERNAME%_enumerate-whoami.txt
whoami /priv &gt; %COMPUTERNAME%_enumerate-privileges.txt
hostname &gt; %COMPUTERNAME%_enumerate-hostname.txt

REM Network Information
netstat -an &gt; %COMPUTERNAME%_enumerate-networksockets.txt
netstat -s &gt; %COMPUTERNAME%_enumerate-networkstats.txt
netstat -anb &gt; %COMPUTERNAME%_enumerate-socketpaths.txt

REM Process Information
tasklist &gt; %COMPUTERNAME%_enumerate-processes.txt
powershell "Get-Process | Select-Object Name, Path | Out-File $env:COMPUTERNAME'_enumerate-processpaths.txt'"
powershell "Get-Process -IncludeUserName | Select-Object Name, Id, UserName | Out-File $env:COMPUTERNAME'_enumerate-processowners.txt'"
tasklist /m &gt; %COMPUTERNAME%_enumerate-modules.txt
tasklist /svc &gt; %COMPUTERNAME%_enumerate-processservices.txt

REM User and Group Management
net accounts &gt; %COMPUTERNAME%_enumerate-passwordpolicy.txt
net user &gt; %COMPUTERNAME%_enumerate-users.txt
net localgroup &gt; %COMPUTERNAME%_enumerate-groups.txt

REM Windows Services
sc query state=all &gt; %COMPUTERNAME%_enumerate-allservices.txt
sc query &gt; %COMPUTERNAME%_enumerate-runningservices.txt
sc query state=inactive &gt; %COMPUTERNAME%_enumerate-stoppedservices.txt
powershell "Get-CimInstance Win32_Service | Select-Object Name, PathName | Out-File $env:COMPUTERNAME'_enumerate-servicepaths.txt'"

REM File System Permissions
icacls "C:\Program Files\*" &gt; %COMPUTERNAME%_enumerate-programfilespermissions.txt
icacls "C:\Users\Public\*" &gt; %COMPUTERNAME%_enumerate-publicpermissions.txt
icacls "C:\ProgramData\*" &gt; %COMPUTERNAME%_enumerate-programdatapermissions.txt

REM System Configuration
schtasks /query /fo list /v &gt; %COMPUTERNAME%_enumerate-scheduledtasks.txt
systeminfo &gt; %COMPUTERNAME%_enumerate-systeminfo.txt

echo Enumeration complete! Files saved with prefix: %COMPUTERNAME%_enumerate-
echo ==========================================
pause
</code></pre>
<hr>
<h2>Additional Resources</h2>
<ul>
<li><a href="https://lolbas-project.github.io/">LOLBAS Project</a> - Comprehensive database of LOLBINs and their potential malicious uses</li>
<li><a href="https://attack.mitre.org/techniques/T1087/">MITRE ATT&amp;CK T1087</a> - Account Discovery techniques that use these commands</li>
<li><a href="https://docs.microsoft.com/en-us/sysinternals/">Sysinternals Suite</a> - Microsoft's advanced system utilities</li>
<li><a href="https://www.nirsoft.net/">NirSoft Tools</a> - Forensic and system analysis tools</li>
</ul>
<hr>
<h2>File Locations Reference</h2>
<h3>Prefetch Files</h3>
<pre><code>C:\Windows\Prefetch
</code></pre>
<h3>Browser Cache Locations</h3>
<ul>
<li><strong>Edge:</strong> <code>%LocalAppData%\Microsoft\Edge\User Data\Default\Cache</code></li>
<li><strong>Chrome:</strong> <code>%LocalAppData%\Google\Chrome\User Data\Default\Cache</code></li>
<li><strong>Firefox:</strong> <code>%LocalAppData%\Mozilla\Firefox\Profiles\*.default\cache2</code></li>
</ul>
<h3>Common Autostart Registry Keys</h3>
<ul>
<li><code>HKLM\SOFTWARE\Microsoft\Windows\CurrentVersion\Run</code></li>
<li><code>HKLM\SOFTWARE\Microsoft\Windows\CurrentVersion\RunOnce</code></li>
<li><code>HKCU\SOFTWARE\Microsoft\Windows\CurrentVersion\Run</code></li>
<li><code>HKCU\SOFTWARE\Microsoft\Windows\CurrentVersion\RunOnce</code></li>
<li><code>HKLM\SOFTWARE\Microsoft\Windows\CurrentVersion\Explorer\Shell Folders</code></li>
<li><code>HKLM\SOFTWARE\Microsoft\Windows\CurrentVersion\Explorer\User Shell Folders</code></li>
</ul>
<hr>
<h2>MITRE ATT&amp;CK Mapping</h2>

Command Category | MITRE ATT&CK Technique
-- | --
User Enumeration | T1087 - Account Discovery
Process Enumeration | T1057 - Process Discovery
Network Enumeration | T1049 - System Network Connections Discovery
Service Enumeration | T1007 - System Service Discovery
Permission Enumeration | T1069 - Permission Groups Discovery
Scheduled Tasks | T1053 - Scheduled Task/Job
System Information | T1082 - System Information Discovery


<hr>
<p><em>Document Version: 1.3</em><br>
<em>Last Updated: 2025</em><br>

</body>
</html> Windows 11 Threat Hunting Baseline Commands
