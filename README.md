# Splunk Enterprise Detection Lab

## Objective

This project showcases the installation of Splunk Enterprise and the ingestion and analysis of security logs in a controlled lab. It explores event data, uncovers patterns, and demonstrates how Splunk searches can help answer investigation questions.

## Skills Practiced

- Searching and filtering events in Splunk
- Exploring sourcetypes, hosts, and event volumes
- Reviewing Windows host and operating system data
- Interpreting log fields and search results
- Distinguishing potentially relevant events from unrelated data

## Tools and Data

- Splunk Enterprise
- AI-generated dataset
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

## Use AI to Create a Splunk Investigation Lab

1. Use an AI tool of your choice and upload the following [script](https://github.com/RobertoGuzmanV/Detection-Lab/blob/main/SOC%20L1%20LAB%20%2B%20SPLUNK%20LOG%20GENERATOR). You should receive an HTML file and a JSON file. Rename both files as needed and save them in the directory above.

<img width="946" height="529" alt="image" src="https://github.com/user-attachments/assets/2e77d0ea-8c8f-4764-840d-8c0fb8f06603" />

2. Double-click the HTML file to view the practice questions.

<img width="1207" height="859" alt="image" src="https://github.com/user-attachments/assets/b002ecdd-2c35-444d-9df1-f7855850f7aa" />

3. Upload the JSON file by going to **Settings → Add Data → Upload**. Select the JSON file, click **Next**, set the index name to `Ticket1_AI`, review the settings, and submit.

<img width="1067" height="711" alt="image" src="https://github.com/user-attachments/assets/627d1629-fb59-43f9-ab04-a813cc28d47e" />

<img width="1069" height="544" alt="image" src="https://github.com/user-attachments/assets/f759a822-18bb-472a-ab16-1e1fefff48d7" />

4. If you get a time-format error, set the sourcetype to **Structured → json_no_timestamp**.

<img width="1916" height="865" alt="image" src="https://github.com/user-attachments/assets/7db77629-0cd0-47f0-a31a-35f098588d80" />

5. To view the events, click **Search & Reporting**, search for the index name you selected, set the time range to **All time**, and switch the mode to **Verbose**.

<img width="1916" height="764" alt="image" src="https://github.com/user-attachments/assets/7d351f3d-8ed9-4cbb-9b59-701991de0539" />

## Review and Answer the Questions

### Mission Brief

Investigate an alert for PowerShell execution on a finance workstation. Establish who ran it, what it did, whether it contacted an external destination, and whether the available evidence supports escalation or a benign disposition. Use the provided events as your source of truth.

### Questions

1. Which host and account are at the center of the alert?

   **Answer:** `FIN-WS-023` / `CORP\jlee`

   The SOC ticket provides details about the affected host and user.

  <img width="1106" height="377" alt="image" src="https://github.com/user-attachments/assets/09564973-15d2-4566-b74b-4a3aa4b05817" />

2. What process was flagged, and what parent process launched it?

   **Answer:** The flagged process was `powershell.exe`, and the parent process was `explorer.exe`.

   I reviewed the ticket details to narrow down the search and ran the following query: `index="ticket1_ai" powershell.exe time="2026-04-17T09:14:00Z"`

<img width="1664" height="692" alt="image" src="https://github.com/user-attachments/assets/3e70530a-147e-4883-b881-124911185ebb" />

3. What task does the PowerShell command appear to perform?

   **Answer:** `Get-ComputerInfo | Out-File C:\ProgramData\IT\inventory.txt`

<img width="1664" height="692" alt="image" src="https://github.com/user-attachments/assets/d4b12029-2327-4be3-96a9-21ef2d1ca56d" />

4. What evidence links the activity to routine IT inventory rather than an unknown user action? Give one corroborating detail.

   **Answer:** The user is an IT support technician, and the endpoint records show a matching approved inventory task and local output file.

   The command gathers computer information and writes it to `inventory.txt`, which is consistent with a task IT would perform.

5. Do the supplied DNS and firewall events show PowerShell contacting an external destination during this window? State the evidence-based answer.

   **Answer:** The available telemetry is insufficient to confirm external contact. The DNS and firewall records show no external connection attributable to this PowerShell activity.

<img width="1661" height="301" alt="image" src="https://github.com/user-attachments/assets/fde73818-a294-4650-b492-8f35ba425676" />

No results were found when searching the DNS or firewall events.

6. Choose a disposition and justify it using at least two pieces of evidence.

   **Answer:** This is a false positive because the activity appears to be routine IT activity, and there was no external network activity shown in the supplied records.

## Use AI to Create a 2nd Splunk Investigation Lab

1. Follow steps from above to create and upload JSONL file

   <img width="1916" height="386" alt="image" src="https://github.com/user-attachments/assets/b1d5c54c-4fea-4b87-89eb-6553443529b8" />

## Review and Answer the Questions

### Mission Brief

??Investigate an alert for PowerShell execution on a finance workstation. Establish who ran it, what it did, whether it contacted an external destination, and whether the available evidence supports escalation or a benign disposition. Use the provided events as your source of truth.
???

1. What source IP is associated with the repeated failures and subsequent successful logon?
