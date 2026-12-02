# System Performance Investigation

**Date**: 2026-12-01
**Environment**: Windows 11

## Overview

This report documents a system performance investigation using Task Manager and Event Viewer. These tools are used by help desk technicians when a user reports their computer is running slow, freezing, or crashing.

## Task Manager Analysis

### Top Resource-Consuming Processes

| Process Name | CPU Usage | Memory Usage |
|---|---|---|
| [Google Chrome] | [0.3%] | [1,790 MB] |
| [Brave Browser] | [0.4%] | [1,800 MB] |
| [Discord] | [0.1%] | [906 MB] |

### Overall System Resources

- **CPU Usage**: [6%]
- **Memory Usage**: [10 GB / 31.7 GB (32%)]
- **Disk Usage**: [0%]
- **Network Usage**: [16 kbps]

### Startup Impact Analysis

| Program | Status | Startup Impact |
|---|---|---|
| [Discord] | Enabled | High |
| [SteelSeriesGGEZ] | Enabled | Medium |
| [Lightshot] | Enabled | Low |

**Recommendation**: Programs with "High" startup impact that are not essential should be disabled to improve boot time. Right-click the program and select "Disable" to prevent it from launching at startup.

## Event Viewer Analysis

### Event 1
- **Log**: System
- **Level**: [Warning]
- **Source**: [DistributedCOM]
- **Event ID**: [10016]
- **Description**: [The application-specific permission settings do not grant Local Activation permission for the COM Server application with CLSID 
{9EA82395-E31B-41CA-8DF7-EC1CEE7194DF}
 and APPID 
{2ED83BAA-B2FD-43B1-99BF-E6149C622692}
 to the user NT AUTHORITY\NETWORK SERVICE SID (S-1-5-20) from address LocalHost (Using LRPC) running in the application container Unavailable SID (Unavailable). This security permission can be modified using the Component Services administrative tool.]
- **What this means**: [A Windows service tried to start a COM component, but Windows said "no" based on its default security rules.]

### Event 2
- **Log**: Application
- **Level**: [Warning]
- **Source**: [Application Error]
- **Event ID**: [e.g., 1000]
- **Description**: [Faulting application name: GamingServices.exe, version: 10.0.26100.9656, time stamp: 0x34bd07c1
Faulting module name: ntdll.dll, version: 10.0.26100.9974, time stamp: 0xa2b84216
Exception code: 0xc0000374
Fault offset: 0x0000000000112fc5
Faulting process id: 0x513C
Faulting application start time: 0x1DD7EEA7FAF0C88
Faulting application path: C:\Program Files\WindowsApps\Microsoft.GamingServices_39.118.30001.0_x64__8wekyb3d8bbwe\GamingServices.exe
Faulting module path: C:\WINDOWS\SYSTEM32\ntdll.dll
Report Id: 5d40f342-3701-47b0-bdc1-f35cdd24dd58
Faulting package full name: Microsoft.GamingServices_39.118.30001.0_x64__8wekyb3d8bbwe
Faulting package-relative application ID: GamingServices]
- **What this means**: [The Xbox Gaming Services process crashed because it detected its own memory was corrupted. Most likely a corrupted or outdated Gaming Services package.]

### Event 3
- **Log**: System
- **Level**: [Warning]
- **Source**: [Service Control Manager]
- **Event ID**: [7023]
- **Description**: [The Downloaded Maps Manager service terminated with the following error: 
The request is not supported.]
- **What this means**: [Windows tried to start a service that not longer has anything to do, and failed.]

## Summary

The system is currently performing within normal parameters. Task Manager shows no processes consuming excessive CPU or memory. Event Viewer contains some warnings that are typical of normal Windows operation. No critical errors were found that require immediate action.