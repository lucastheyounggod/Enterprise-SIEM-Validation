
# Project 01 — Enterprise SIEM Validation & Telemetry Baseline

## Project Overview

**Objective:** Validate the reliability of a Wazuh SIEM deployment by examining endpoint connectivity, security telemetry collection, event processing and alert visibility.

**Environment:**
- Wazuh SIEM
- Ubuntu Wazuh server
- Windows 11 endpoint
- Wazuh Windows Agent

## Evidence Register

### Screenshot 01 — Wazuh Dashboard Overview

**Filename:** `01-wazuh-dashboard-overview.png`

**Location:** `evidence/screenshots/`

**Description:** Initial Wazuh SIEM dashboard showing endpoint agent connectivity and security alert distribution during baseline validation.

**Observation:** One endpoint agent is active, with zero disconnected agents. The dashboard displays alerts across high, medium and low severity categories.

**Status:** Initial observation — further investigation required to validate alert significance.

---

### Screenshot 02 — PowerShell Test File Creation

**Filename:** `02-baseline-test-created.png`

**Location:** `evidence/screenshots/`

**Description:** PowerShell used to create a controlled test file in the Windows endpoint's temporary directory.

**Observation:** The file was successfully created. Its full path, size and modification timestamp were retrieved using PowerShell.

**Status:** File creation confirmed. Wazuh detection and collection are yet to be verified.


---

### Screenshot 03 — Wazuh Baseline Event Search

**Filename:** `03-baseline-event-in-wazuh.png`

**Location:** `evidence/screenshots/`

**Description:** Wazuh Threat Hunting search returned one matching event for the SIEM baseline test filename.

**Observation:** The event originated from agent Lucas-PC and was classified as "Integrity checksum changed" under rule 550, level 7.

**Status:** Matching event located. Underlying event details require further investigation.


---

### Screenshot 04 — Wazuh FIM Event Document

**Filename:** `04-baseline-event-document-details.png`

**Location:** `evidence/screenshots/`

**Description:** Inspection of the underlying Wazuh event document associated with a file-integrity alert.

**Observation:** The event identified a modification to the Project 01 README.md file. Wazuh recorded changes in file size, modification time, MD5, SHA-1 and SHA-256 hashes. The file size increased from 1,440 bytes to 1,938 bytes.

**Event details:**
- Agent: Lucas-PC
- Rule ID: 550
- Rule level: 7
- Event type: modified
- Monitoring mode: realtime
- MITRE ATT&CK mapping: T1565.001

**Analyst interpretation:** The modification was consistent with the deliberate editing of project documentation. The alert demonstrates that Wazuh detected a file-integrity change, but does not indicate malicious activity.

**Status:** README modification confirmed. Detection of the separate temporary test file remains unverified.


---

### Screenshot 08 — Windows Agent FIM Configuration

**Filename:** `08-wazuh-fim-configuration.png`

**Location:** `evidence/screenshots/`

**Description:** Inspection of the Windows Wazuh agent's syscheck configuration.

**Observation:** FIM is enabled. The configuration specifies a scheduled scan frequency of 43,200 seconds (12 hours), with real-time monitoring enabled for selected Windows directories and the user's Documents directory.

**Analyst interpretation:** The temporary directory used for the SIEM baseline test does not appear among the explicitly configured monitoring paths shown. This is a likely explanation for why the test file was not detected through the existing FIM configuration.

**Status:** Monitoring scope inspected. Controlled validation of the temporary directory remains outstanding.


---

### Screenshot 09 — Filesystem Exclusions

**Filename:** `09-wazuh-fim-filesystem-exclusions.png`

**Location:** `evidence/screenshots/`

**Description:** Inspection of filesystem exclusions in the Wazuh agent configuration.

**Observation:** The Windows Startup directory is monitored in real time, while the `desktop.ini` file is explicitly excluded.

**Analyst interpretation:** Exclusions can reduce unnecessary integrity alerts, but must be reviewed to ensure they do not conceal security-relevant changes.

### Screenshot 10 — Additional FIM Exclusions

**Filename:** `10-wazuh-fim-additional-exclusions.png`

**Location:** `evidence/screenshots/`

**Description:** Inspection of additional regular-expression-based filesystem exclusions.

**Observation:** Files matching extensions including `.log`, `.jpg`, `.png` and `.evtx` are excluded from FIM monitoring.

**Analyst interpretation:** FIM exclusions affect file integrity visibility. They do not, by themselves, establish whether other telemetry collection mechanisms are enabled or disabled.

**Status:** Filesystem monitoring paths and visible exclusions documented. Controlled validation of monitoring coverage remains outstanding.

---

### Screenshot 11 – Wazuh Service and TEMP Directory

**Filename:** `11-wazuh-service-and-temp-path.png`

**Location:** `evidence/screenshots/`

**Description:** PowerShell output confirming that the Wazuh Windows Agent service is running and identifying the TEMP directory path for the current user session.

**Observation:** The Wazuh service (WazuhSvc) is running. The TEMP environment variable resolves to `C:\Users\lucas\AppData\Local\Temp`.

**Status:** Agent service availability confirmed. Directory monitoring configuration still requires validation.

---

### Screenshot 12 – Wazuh Configuration Backup Verification

**Filename:** `12-wazuh-config-backup-verified.png`

**Location:** `evidence/screenshots/`

**Description:** PowerShell output confirming the existence of the Wazuh Windows Agent configuration file and successful creation of a backup.

**Observation:** The configuration file exists at `C:\Program Files (x86)\ossec-agent\ossec.conf`. A backup was created at `ossec.conf.backup`, and its existence was verified.

**Status:** Configuration backup successfully created. Ready for controlled FIM configuration changes.

---


### Screenshot 13 – Windows User Profiles and Directory Validation

**Filename:** `13-windows-user-and-temp-directory-validation.png`

**Location:** `evidence/screenshots/`

**Description:** PowerShell output identifying the current Windows user profile, available local user profiles, and the existence of the Documents directories associated with the administrator and daily-use accounts.

**Observation:**
- Current PowerShell identity: `desktop-njvchhe\lucas`.
- Current user profile: `C:\Users\lucas`.
- Available profiles include `lucas`, `Lucas (Daily)`, `Public`, and `WsiAccount`.
- Both the `Lucas (Daily)` Documents directory and the current administrator's Documents directory exist.

**Security Relevance:** The endpoint uses separate administrative and standard daily-use accounts. Maintaining this separation supports the principle of least privilege by reducing the need to perform routine activities with administrative permissions.

**Status:** User profiles identified. Lucas (Daily) selected as the primary account for routine endpoint security testing.

---

### Screenshot 14 – Daily and Administrator TEMP Directory Validation

**Filename:** `14-daily-and-admin-temp-path-validation.png`

**Location:** `evidence/screenshots/`

**Description:** PowerShell validation of the TEMP directory paths belonging to the Daily and Administrator Windows accounts.

**Observation:** The `whoami` command confirms that the current session is running under the Administrator account. Both TEMP directory paths exist, and the Daily user's TEMP directory was successfully inspected.

**Status:** Validation completed – correct directory paths identified for subsequent Wazuh FIM configuration.

---

### Screenshot 15 – Updated Wazuh FIM Directory Configuration

**Filename:** `15-wazuh-fim-directory-configuration.png`

**Location:** `evidence/screenshots/`

**Description:** Updated Wazuh Syscheck configuration showing real-time file integrity monitoring for Windows System32, the Daily user's Documents directory, and the Daily user's TEMP directory.

**Observation:** A new real-time monitoring entry was added for `C:\Users\Lucas (Daily)\AppData\Local\Temp`. Existing monitored directories and ignore rules were preserved.

**Status:** Configuration updated – pending agent restart and functional validation.

---

### Screenshot 16 – Wazuh FIM Test File Creation

**Filename:** `16-wazuh-fim-test-file-creation.png`

**Location:** `evidence/screenshots/`

**Description:** PowerShell creation and verification of a test file inside the Daily user's TEMP directory configured for Wazuh real-time monitoring.

**Observation:** A harmless test file was created, and its path, size, and modification timestamp were retrieved successfully.

**Status:** Test file created – awaiting Wazuh detection confirmation.

---


## Infrastructure Troubleshooting and Recovery

### Incident: Wazuh Services Unavailable Due to Disk Exhaustion

**Date:** 26 November 2026  
**Environment:** Ubuntu Wazuh Server  
**Affected components:** Wazuh Indexer, Wazuh Manager and Wazuh Dashboard

### 1. Incident Summary

During routine project work, the Wazuh Dashboard became unavailable and displayed:

`Wazuh dashboard server is not ready yet`

Initial investigation revealed repeated connection errors in the Dashboard logs:

`ECONNREFUSED 127.0.0.1:9200`

The Wazuh Manager was also failing to start.

Further investigation revealed that the Ubuntu root filesystem had reached 100% utilisation, with no available disk space.

### 2. Investigation and Diagnosis

The following commands were used to investigate disk utilisation and identify the source of storage consumption.

```bash
# Check filesystem capacity
df -h /

# Check inode utilisation
df -i

# Identify large directories under /var
sudo du -xh /var --max-depth=1 | sort -h

# Inspect Wazuh storage consumption
sudo du -xh /var/ossec --max-depth=1 | sort -h

# Investigate Wazuh queue storage
sudo du -xh /var/ossec/queue --max-depth=2 | sort -h

# Inspect vulnerability updater temporary files
sudo ls -lah /var/ossec/queue/vd_updater/tmp
```

The investigation identified:

`/var/ossec/queue/vd_updater/tmp`

This directory contained approximately **17 GB** of temporary updater data.

The Indexer logs also showed:

`No space left on device`

This supported disk exhaustion as the primary cause of the service disruption.

### 3. Service State Investigation

The following commands were used to inspect and verify service states.

```bash
sudo systemctl status wazuh-manager --no-pager

sudo systemctl stop wazuh-manager

sudo systemctl is-active wazuh-manager

sudo systemctl show wazuh-manager \
-p ActiveState -p SubState

# Check running Wazuh-related processes
pgrep -af wazuh
```

The Manager was in a failed state, and no Manager process was running.

The Indexer and Dashboard processes were still present.

### 4. Remediation: Temporary Storage Cleanup

After confirming that the Manager was stopped, the contents of the updater's temporary directory were removed.

```bash
sudo find /var/ossec/queue/vd_updater/tmp \
-mindepth 1 -maxdepth 1 -exec rm -rf -- {} +
```

**Important:** The cleanup targeted only the contents of the temporary updater directory. The vulnerability database and other Wazuh queue data were preserved.

The following commands were used to verify the result:

```bash
sudo du -sh /var/ossec/queue/vd_updater/tmp

df -h /
```

### 5. Recovery Results

| Metric | Before | After |
|---|---:|---:|
| Root filesystem utilisation | 100% | 62% |
| Available disk space | 0 GB | Approximately 15 GB |
| Updater temporary directory | Approximately 17 GB | 4 KB |

The cleanup recovered approximately 15 GB of available disk space.

### 6. Restoring Wazuh Services

Services were restored in dependency order.

**Step 1: Restart the Indexer**

```bash
sudo systemctl restart wazuh-indexer

sudo systemctl is-active wazuh-indexer
```

The Indexer returned `active`.

Connectivity was tested using:

```bash
curl -k -s -o /dev/null \
-w '%{http_code}\n' https://127.0.0.1:9200
```

The endpoint returned HTTP `401`, confirming that the Indexer was reachable and responding, but required authentication.

**Step 2: Start the Manager**

```bash
sudo systemctl start wazuh-manager

sudo systemctl is-active wazuh-manager
```

The Manager returned `active`.

**Step 3: Restart the Dashboard**

```bash
sudo systemctl restart wazuh-dashboard

sudo systemctl is-active wazuh-dashboard
```

The Dashboard returned to service and became accessible through the browser.

**Final service verification:**

```bash
systemctl is-active \
wazuh-indexer \
wazuh-manager \
wazuh-dashboard
```

All three services returned `active`.

### 7. Outcome

The Wazuh environment was successfully recovered without reinstalling the platform or deleting its vulnerability database.

The incident demonstrated the importance of:

- Monitoring server disk utilisation.
- Understanding Wazuh's storage architecture.
- Investigating service dependencies.
- Distinguishing service failures from underlying infrastructure problems.
- Performing controlled remediation while preserving security telemetry and database information.

### 8. Consultant Recommendations

For a production deployment, the following measures would be recommended:

1. Establish disk utilisation alerts before storage reaches critical levels.
2. Review vulnerability feed update and temporary storage behaviour.
3. Define appropriate storage retention and housekeeping procedures.
4. Allocate sufficient storage capacity based on expected telemetry volume and retention requirements.
5. Monitor Wazuh service health and establish recovery procedures.
6. Maintain tested backups and recovery documentation.

### 9. Evidence

| Evidence ID | Description |
|---|---|
| Screenshot 17 | Wazuh Indexer, Manager and Dashboard all showing active after recovery |

**Project status:** Infrastructure recovered. Final Windows endpoint and FIM validation remains pending.

---


---

# Project 01: Enterprise SIEM Validation & Telemetry Baseline

## 11. Project Overview

This project involved deploying, configuring, validating and troubleshooting a centralized Security Information and Event Management (SIEM) environment using Wazuh.

The objective was to establish endpoint visibility, validate security telemetry collection, test File Integrity Monitoring (FIM), and investigate a service availability incident affecting the SIEM infrastructure.

The lab consisted of:

- **SIEM Server:** Ubuntu Linux
- **SIEM Platform:** Wazuh 4.14.6
- **Endpoint:** Windows 11 Pro Education
- **Endpoint Agent:** Wazuh Agent 4.14.6
- **Virtualization:** VMware Workstation Pro
- **Endpoint Name:** Lucas-PC
- **Agent ID:** 001
- **Server IP:** 192.168.80.131
- **Endpoint IP:** 192.168.80.1

## 12. Endpoint Connectivity Validation

The Windows endpoint was successfully enrolled and connected to the Wazuh Manager.

Agent status was verified from the Ubuntu server using:

```bash
sudo /var/ossec/bin/agent_control -l
```

The endpoint appeared in the agent list with the following details:

- Agent Name: Lucas-PC
- Agent ID: 001
- Status: Active

The endpoint was also visible in the Wazuh Dashboard.

This confirmed successful communication between the Windows agent and the centralized Wazuh infrastructure.

## 13. File Integrity Monitoring Configuration

File Integrity Monitoring (FIM) was configured to monitor selected Windows directories for changes.

In addition to the existing monitored locations, the following directory was configured for real-time monitoring:

```text
C:\Users\Lucas (Daily)\AppData\Local\Temp
```

The Windows agent configuration file was:

```text
C:\Program Files (x86)\ossec-agent\ossec.conf
```

The directory was added within the existing `<syscheck>` configuration section:

```xml
<directories realtime="yes">C:\Users\Lucas (Daily)\AppData\Local\Temp</directories>
```

After updating the configuration, the Wazuh agent service was restarted and its running state verified.

```powershell
Restart-Service WazuhSvc
Get-Service WazuhSvc
```

## 14. FIM Functional Validation

A test file named `Wazuh-FIM-Test.txt` was used to validate file integrity monitoring.

Test location:

```text
C:\Users\Lucas (Daily)\AppData\Local\Temp\Wazuh-FIM-Test.txt
```

Three file operations were tested:

### 14.1 File Creation

A test file was created in the monitored directory.

The earlier FIM validation also produced a file-added event for a test file in the Documents directory.

Observed event details for that earlier test:

- Decoder: `syscheck_new_entry`
- Rule ID: `554`
- Rule Level: `5`
- Event: `added`
- Monitoring Mode: `realtime`

### 14.2 File Modification

The contents of `Wazuh-FIM-Test.txt` were modified using PowerShell.

```powershell
$testFile = "C:\Users\Lucas (Daily)\AppData\Local\Temp\Wazuh-FIM-Test.txt"

Add-Content -Path $testFile -Value "Modification test - Wazuh FIM validation"
```

Wazuh detected the integrity change.

Observed event details:

| Field | Result |
|---|---|
| Agent | Lucas-PC |
| Event Description | Integrity checksum changed |
| Rule ID | 550 |
| Rule Level | 7 |
| Event Count | 1 |

This demonstrated that Wazuh detected a change in the monitored file's integrity information.

### 14.3 File Deletion

The test file was deleted using:

```powershell
Remove-Item -Path $testFile

Test-Path $testFile
```

PowerShell confirmed that the file no longer existed.

Wazuh generated a file-deletion event.

Observed event details:

| Field | Result |
|---|---|
| Agent | Lucas-PC |
| Event Description | File deleted |
| Rule ID | 553 |
| Rule Level | 7 |

### FIM Validation Result

All three FIM operations were validated across the available evidence:

| Operation | Detection result |
|---|---|
| File creation | Detected |
| File modification | Detected |
| File deletion | Detected |

The creation evidence included the earlier Documents-directory test, while modification and deletion were confirmed for the TEMP-directory test file.

## 15. SIEM Service Availability Incident

During the project, the Wazuh Dashboard became unavailable and displayed:

```text
Wazuh server is not ready yet
```

Initial investigation revealed an indexer connection error:

```text
ECONNREFUSED 127.0.0.1:9200
```

The following command was used to inspect the Wazuh services:

```bash
sudo systemctl status wazuh-dashboard wazuh-indexer wazuh-manager --no-pager
```

The investigation established that:

- Wazuh Indexer was running.
- Wazuh Dashboard was running.
- Wazuh Manager had failed to start.
- The Ubuntu root filesystem had reached 100% utilization.

Disk usage was inspected using:

```bash
df -h
df -i
```

The inode check showed that inode exhaustion was not the cause.

Further investigation identified substantial disk consumption under:

```text
/var/ossec/queue/vd_updater/tmp
```

The updater temporary directory contained approximately 17 GB of data, contributing to the exhausted root filesystem.

Disk usage was investigated using:

```bash
sudo du -h --max-depth=1 /var/ossec/queue
sudo du -h --max-depth=1 /var/ossec/queue/vd_updater/tmp
```

## 16. Incident Recovery and Service Restoration

After identifying the disk-space issue, the contents of the vulnerability detection updater's temporary directory were cleared.

Command executed:

```bash
sudo find /var/ossec/queue/vd_updater/tmp -mindepth 1 -maxdepth 1 -exec rm -rf -- {} +
```

The operation reduced the temporary directory's usage from approximately 17 GB to 4 KB.

The root filesystem's utilization decreased from 100% to approximately 62%, restoring around 15 GB of available space.

The Wazuh services were subsequently restored.

### Indexer verification

```bash
sudo systemctl restart wazuh-indexer
sudo systemctl is-active wazuh-indexer
```

The indexer returned:

```text
active
```

Connectivity was checked with:

```bash
curl -k -s -o /dev/null -w '%{http_code}\n' https://127.0.0.1:9200
```

The response was:

```text
401
```

This indicated that the indexer endpoint was reachable and responding with an authentication requirement.

### Manager verification

```bash
sudo systemctl start wazuh-manager
sudo systemctl is-active wazuh-manager
```

The manager returned:

```text
active
```

### Dashboard verification

```bash
sudo systemctl restart wazuh-dashboard
```

The dashboard became accessible again.

### Final consolidated service check

```bash
systemctl is-active wazuh-indexer wazuh-manager wazuh-dashboard
```

All three services returned an active state.

The Windows endpoint was subsequently confirmed active in the Wazuh Manager and Dashboard.

## 17. Security and Operational Lessons

This project provided practical experience in:

1. **Centralized security monitoring:** Understanding how endpoint agents communicate with a SIEM platform.
2. **Endpoint visibility:** Monitoring Windows systems through Wazuh agents.
3. **File Integrity Monitoring:** Detecting file creation, modification and deletion.
4. **Event analysis:** Interpreting Wazuh rule IDs, severity levels, event descriptions and endpoint information.
5. **Infrastructure troubleshooting:** Investigating service failures and disk-space exhaustion.
6. **Incident recovery:** Restoring SIEM services and validating endpoint connectivity.
7. **Operational documentation:** Recording investigation steps, commands, observations and recovery evidence.

An important lesson from the FIM exercise is that an alert does not automatically indicate malicious activity. The analyst must establish context, investigate the event and determine whether the activity is expected or suspicious.

Similarly, a SIEM outage is not necessarily an attack. Infrastructure health, storage utilization and service dependencies must also be investigated.

## 18. Project Outcome

The project successfully established and validated a centralized Wazuh monitoring environment with a connected Windows endpoint.

The following objectives were achieved:

- Wazuh Manager, Indexer and Dashboard successfully restored and verified.
- Windows endpoint successfully reconnected to the Wazuh Manager.
- Real-time FIM monitoring configured for the Windows TEMP directory.
- File creation, modification and deletion detection validated.
- SIEM infrastructure availability incident investigated and recovered.
- Technical evidence and operational findings documented.

**Project Status: Technically validated and ready for portfolio review.**

## 19. Evidence

Screenshots are stored in:

```text
evidence/screenshots/
```

Relevant evidence includes:

- Screenshot 17: Consolidated Wazuh service recovery showing all three services active.
- Screenshot 18: FIM modification and deletion events in the Wazuh Dashboard.

Earlier screenshots document the initial agent configuration, FIM setup and file-creation validation.
