# Malware Traffic Analysis with Wireshark

Malware is defined as “a software designed to infiltrate or damage a computer system without the owner’s informed consent. Any software performing malicious actions, including information stealing, spying, etc., can be referred to as malware.” As our reliance on technology and the number of connected endpoints increases, traditional malware variants like a virus, Trojan, or worm will also start to mutate. This gives rise to new forms of malware, which attack your systems in unfamiliar ways, and cause damage without any explicit signal.

For example, this year, we saw the birth of a new ransomware family called WastedLocker that attaches a customized string containing the word “wasted” to each encrypted file. To decrypt the file, the malware originator could ask for millions of dollars in ransom. According to the 2020 State of Malware ReportOpens, the total ransomware activity against businesses is at a historic high. It is, therefore, critical that business and the ethical hacking community improve their understanding of malicious software to stay a step ahead of threat actors.

This is where malware analysis comes into the picture. Basically, malware analysis is defined as “The process of dissecting malware to understand its core components and source code, investigating its characteristics, functionality, origin, and impact to mitigate the threat and prevent future occurrences.”

# Questions

**1. You just started a new job as a Malware Analyst. Explain your job responsibilities to a family member.**

* Investigating and analysing malware, sometimes known as harmful software, is my main task. Any software or code that is intended to damage computer systems or steal personal data is referred to as malware.
My primary responsibility as a malware analyst is to research and comprehend malware. I'll be looking at many malware varieties, including viruses, worms, Trojan horses, ransomware, and spyware. To do this, I analyse the code's behaviour and capabilities, as well as its possible effects.

* Reverse-engineering malware is one of the main responsibilities of my position. To achieve this, it is required to disassemble the malware and examine each component to learn how and what the malware performs. I'll be able to learn about its methods, weak points, and potential defences by doing this.

* In addition, I'll be in charge of triaging and analysing malware. Examining malware samples obtained from many sources, including security researchers, incident response teams, and even our own systems, is required for this. I'll be utilising specialised tools and methods to comprehend the malware's intent, distribution strategy, and any specific traits it may have.

* In addition, I'll collaborate closely with other security experts to create malware prevention and detection tools. To recognise and stop known malware, this involves developing and maintaining antivirus signatures, intrusion detection rules, and other security controls.

**2. What are the six steps of the Malware Analysis process? What’s a good mnemonic you can use to remember it?**

* Step 1: Capture the malware:  Before the actual analysis, you need access to a malicious piece of code in an uncompressed format. You can use a tool like HoneyDB to attract malware and capture it in an investigation-friendly environment.  

* Step 2: Build a malware lab:  A malware analysis lab is a safe environment where you can test different malware functionalities without any risk to nearby files. Typically, malware labs rely on virtual machines (VMs) to sandbox the entire exercise.

* Step 3: Install your tools:  You can use several tools to analyse malware, including open-source and paid options. There is plenty of support to be found on GitHub. You could also use Cuckoo Sandbox and other equivalent analysis enablers. These tools must be installed in your VMs.

* Step 4: Record the baseline:  Before running the malware, assess the operating environment and document it as your baseline. The tools installed in the VMs will help here — running these same tools later (after the malware is activated) indicates malware behaviour and impact.

* Step 5: Commence your investigation:  There are numerous phases involved in the investigation step. Some require intense manual involvement, while others can gain from automation tools. Take the malware apart before initiating these phases to reveal its properties at every layer.

* Step 6: Document the results:  Depending on the tools you’re using, you will have detailed information on malware behaviour, tendencies, and interaction patterns with its surrounding digital environment. Consolidate these results into an exhaustive document that forms the deliverable for your malware analysis exercise.  Malware analysis is at the heart of cybersecurity innovation today. Analysts can work with governments, non-profit organizations, research institutions, and corporates to develop the body of knowledge around malware.

**3. You are tasked with analysing a new malware sample. Which type of malware analysis would you conduct first, and why?**

* I would start with Static analysis as this type of analysis focuses on examining static properties like metadata, headers, embedded assets, etc. A quick static analysis often reveals enough information needed to create an indicator of compromise (IOC), a document recording the software’s malicious nature.