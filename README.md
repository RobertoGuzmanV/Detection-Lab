# Splunk Enterprise Detection Lab

## Objective

This project showcases the installation of Splunk Enterprise and the ingestion and analysis of security logs in a controlled lab. It explores event data, uncovers patterns, and demonstrates how Splunk searches can help answer investigation questions.

## Skills Practiced

- Searching and filtering events in Splunk
- Exploring sourcetypes, hosts, and event volumes
- Reviewing Windows host, authentication, and file share logs
- Interpreting log fields and correlating events across timeframes
- Distinguishing true positives from benign activity and red herrings

## Tools and Data

- Splunk Enterprise
- AI-generated JSON/JSONL datasets
- Splunk Search & Reporting

## Before You Install

- Use a Windows account with administrator rights.
- Prepare a password you can remember.
- Note the Splunk Web address: `http://localhost:8000`.
- Choose a simple workspace folder, such as `C:\SOC-Labs\Downloads`.

## Lab Setup

1. Go to the [Splunk Enterprise download page](https://www.splunk.com/en_us/download/splunk-enterprise.html). If prompted, create a Splunk account and sign in.
2. Download the Windows MSI installer.
3. Run the installer as an administrator.
4. Create the Splunk administrator account.
5. Finish the installation and open Splunk Web.
6. Log in and confirm that the interface works.

<img width="1840" height="855" alt="image" src="https://github.com/user-attachments/assets/80e7777e-53b9-4094-8abe-618b3b591601" />

<img width="1328" height="1184" alt="image" src="https://github.com/user-attachments/assets/1a77d9f7-3be2-44ae-be12-c57494d4fcf2" />

<img width="1454" height="1082" alt="image" src="https://github.com/user-attachments/assets/43bc7a75-01d2-4ba4-9577-667e766d860b" />

<img width="1482" height="1062" alt="image" src="https://github.com/user-attachments/assets/243609f3-ab28-4eb1-b16f-b3006f545be8" />

## Lab 1: PowerShell Execution Investigation

### Generate and Ingest the Dataset

1. Use an AI tool of your choice and upload the following [prompt script](https://github.com/RobertoGuzmanV/Detection-Lab/blob/main/SOC%20L1%20LAB%20%2B%20SPLUNK%20LOG%20GENERATOR). You should receive an HTML lab file and a JSON log file. Rename both files as needed and save them in `C:\SOC-Labs\Downloads`.

<img width="946" height="529" alt="image" src="https://github.com/user-attachments/assets/2e77d0ea-8c8f-4764-840d-8c0fb8f06603" />

2. Double-click the HTML file to view the practice questions.

<img width="1207" height="859" alt="image" src="https://github.com/user-attachments/assets/b002ecdd-2c35-444d-9df1-f7855850f7aa" />

3. Upload the JSON file by going to **Settings → Add Data → Upload**. Select the file, click **Next**, set the index name to `Ticket1_AI`, review the settings, and submit.

<img width="1067" height="711" alt="image" src="https://github.com/user-attachments/assets/627d1629-fb59-43f9-ab04-a813cc28d47e" />

<img width="1069" height="544" alt="image" src="https://github.com/user-attachments/assets/f759a822-18bb-472a-ab16-1e1fefff48d7" />

4. If you get a time-format error, set the sourcetype to **Structured → json_no_timestamp**.

<img width="1916" height="865" alt="image" src="https://github.com/user-attachments/assets/7db77629-0cd0-47f0-a31a-35f098588d80" />

5. Open **Search & Reporting**, search for your index, set the time range to **All time**, and switch the search mode to **Verbose**.

<img width="1916" height="764" alt="image" src="https://github.com/user-attachments/assets/7d351f3d-8ed9-4cbb-9b59-701991de0539" />

### Mission Brief

Investigate an alert for PowerShell execution on a finance workstation. Establish who ran it, what it did, whether it contacted an external destination, and whether the available evidence supports escalation or a benign disposition. Use the provided events as your source of truth.

### Questions & Analysis

1. **Which host and account are at the center of the alert?**

   **Answer:** `FIN-WS-023` / `CORP\jlee`

   The SOC ticket provides the affected host and user details.

   <img width="1106" height="377" alt="image" src="https://github.com/user-attachments/assets/09564973-15d2-4566-b74b-4a3aa4b05817" />

2. **What process was flagged, and what parent process launched it?**

   **Answer:** The flagged process was `powershell.exe`, launched by `explorer.exe`.

   Query used: `index="ticket1_ai" powershell.exe time="2026-04-17T09:14:00Z"`

   <img width="1664" height="692" alt="image" src="https://github.com/user-attachments/assets/3e70530a-147e-4883-b881-124911185ebb" />

3. **What task does the PowerShell command appear to perform?**

   **Answer:** `Get-ComputerInfo | Out-File C:\ProgramData\IT\inventory.txt`

   <img width="1664" height="692" alt="image" src="https://github.com/user-attachments/assets/d4b12029-2327-4be3-96a9-21ef2d1ca56d" />

4. **What evidence links the activity to routine IT inventory rather than an unknown user action? Give one corroborating detail.**

   **Answer:** The user is an IT support technician, and the endpoint records show a matching approved inventory task and local output file. Writing `Get-ComputerInfo` output to `inventory.txt` is consistent with routine IT maintenance.

5. **Do the supplied DNS and firewall events show PowerShell contacting an external destination during this window? State the evidence-based answer.**

   **Answer:** The available telemetry is insufficient to confirm external contact. No DNS or firewall records show an external connection attributable to this PowerShell activity.

   <img width="1661" height="301" alt="image" src="https://github.com/user-attachments/assets/fde73818-a294-4650-b492-8f35ba425676" />

6. **Choose a disposition and justify it using at least two pieces of evidence.**

   **Answer:** **False Positive.** The command matches routine IT inventory activity performed by an authorized IT account, and the supplied DNS and firewall telemetry show no external network connections.

## Lab 2: Brute Force & Unauthorized Share Access

### Generate and Ingest the Dataset

Follow the same generation and upload steps from Lab 1, ingesting the JSONL dataset into index `ticket2_ai`.

<img width="1916" height="386" alt="image" src="https://github.com/user-attachments/assets/b1d5c54c-4fea-4b87-89eb-6553443529b8" />

### Mission Brief

Investigate repeated failed logon attempts (`EventID 4625`) targeting an internal file server. Determine the source IP and targeted account, confirm whether any authentication succeeded (`EventID 4624`), identify any post-authentication file share access, separate benign red herrings from the real threat, and assign the correct SOC disposition.

### Questions & Analysis

1. **What source IP is associated with the repeated failures and subsequent successful logon?**

   **Answer:** `10.20.4.77`

   Comparing failed logon counts by source IP showed that `10.20.4.77` generated the highest volume of failures.

   <img width="1659" height="843" alt="image" src="https://github.com/user-attachments/assets/193d39ab-5d59-4a54-a3cf-5d830ba7ad31" />

2. **Which domain user account was targeted by the password guessing burst?**

   **Answer:** `CORP\mgarcia`

   Grouping the failed logon burst from `10.20.4.77` showed only one targeted account.

   <img width="1593" height="796" alt="image" src="https://github.com/user-attachments/assets/f10c8b88-66da-48c9-88f5-5e0c621352e5" />

3. **Which internal server received the failed logon burst and subsequent share access?**

   **Answer:** `SRV-FILE-02`

   `SRV-FILE-02` was the host targeted by the authentication attempts and share access from `10.20.4.77`.

   <img width="1652" height="775" alt="image" src="https://github.com/user-attachments/assets/05ebce08-b5d0-454e-92bf-0736770e1193" />

4. **Correlate `EventID 4625` and `4624` for `10.20.4.77`. How many failed logons occurred before the successful logon?**

   **Answer:** `18`

   Query used: `index="ticket2_ai" EventID IN (4624, 4625) IpAddress="10.20.4.77" | stats count by EventID`

   <img width="1678" height="374" alt="image" src="https://github.com/user-attachments/assets/2a7d33a3-f83c-4433-87a0-0580ddad973d" />

5. **What is the exact UTC timestamp (`YYYY-MM-DDTHH:MM:SSZ`) of the successful `EventID 4624` logon from `10.20.4.77`?**

   **Answer:** `2026-12-29T09:14:34Z`

   Query used: `index="ticket2_ai" EventID=4624 IpAddress="10.20.4.77"`

   <img width="1664" height="778" alt="image" src="https://github.com/user-attachments/assets/3c13ea7c-7a68-4068-8963-e94ac310df90" />

6. **Which network share on `SRV-FILE-02` was accessed using LogonID `0x9A4F2C1` shortly after the successful logon?**

   **Answer:** `\\*\Finance_Restricted`

   Query used (`04:14:34` EST corresponds to `09:14:34Z` UTC): `index="ticket2_ai" earliest="12/29/2026:04:14:34" latest=now IpAddress="10.20.4.77" LogonID="0x9A4F2C1"`

   <img width="1652" height="846" alt="image" src="https://github.com/user-attachments/assets/770fce1a-9b3a-433a-ac2c-dca940068578" />

7. **Another user account generated 2 `EventID 4625` failures around `08:41Z` before logging in normally via Kerberos. Which user account is this benign red herring?**

   **Answer:** `CORP\jlee`

   Query used: `index="ticket2_ai" earliest="12/29/2026:03:40:00" latest=now Kerberos EventID=4625`

   <img width="1653" height="840" alt="image" src="https://github.com/user-attachments/assets/9d2518ff-3423-49e4-8789-443edc112194" />

8. **Based on the correlated evidence (failed burst, confirmed `4624` success, and sensitive file reads), what is the correct SOC disposition?**

   **Answer:** **True Positive.** There were 18 failed logon attempts from `10.20.4.77` targeting `CORP\mgarcia` on `SRV-FILE-02`, followed by a confirmed successful logon (`2026-12-29T09:14:34Z`) and unauthorized access to `\\*\Finance_Restricted`.
