# Persistence
## Empire

Empire was released in 2015 at the BSides Las Vegas security conference to show how PowerShell could be used beyond the infection stage of an attack.
Its open-source nature and modular architecture allowed it to grow and fulfill the needs of offensive security teams, who saw in it an opportunity to test defenses by imitating attacks from real threat actors.

One of its major advantages is that it uses encrypted communication with the command and control server and made it difficult to detect its traffic, especially in large networks.

An adversary can use Empire to control an agent planted on the compromised host and forward the attack. Further development removed the necessity of powershell.exe on the infected machine.

Over time, numerous exploit modules were added to the framework for various hacking needs, and a Python agent for Linux and macOS systems.

# Questions

**1. What is one of the major advantages of PowerShell Empire?**

* PowerShell provides abundant offensive advantages which further includes the whole access of .NET, applock whitelisting, and straight access to Win32. It also constructs malicious binaries in memory. It provides C2 functionality and allows you to implant the second stage after the first one. It can also be used for lateral movement. And it comes handy as it develops rapidly in comparison to other frameworks. Also, as it does not require PowerShell.exe, it lets you bypass anti-viruses.

**2. What are some of the APT groups that have been known to use PS Empire and into which step of the Cyber Kill Chain does the use of PS Empire fall?**

* APT group Hades is known to have used PS Empire in its Olympic Destroyer campaign during the 2018 edition of the Winter Olympics in South Korea.
* Exploitation, Weaponization and Command & Control are the steps from the Cyber Kill Chain PS Empire uses.

**3. What are the four main components needed to pull off an attack using PS Empire?**

* Listener: the listener is a process which listens for a connection from the machine we are attacking. This helps Empire send the loot back to the attacker’s computer.
* Stager: A stager is a snippet of code that allows our malicious code to be run via the agent on the compromised host.
* Agent: An agent is a program that maintains a connection between your computer and the compromised host.
* Module: These are what execute our malicious commands, which can harvest credentials and escalate our privileges as mentioned above.

