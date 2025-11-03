# forensics-tryhackme-writeup
This walkthrough details the forensic analysis of a memory dump (victim.raw)

Step 1: Memory Profile Identification
The first step is to identify the correct memory profile for the Volatility tool to use for subsequent analysis.

Command:
vol -f victim.raw windows.info
Finding & Action:
The suggested profile was Win7SP1x64. This profile was used for all following commands.
<img width="1054" height="476" alt="Screenshot 2025-11-03 093306" src="https://github.com/user-attachments/assets/50fb03d6-a37d-4857-95a2-38a22c8799b4" />

Step 2: Process Listing (pslist)
To understand the system's activity, we began by listing the running processes.

Command:
vol -f victim.raw windows.pslist.Pslist
Finding:
The process list revealed the PID  for searchindexer.exe.
<img width="1129" height="372" alt="Screenshot 2025-11-03 093419" src="https://github.com/user-attachments/assets/39d8c79e-41b4-429e-a197-8e7e60d3bb97" />

Step 3: Shellbag Analysis
Shellbags store user navigation history in Windows Explorer. Checking them can reveal accessed directories, even if they were later deleted.

Command:
vol -f victim.raw windows.shellbags

Step 4: Network Connection Scan
To identify any suspicious network connections or established sessions, we scanned the network activity captured in the memory dump.

Command:
vol -f victim.raw windows.netscan.Netscan

<img width="1076" height="416" alt="Screenshot 2025-11-03 100121" src="https://github.com/user-attachments/assets/69a74af9-fcf6-47f0-a338-134530a90f90" />

Step 5: Hidden Process/Malware Detection (malfind)
The malfind plugin is used to detect processes that have been injected with code or are attempting to hide themselves.

Command:
vol -f victim.raw windows.malfind.Malfind
Finding:
This scan identified several suspicious processes with the following PIDs: 1860, 1820, and 2464. These are prime targets for further investigation.
<img width="970" height="789" alt="Screenshot 2025-11-03 100111" src="https://github.com/user-attachments/assets/4ac57c39-132b-454e-8f11-c9525a6e63ad" />

Step 6: Browser History & URL Extraction
The final step was to extract browser history to find any URLs the user visited or that were connected to the malicious activity.
The command strings with filtering can be used to easily get answers.
<img width="1182" height="502" alt="Screenshot 2025-11-03 101335" src="https://github.com/user-attachments/assets/4ebb264b-8f24-4e24-b880-00e239389d51" />

Step 7: The environment variable is found using volatility
Command:
vol -f victim.raw windows.envars.Envars
<img width="1141" height="467" alt="Screenshot 2025-11-03 101605" src="https://github.com/user-attachments/assets/f879fd75-c767-4cf2-aa5a-16db912b2b40" />



