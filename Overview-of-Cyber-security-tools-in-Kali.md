# Types of tools in kali linux

## I.Information gathering tools in kali linux
### 1.NMAP
High-Level Summary
> With Nmap, security professionals can find live hosts on a network and perform port scanning. This app is helpful for many reasons such as identifying open ports which are vulnerable to attack by hackers, or finding the operating system in use so that vulnerabilities may be exploited.

Recommendations
> This Tool is majorly used in port scanning and security audititng

Methodologies
> Its free utility tool available in kali linux

`nmap -sn 10.0.2.0/24`

The nmap -sn 10.0.2.0/24 command is used to perform a ping scan (also known as a "ping sweep") on the specified IP address range(no port scan it helps as to speed up the scan against the network)

![image](https://github.com/ananthan05/Cyber-Security-/assets/140697378/84e1541d-1712-4f9a-bf2a-d8965267bf9c)

we will be able to find out which all host are up.

`nmap 10.0.2.1`

![image](https://github.com/ananthan05/Cyber-Security-/assets/140697378/6afa0373-e974-4bcc-90ea-555cb8766836)

will be able to understand the port number and the state and service.

`nmap -sV  10.0.2.1`

![image](https://github.com/ananthan05/Cyber-Security-/assets/140697378/64a11ebb-e8da-4288-889d-ed33b711caeb)

will be able to identify the service which is provided to that port.

`sudo nmap -O 10.0.2.1`

![image](https://github.com/ananthan05/Cyber-Security-/assets/140697378/37f4d817-6004-4bc6-9e84-011a65ac10c4)

it used to perform OS fingerprinting on the specified IP address.

`sudo nmap amrita.edu.in -Pn -F -O --osscan-guess`

![image](https://github.com/ananthan05/Cyber-Security-/assets/140697378/3f3e47bf-43de-4f23-8ade-783e7bd119c8)

-Pn: This option skips the host discovery phase. By default, Nmap performs host discovery to determine which hosts are up before scanning. Using -Pn disables this and assumes the target is online.

-F: This option enables a fast scan mode, which scans a reduced number of ports compared to a full scan. It's a quick way to gather basic information about open ports.

-O: This option instructs Nmap to perform OS detection on the target host, attempting to identify the operating system running on the target machine.

--osscan-guess: This option tells Nmap to make an educated guess about the operating system if it cannot determine it with high confidence. It's an additional step to enhance OS detection.

Service Enumeration

> Possible

### 2.Netcat

High-Level Summary
> Netcat functions as a back-end tool that allows for port scanning and port listening. In addition, you can actually transfer files directly through Netcat or use it as a backdoor into other networked systems

Recommendations
> Get Permission:Always get permission before using Netcat on any system or network.

> Use Encryption:Prefer secure protocols like SSH to keep communications encrypted.

> Mind Firewalls:Respect firewall rules on both client and server sides to avoid security alerts.

> Document Activities:Document why and how you're using Netcat, and be aware that activities may be logged.

> Be Careful with Daemons:Avoid running Netcat as a daemon unless necessary, as it can pose security risks.

> Secure File Transfers:Verify sources and destinations when using Netcat for file transfers.

> Limit Listening:Limit Netcat listening to specific IPs or networks instead of all interfaces.

> Keep Software Updated:Keep Netcat updated to fix bugs and address security issues.

> Know Network Ownership:Understand who owns the network and ensure you have the right to test it.

> Educate Team:Educate your team about Netcat's proper usage and potential risks.

> Consider Alternatives:For specific tasks, consider using more secure alternatives like SSH.

Methodologies
> Netcat methodologies include port scanning, listening on ports, file transfer, chat, remote shell, banner grabbing, and custom scripting for targeted tests

![image](https://github.com/ananthan05/Cyber-Security-/assets/140697378/57f7475a-a0a6-4e42-8851-e964d09079b2)

using netcat tool i was able to listen to the port in the same pc using loopback address.

![image](https://github.com/ananthan05/Cyber-Security-/assets/140697378/1c9dfd96-fcd7-4207-b658-2c7b0f7e6405)

Netcat command flags

Service Enumeration 
> Use Netcat to connect to specific ports on a target machine and gather information about the services running on those ports.

Example:` nc -v target_host target_port`

### 3.Dmitry

High-Level Summary
> Dmitry is a tool that quickly gathers basic information about a website or domain, like who owns it, what servers it uses, and related details, helping security professionals in early stages of investigation.

Recommendations

> Information Gathering Tool through which we can get all basic required information of it

Methodologies

> In Kali Linux only it is pre defined tool which can be used for Information Gathering Scope of this Tool is to scan possible subdomains, email addresses, tcp port scan of a host, lookup on the IP address of a host.

`dmitry -i google.com`

![image](https://github.com/ananthan05/Cyber-Security-/assets/140697378/fb9ea835-3141-4aa5-800e-1232f2608ce2)

When you run this command (dmitry -i google.com), Dmitry will perform various queries and lookups to collect information about the domain "google.com." The gathered information may include WHOIS data, DNS details, network-related information, and more.

`dmitry -w google.com`

![image](https://github.com/ananthan05/Cyber-Security-/assets/140697378/4d7448f4-52d5-4473-ac8e-6c838671de41)

When you run this command (dmitry -w google.com), Dmitry will query the WHOIS database to obtain information about the registration details, such as the domain's owner, registration date, expiration date, and related information for "google.com".

`dmitry -s google.com`

![image](https://github.com/ananthan05/Cyber-Security-/assets/140697378/55df997c-b254-4d79-9714-658221dfc7d4)

When you run this command (dmitry -s google.com), Dmitry will conduct a more extensive analysis, which may include additional domain-related details such as subdomains, network infrastructure, and other relevant information. This goes beyond the basic WHOIS lookup and provides a more in-depth view of the target domain

`dmitry -e amrita.edu`

![image](https://github.com/ananthan05/Cyber-Security-/assets/140697378/94724472-a09a-4473-8e00-75b08f9fdabd)

Perform a search for possible email addresses

Service Enumeration

> By this we can get to know which all are live application running on the system

## II. Vulnerability Analysis Tools in kali linux
 
### 1.Legion (Root)

High-Level Summary
> Legion tool is a super-extensible and semi-automated network penetration testing framework.GUI with panels and a long list of options that allow pentesters to quickly find and exploit attack vectors on hosts. It has the feature of real-time auto-saving of project results and tasks. Legion also provides services like Automatic recon and scanning with NMAP, whataweb, sslyzer, Vulners, webslayer, SMBenum, dirbuster, nikto, Hydra, and almost 100 auto-scheduled scripts are added to it. Modular functionality of Legion Tool allows users to easily customize Legion.

Recommendations
> Automatic detection of CVEs (Common Vulnerabilities and Exposures and CPEs (Common Platform Enumeration).

Methodologies
> Its free utility tool available in kali linux which is GUI Based and also we can customize it.

![image](https://github.com/ananthan05/Cyber-Security-/assets/140697378/22f8ff51-b517-465f-8685-b2dc6e90cd7c)

we can use the ip address or url check the Vulnerability Analysis

![image](https://github.com/ananthan05/Cyber-Security-/assets/140697378/68705224-8291-4150-b695-0929ec113f8b)

Several tools will be used for information gathering and find out the cVe(Common Vulnerability and exposure of the url or ip address)

![image](https://github.com/ananthan05/Cyber-Security-/assets/140697378/3404c686-3318-42a0-96d1-e5337a8b725d)
 
ports and protocal and services of the url.

![image](https://github.com/ananthan05/Cyber-Security-/assets/140697378/78046ed1-9be3-4895-a4c2-c2a7507b1d17)

the picture captured by screenshot tool

Service Enumeration
> N.A.

Penetration
> We can get the information of open ports of host and many more options like auto detecting CVE

### 2.Lynis 

High-Level Summary

> Lynis is a security auditing tool for Linux systems, including Kali Linux, that scans for vulnerabilities, provides compliance checks, and offers recommendations for system hardening through detailed reports.

Recommendations
> Regularly run Lynis, address identified vulnerabilities and implement recommended hardening measures to ensure ongoing security compliance on your Linux system.

Methodologies

> Lynis utilizes a combination of methodologies for security auditing, including vulnerability scanning, compliance checks based on industry standards, and the evaluation of system configurations to provide actionable recommendations for system hardening.

`lynis audit system -Q`

The lynis audit system -Q command is used to perform a quick system audit with Lynis, focusing on essential checks. The -Q option stands for "Quick Audit," and it is designed to provide a faster overview of the system's security status with less detailed output compared to a full audit.

![image](https://github.com/ananthan05/Cyber-Security-/assets/140697378/ab2f25a9-6dce-4473-aaf8-6540ec8f95ef)
![image](https://github.com/ananthan05/Cyber-Security-/assets/140697378/349848c4-ddee-44ac-9676-9e19cb30ffe2)

we will get know about the program version and many other things.

![image](https://github.com/ananthan05/Cyber-Security-/assets/140697378/86d55d17-719e-473e-920b-1e0304270b88)

 lynis audit system -Q command swiftly assesses and reports on a Linux system's security status, covering aspects such as vulnerability scanning, file permissions, user authentication, malware and rootkits, software package vulnerabilities, logging configurations, network and firewall settings, kernel parameters, running processes and services, security frameworks, service banners, and file integrity, offering concise insights for rapid security checks.

Service Enumeration

> Lynis reveals running services, inspects service banners for version details, checks configurations, and offers recommendations for hardening, providing essential service enumeration insights for penetration testing reports.

### 3.Nikto
High-Level Summary

> Nikto is an open-source web server scanner which performs comprehensive tests against web servers for multiple items. You can use Nikto with any web servers like Apache, Nginx, IHS, OHS, Litespeed, and so on. Nikto can check for server configuration items such as the presence of multiple index files, HTTP server options, and will attempt to identify installed web servers and software. Items and plugins scanned by Nikto are frequently updated and can be automatically updated.

Recommendations
> This Tool is majorly used in port scanning and security audititng

Methodologies

> Nikto employs methodologies such as server identification, directory enumeration, SSL/TLS assessment, CGI vulnerability scanning, and authentication checks to comprehensively analyze web servers, detecting outdated software, known vulnerabilities, and potential security risks for effective security assessments.

`nikto -h amrita.edu`

![image](https://github.com/ananthan05/Cyber-Security-/assets/140697378/4e786393-5359-4040-bd0b-71962ec5dc18)
![image](https://github.com/ananthan05/Cyber-Security-/assets/140697378/e906cfdf-e328-47fa-9a1a-6d7f9967361e)

When you run the command nikto -h amrita.edu, Nikto performs a web server scan on the domain "amrita.edu," conducting various tests to identify potential vulnerabilities, outdated software, misconfigurations, and security risks associated with the web server hosted at that domain. The scan results provide valuable information to assess and improve the security posture of the web server.

`nikto -h goole.com -p 80`

![image](https://github.com/ananthan05/Cyber-Security-/assets/140697378/f06befeb-d640-40be-a138-c0291f60f3b8)

command nikto -h google.com -p 80 instructs Nikto to perform a web server scan on "google.com" specifically targeting port 80. Nikto will analyze the web server on port 80 for potential vulnerabilities, misconfigurations, and security risks, providing a detailed report of its findings.

Service Enumeration
> Nikto performs service enumeration by scanning web servers to identify open ports, extract banners for service identification, and assess configurations, aiding in the discovery of potential vulnerabilities and security risks.

## III. Web Application Analysis Tools in kali linux

### 1.Burp suite

High-Level Summary 
> Burp Suite is a web application security testing tool that acts as a proxy, offers automated scanning for vulnerabilities, and provides various tools for manual testing and analysis, making it a comprehensive solution for identifying and addressing security issues in web applications.

Recommendations
> Regularly update and master the basics of Burp Suite, use extensions wisely, understand your application, blend automation with manual testing, focus on critical areas, review results thoroughly, test ethically, stay informed, and engage with the community for effective web application security testing.

Methodologies
> Proxy: Burp Suite acts as a proxy server between the user's browser and the target web application. It allows the user to intercept and modify the communication between the two, enabling the analysis and manipulation of HTTP requests and responses.
Intruder: Burp Intruder is a powerful tool for performing automated attacks against web applications. It can be used to test the susceptibility of an application to different types of attacks, such as brute force and parameter tampering.
Using the proxy option with intercept turned on, we can intercept the http get request from the user and modify the request according to our need.

![image](https://github.com/ananthan05/Cyber-Security-/assets/140697378/f7fc0979-b83d-4c45-88dc-c607c9d460e1)

Service Enumeration
> 
N.A.

### 2. WPScan-(WordPress Scan)

High-Level Summary
> WordPress is known to have many flaws and vulnerabilities. WPScan will scan the WordPress website for its version, plugins, users and also has an in-built password cracker

Recommendations
> This is used specifically for Websites hosted on WordPress.

Methodologies
> Checking the version of WordPress used and associated vulnerabilities for that version.Checks for database dumps that may be openly accessible.
![image](https://github.com/ananthan05/Cyber-Security-/assets/140697378/c9d231f7-4091-4d61-8639-4326602a485a)
![image](https://github.com/ananthan05/Cyber-Security-/assets/140697378/2df53421-4fea-4dc9-8d7d-293ba0144a55)

Service Enumeration
> N.A.

### 3. WhatWeb

High-Level Summary

> WhatWeb identifies websites. It recognises web technologies including content management systems (CMS), blogging platforms, statistic/analytics packages, JavaScript libraries, web servers, and embedded devices.

Recommendations

> It scans website with aggression level set to 1 -v is for more readablility

Methodologies

> This tool can identify and recognize all the web technologies available on the target website. This tool can identify technologies used by websites such as blogging, content management system, all JavaScript libraries.

![image](https://github.com/ananthan05/Cyber-Security-/assets/140697378/577dcfcc-9734-48fa-a799-bfc498482626)

Service Enumeration

> N.A.

Penetration

> WhatWeb is responsible for grabbing particular information from the target website. Whatweb works as an information-gathering tool and can identify all the email addresses, SQL errors, technology used in the website.

##  IV.Database assessment Tools in kali linux

### 1.Sql Map

High-Level Summary

> Sqlmap is a python based tool; therefore it should operate on any system that supports Python. The purpose of sqlmap is to find and take benefit of SQL injection vulnerabilities in web applications.

Recommendations

> It includes a robust detection engine, numerous specialist features for the ultimate penetration tester, and a wide range of switches that span database fingerprinting, data retrieval from databases, access to the underlying file system, and executing commands on the operating system via out-of-band connections.

Methodologies

> When it detects one or more SQL injections on the target host, the user can choose from a number of options, including performing an extensive back-end database management system fingerprint, retrieving DBMS session user and database, enumerating users, password hashes, privileges, databases, dumping entire or user-specific DBMS table/columns, running his own SQL statement, reading particular files on the file system and more.

![image](https://github.com/ananthan05/Cyber-Security-/assets/140697378/49350751-179d-4f7c-9527-d8d3af8a870c)

Service Enumeration

> N.A.

Penetration

> By giving DBMS credentials, IP address, port, and a database name, it is possible to connect to the database directly without using SQL injection.

##  V.Password Attack Tools in kali linux

### 1. Medussa

High-Level Summary
> Medusa is a modular, speedy, and parallel, login brute-forcer. It is a very powerful and lightweight tool. Medusa tool is used to brute-force credentials in as many protocols as possible which eventually lead to remote code execution. It currently has over 21 modules, some of which are: PcAnywhere, POP3, CVS, FTP etc.

Recommendations

> N.A.

Methodologies

> It works on bruteforce method

![image](https://github.com/ananthan05/Cyber-Security-/assets/140697378/d8272961-4435-4ebc-b1b3-25df9daf849f)

Service Enumeration

> N.A.

Penetration

> It uses the wordlist which is available on kali linux and apply brute force method

### 2. Crunch
High-Level Summary

> In order to hack a password, we have to try a lot of passwords to get the right one. When an attacker uses thousands or millions of words or character combinations to crack a password there is no surety that any one of those millions of combinations will work or not

Recommendations

> This collection of a different combination of characters is called a wordlist. And in order to crack a password or a hash, we need to have a good wordlist which could break the password. So to do so we have a tool in Kali Linux called crunch.

Methodologies

> crunch is a wordlist generating tool that comes pre-installed with Kali Linux. It is used to generate custom keywords based on wordlists. It generates a wordlist with permutation and combination. We could use some specific patterns and symbols to generate a wordlist.
![image](https://github.com/ananthan05/Cyber-Security-/assets/140697378/46f0be6f-3edf-4b1c-8811-342f736ca3f7)

Service Enumeration

> N.A.

Penetration

> It uses the wordlist which is available on kali linux and apply brute force method

### 3. Hash Finder
High-Level Summary

> As the name is it used to identify the type of hashes that is given as input further based on the hash information we can crack hash using any other tools.

Recommendations

> This collection of a different combination of characters is called a wordlist. And in order to crack a password or a hash, we need to have a good wordlist which could break the password. So to do so we have a tool in Kali Linux called crunch.

Methodologies

> It simply suggests type of hash whether its of MD5 or hash
![image](https://github.com/ananthan05/Cyber-Security-/assets/140697378/4f661992-b4c1-4e20-b770-7b103c505a90)

Service Enumeration

> N.A.

Penetration

> N.A
