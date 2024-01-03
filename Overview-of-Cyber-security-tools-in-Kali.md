# Types of tools in kali linux

## Information gathering tools in kali linux
### 1 . NMAP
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
> N/A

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

### 3.Spiderfoot







