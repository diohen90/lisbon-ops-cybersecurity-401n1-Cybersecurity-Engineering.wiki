# Log Clearing

Getting caught is exactly what every hacker does not want. They want to be able to gain entry into a system and then quickly withdraw to the safety of the internet café they are presumably hacking from. Logs are designed to record nearly everything that occurs in a system, including hacking attempts, and can be the determinative factor in catching hackers after their crime has been committed. 

Ethical hackers need to understand how hackers tamper with logs, as it is a common practice with hackers. This article will detail the basics of log tampering for ethical hackers, including disabling auditing, clearing logs, modifying logs and erasing command history. The focus will be on Windows and Linux logs, as they are the most used by organizations.

# Questions

**1. Explain some specifics of why a hacker might want to clear log files to a family member. Do not use the example from the article.**

* When a hacker gains unauthorized access to a computer system or network, they often want to cover their tracks and avoid detection. One way to achieve this is by clearing log files. Log files are records that document various activities occurring on a computer or network, such as login attempts, system events, and network connections. These logs are valuable sources of information for system administrators, security personnel, and forensic investigators who can use them to identify unauthorized access or suspicious activities.

**2. What are three methods by which you can clear logs in a Windows system?**

* One way is to use the clearlogs.exe file. Once access to the target Windows system is obtained, the file needs to be installed and then run to clear the security logs.

* Originally created by Metasploit and Matt “Skape” Miller in 2004, this advanced payload is a type of shell that will help to clear all logs in a Windows system. 

* Even if auditing has been disabled, it is still smart to clear logs in Windows Event Viewer because actions like disabling auditing will display as an event

**3. What are the four steps in the process of covering your tracks.**

* Disable auditing is a smart first step for hackers because if logging is turned off, there will be no trail of evidence.

* Since logs preserve the evidence trail of hacking activities, clearing logs is the logical next step.

* Modifying logs to stay undetected.

* Deleting commands.