# SMTP-Enumeration
Performed SMTP enumeration using Nmap to identify mail services and gather server information during reconnaissance.

### Cybersecurity Project Report
- Project Type: Personal Cybersecurity Practice Lab
- Domain: Ethical Hacking / Enumeration
- Tool Used: Nmap
- Prepared By: A Abhishek

### Overview
This project was performed as a personal cybersecurity practice lab to understand how SMTP enumeration is carried out using Nmap. The objective of this lab was to identify SMTP services, enumerate mail-related information, and understand how attackers and ethical hackers gather information about SMTP servers during the reconnaissance phase. This project provided practical exposure to service enumeration techniques and demonstrated how SMTP servers can reveal useful information when not properly secured.

### Contents
1.	Introduction
2.	Objectives
3.	Tools Used
4.	Methodology
5.	SMTP Enumeration using Nmap
6.	Observations
7.	Challenges Faced
8.	Conclusion

 ### Introduction
SMTP (Simple Mail Transfer Protocol) is a communication protocol used for sending emails across networks and the internet. SMTP servers are responsible for transmitting and routing email messages between mail servers.
SMTP enumeration is a technique used during penetration testing and ethical hacking to gather information from SMTP services. This process helps identify valid users, supported commands, mail server details, and service configurations. Since SMTP services often run on ports 25, 2525, or 587, they can sometimes expose useful information if not configured securely. In this lab, Nmap was used to scan and enumerate SMTP services running on the target system.

### Objectives
The objectives of this project are:
-	To understand the concept of SMTP enumeration
-	To identify SMTP services running on a target system
-	To use Nmap for SMTP service enumeration
-	To gather information about SMTP configurations and supported services
-	To understand the importance of securing mail servers
-	To gain practical exposure to enumeration techniques used in cybersecurity

 ### Tools Used
-	Kali Linux
-	Nmap
-	Linux Terminal
-	Target IP Address / SMTP Server
-	Internet or Local Lab Environment

 ### Methodology
The following steps were performed during this project:
1.	Opened the Kali Linux terminal.
2.	Verified connectivity with the target system.
3.	Used Nmap to scan for SMTP services.
4.	Performed SMTP enumeration using Nmap NSE scripts.
5.	Analyzed the results obtained from the scan.
6.	Documented the identified SMTP information.

### SMTP Enumeration using Nmap
#### Step 1: Open Terminal
The Linux terminal was opened in the Kali Linux environment.

<img width="975" height="731" alt="image" src="https://github.com/user-attachments/assets/67efa9ea-bb9e-4d28-9fa0-4fb74aee599f" />

#### Step 2: Scan for SMTP Services
The following command was used to identify SMTP services on the target system:
> "nmap -p 25 --script=smtp-open-relay 10.10.1.19"
This command scanned the target for SMTP-related ports.

<img width="975" height="731" alt="image" src="https://github.com/user-attachments/assets/6d8bdd23-c406-4d65-bdce-a6e9cff1a816" />

#### Step 3: Perform SMTP Enumeration
Nmap NSE scripts were used to enumerate SMTP information:
> "nmap -p 25 --script=smtp-commands 10.10.1.19"
The script attempted to enumerate valid SMTP users from the target server.

#### Step 4: Analyze the Results
The scan results displayed:
-	SMTP service status
-	Open SMTP ports
-	Mail server information
-	Possible valid users (if enumeration was successful)
-	SMTP banner details

The collected information helps in understanding how SMTP servers may expose sensitive information.

<img width="975" height="731" alt="image" src="https://github.com/user-attachments/assets/7d6af6df-6db3-460d-936a-b938a6a1182d" />

### Observations
During the lab activity, the following observations were made:
-	Nmap successfully identified SMTP services running on the target system.
-	SMTP ports such as port 25 were found open.
-	SMTP banner information was displayed.
-	Enumeration scripts attempted to retrieve valid user-related information.
-	The scan demonstrated how insecure SMTP configurations may reveal sensitive details.

This lab helped in understanding the importance of securing email services and restricting unnecessary information disclosure.

### Challenges Faced
Some challenges encountered during the project were:
-	Certain SMTP servers blocked enumeration attempts.
-	Firewall configurations restricted access to some ports.
-	Enumeration results varied depending on the server configuration.
-	Some NSE scripts required proper syntax and permissions.

These issues were resolved by verifying commands and using accessible test environments.

### Conclusion
This project provided practical understanding of SMTP enumeration using Nmap. The lab demonstrated how ethical hackers and penetration testers gather information from SMTP services during the reconnaissance phase. Using Nmap and NSE scripts, SMTP-related information such as open ports, banners, and possible user information was analyzed successfully. The project also highlighted the importance of properly securing mail servers to prevent information leakage. The knowledge gained from this lab can be useful for penetration testing, vulnerability assessment, and network security analysis.
