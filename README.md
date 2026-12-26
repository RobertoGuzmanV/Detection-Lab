# Splunk Enterprise Detection Lab

*****NOT COMPLETE*****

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
- The BOTS v3 dataset
- Splunk Search & Reporting

## Before you install 
- Use a Windows account with admin rights
- Prepare a password you can remember
- Know the first web address (http://localhost:8000)
- Pick a simple workspace folder (C:\SOC-Labs\Downloads)


## Lab Setup

1. Go to the [Splunk Enterprise download page](https://www.splunk.com/en_us/download/splunk-enterprise.html). If prompted, create a Splunk account and sign in.   
2. Download the Windows MSI installer
3. Run the installer as administrator
4. Create the Splunk admin account
5. Finish installation and open Splunk Web
6. Log in and confirm the interface works

<img width="1840" height="855" alt="image" src="https://github.com/user-attachments/assets/80e7777e-53b9-4094-8abe-618b3b591601" />

<img width="1328" height="1184" alt="image" src="https://github.com/user-attachments/assets/1a77d9f7-3be2-44ae-be12-c57494d4fcf2" />

<img width="1454" height="1082" alt="image" src="https://github.com/user-attachments/assets/43bc7a75-01d2-4ba4-9577-667e766d860b" />

<img width="1482" height="1062" alt="image" src="https://github.com/user-attachments/assets/243609f3-ab28-4eb1-b16f-b3006f545be8" />

## Use AI to create a Splunk investigation lab

1. Use any AI of your choice and upload the following [script](https://github.com/RobertoGuzmanV/Detection-Lab/blob/main/SOC%20L1%20LAB%20%2B%20SPLUNK%20LOG%20GENERATOR).
You should receive an HTML and JSON file. Rename both files accordingly and save them in the directory above. 

<img width="946" height="529" alt="image" src="https://github.com/user-attachments/assets/2e77d0ea-8c8f-4764-840d-8c0fb8f06603" />

2. Double click the HTML link to view practice questions

<img width="1207" height="859" alt="image" src="https://github.com/user-attachments/assets/b002ecdd-2c35-444d-9df1-f7855850f7aa" />

3. Upload JSON file to settings - Add Data - Upload (Select JSON File) - Next - Set Index Name to Ticket1_AI - Review Submit 

<img width="1067" height="711" alt="image" src="https://github.com/user-attachments/assets/627d1629-fb59-43f9-ab04-a813cc28d47e" />

<img width="1069" height="544" alt="image" src="https://github.com/user-attachments/assets/f759a822-18bb-472a-ab16-1e1fefff48d7" />

4. If you get the following Time format error set Source Type to Structured - json_no_timestamp 

<img width="1916" height="865" alt="image" src="https://github.com/user-attachments/assets/7db77629-0cd0-47f0-a31a-35f098588d80" />

5. To view events click Search & Reporting - Search for Index Name you selected - set time range to All time & switch mode to verbose

<img width="1913" height="903" alt="image" src="https://github.com/user-attachments/assets/9e3d8c0e-24eb-4aea-8d20-f1f6ea41fb56" />


## Review and answer questions

*Figure 1: Splunk Enterprise and the BOTS v3 dataset setup.*

<br><br><br><br>

<img width="910" height="722" alt="Splunk services screenshot" src="https://github.com/user-attachments/assets/2c0e0e2d-9819-4ea9-b799-2ebcea32080d" />

<br><br><br><br>

*Figure 2: Restart Splunk services shown in the Windows Services console.*

<br><br><br><br>

## Investigation Questions

Using the `botsv3` index, I investigated:

1. Which sourcetypes appear most often?

   
   index=botsv3 earliest=0 | stats count by sourcetype | sort 0 - count
   
2. Which hosts generate the highest event volume?


   index=botsv3| top host
   
3. Which sourcetypes are associated with each host?


   index=botsv3 earliest=0 | stats count by host sourcetype | sort 0 host - count
   
4. Which Windows hosts appear in the WinHostMon data, and what operating systems are they running?


   index=botsv3 earliest=0 sourcetype="WinHostMon" | dedup host, OS | table host, OS
   
5. Which operating system versions appear, and how many hosts use each one?


   index=botsv3 earliest=0 sourcetype="WinHostMon" | dedup host, OS | stats count by OS | sort 0 - count

