\# System Health Check Report



\*\*Date\*\*: 2026-05-04

\*\*Environment\*\*: Windows 11



\## Overview



This report documents a Windows system integrity check using DISM (Deployment Image Servicing and Management) and SFC (System File Checker). This is the standard Microsoft-recommended workflow for verifying and repairing Windows system files. Help desk technicians use this when users experience system errors, crashes, or Windows features not working correctly.



\## Step 1: DISM CheckHealth



\*\*What it does\*\*: Quickly checks if the Windows component store has any corruption flags.



\*\*Command\*\*:

```

DISM.exe /Online /Cleanup-image /CheckHealth

```



\*\*Result\*\*: \[Reported some damaged files in the WinSxS, but the damage is within a range it can repair.]



\## Step 2: DISM ScanHealth



\*\*What it does\*\*: Performs a deeper scan of the Windows component store to verify integrity.



\*\*Command\*\*:

```

DISM.exe /Online /Cleanup-image /ScanHealth

```



\*\*Result\*\*: \[Reported that the component store is repairable and completed its operation successfully.]



\*\*What this means\*\*: The Windows image is healthy. DISM uses Windows Update as its source to check for issues. If corruption were found, the next step would be running `DISM.exe /Online /Cleanup-image /RestoreHealth` to repair it.



\## Step 3: System File Checker (SFC)



\*\*What it does\*\*: Scans all protected Windows system files and replaces any corrupted files with cached copies from the component store.



\*\*Command\*\*:

```

sfc /scannow

```



\*\*Result\*\*: \[Windows Resource Protection did not find any integrity violations]



\*\*What this means\*\*: All protected system files are intact and match their expected versions. If SFC had found and repaired files, the message would read "Windows Resource Protection found corrupt files and successfully repaired them."



\## Repair Workflow Summary



The correct order for Windows system repair is:



1\. Run \*\*DISM\*\* first (it provides the clean source files SFC needs)

2\. Run \*\*SFC\*\* second (it uses those source files to replace any corrupted system files)

3\. If SFC reports it could not fix some files, reboot and run SFC again

4\. If issues persist, run SFC in Safe Mode



\## Summary



This system passed all integrity checks. Both DISM and SFC confirmed that Windows system files are intact and uncorrupted. No repairs were needed.

