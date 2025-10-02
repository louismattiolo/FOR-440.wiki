## Command List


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
4. ``ldifde``
```

```
1. makecab
```

```
1. net user
```

```
1. net group
```

```
1. net use
```

```
1. netsh
```

```
1. nltest
```

```
1. netstat
```

```
1. ntdsutil
```

```
1. ping
```

```
1. powerShell
```

```
1. quser
```

```
1. reg query
```

```
1. reg save
```

```
1. systeminfo
```

```
1. tasklist
```

```
1. wevtutil
```

```
1. whoami
```

```
1. wmic
```

```
1. xcopy
