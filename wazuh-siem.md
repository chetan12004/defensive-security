# Siem: Monitoring and Alerting using Wazuh

## Project Overview

## Objectives

## Tools and technologies
To complete this project the tools and technologies used are:
1. Wazuh
2. Ubuntu Server 26.04
3. Kali Linux
4. KVM/QEMU Virtual Machine Manager

## Lab architecture
The project uses a centralized SIEM architecture
with Wazuh deployed on an Ubuntu virtual machine.

The lab consists of the following components:

1. Wazuh Agent: Collects security events and system
   logs from monitored endpoints.

2. Wazuh Manager: Receives and analyzes event data
   using decoders and detection rules to generate alerts.

3. Filebeat: Forwards generated alerts to the Wazuh Indexer.

4. Wazuh Indexer: Stores and indexes security events
   for searching and analysis.

5. Wazuh Dashboard: Provides a centralized interface
   for monitoring, visualizing, and investigating alerts.
   
   <img width="482" height="1352" alt="image" src="https://github.com/user-attachments/assets/ca627790-9d29-490b-843f-f2b0ed6abb44" />

## Installation and configuration
1. Firstly installed Ubuntu Server 26.04 in my host OS and deployed the ISO image file in Virtual Machine Manager and after some steps completed the deployment of the server
along with OpenSSH Server to use the server from host itself.
2. Next Installed Wazuh in ubuntu server and logged in the browser using the credentials got after installing Wazuh.
<img width="1888" height="693" alt="Screenshot_20261215_155744" src="https://github.com/user-attachments/assets/cf3e7704-59c7-43b9-b820-0be5eb1e2e18" />
<img width="1335" height="819" alt="Screenshot_20261215_162602" src="https://github.com/user-attachments/assets/6ad36973-624e-47dd-81b1-6a0e5c77c832" />

3. Configured the ossec.conf file in /var/ossec/etc so that all events are archieved receieved by the wazuh manager. The logall and logall_json were changed from no to yes because
**enabling them can help with troubleshooting or sending unalerted events to an archive**, but it can use substantially more disk space. And logall_json will write all data in JSON format.
<img width="1257" height="575" alt="Screenshot_20261215_163405" src="https://github.com/user-attachments/assets/386453d7-2c58-4253-ba9a-09d6d3301b2d" />
<img width="1142" height="563" alt="Screenshot_20261215_163559" src="https://github.com/user-attachments/assets/415ae056-8ea7-4e81-9b4f-29df42c4ddd4" />

And restarted the wazuh manager service.
<img width="1129" height="49" alt="Screenshot_20261215_163926" src="https://github.com/user-attachments/assets/8fce7457-fd7d-4108-b0fb-e0c99fa2c4af" />

And also configured the filebeat.yml file and changed the archieves enabled from false to true.
<img width="1200" height="357" alt="Screenshot_20261215_164127" src="https://github.com/user-attachments/assets/11b32ed8-66bf-4c2f-85b6-02deed4dc457" />
<img width="598" height="273" alt="Screenshot_20261215_164219" src="https://github.com/user-attachments/assets/f86731e7-fdbb-4939-9087-441d8b654d8b" />

4. And navigated to Wazuh SIEM Dashboard Management, and clicked **create index pattern** and searched wazuh-archieves and found "wazuh-archieve-4.x.....".
Clicked next step and in time field selected **timestamp** and created the index pattern.
<img width="1856" height="582" alt="Screenshot_20261215_164513" src="https://github.com/user-attachments/assets/d7652240-1e2d-43c6-a2e8-dbfb79a57bae" />
<img width="1767" height="711" alt="Screenshot_20261215_164616" src="https://github.com/user-attachments/assets/d43a13e3-ab43-40a2-adb1-717142b43487" />
<img width="1410" height="623" alt="Screenshot_20261215_164742" src="https://github.com/user-attachments/assets/084745f0-5e35-4d1b-b6bf-922ad581d0ca" />

## Monitoring and detection use cases
## Alert investigation examples
## Screenshots
## Challenges and solutions
## Key learnings
