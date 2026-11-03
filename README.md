# Splunk Enterprise Detection Lab

## Objective

This project used Splunk Enterprise to ingest and analyze security logs in a controlled lab environment. The goal was to explore event data, identify patterns, and practice answering investigation questions with Splunk searches.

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

## Lab Setup

1. Install Splunk Enterprise and make sure the service is running.
2. Obtain the BOTS v3 dataset from its official source and follow its installation instructions.
3. Restart Splunk if required, then confirm that the `botsv3` index is available.

<img width="1733" height="514" alt="Splunk and BOTS v3 setup screenshot" src="https://github.com/user-attachments/assets/37b81e67-8cd2-4b3b-bf75-6bedc4a09eb3" />

<br><br><br><br>

*Figure 1: Splunk Enterprise and the BOTS v3 dataset setup.*

<br><br><br><br>

<img width="910" height="722" alt="Splunk services screenshot" src="https://github.com/user-attachments/assets/2c0e0e2d-9819-4ea9-b799-2ebcea32080d" />

<br><br><br><br>

*Figure 2: Restart Splunk services shown in the Windows Services console.*

<br><br><br><br>

## Investigation Questions

Using the `botsv3` index, I investigated:

1. Which sourcetypes appear most often?
2. Which hosts generate the highest event volume?
3. Which sourcetypes are associated with each host?
4. Which Windows hosts appear in the WinHostMon data, and what operating systems are they running?
5. Which operating system versions appear, and how many hosts use each one?

## Search Examples

I used Splunk searches to answer the investigation questions. For the first question, I searched the `botsv3` index and compared event counts by sourcetype.

<!-- Add the relevant search screenshot below. -->

<img width="1733" height="514" alt="Sourcetype search results screenshot" src="ADD_IMAGE_URL_HERE" />

<br><br><br><br>

*Figure 3: Search results showing event counts by sourcetype in the `botsv3` index.*
