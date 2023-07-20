# Automated AppSec with ZAP

Software security testing is the process of assessing and testing a system to discover security risks and vulnerabilities of the system and its data. There is no universal terminology but for our purposes, we define assessments as the analysis and discovery of vulnerabilities without attempting to actually exploit those vulnerabilities. We define testing as the discovery and attempted exploitation of vulnerabilities.

Security testing is often broken out, somewhat arbitrarily, according to either the type of vulnerability being tested or the type of testing being done. A common breakout is:

* Vulnerability Assessment – The system is scanned and analyzed for security issues.
* Penetration Testing – The system undergoes analysis and attack from simulated malicious attackers.
* Runtime Testing – The system undergoes analysis and security testing from an end-user.
* Code Review – The system code undergoes a detailed review and analysis looking specifically for security vulnerabilities.

# Questions

**1. What are the three common stages of the Penetration Testing process and what tasks are performed at each one?**

* Explore – The tester attempts to learn about the system being tested. This includes trying to determine what software is in use, what endpoints exist, what patches are installed, etc. It also includes searching the site for hidden content, known vulnerabilities, and other indications of weakness.
* Attack – The tester attempts to exploit the known or suspected vulnerabilities to prove they exist.
* Report – The tester reports back the results of their testing, including the vulnerabilities, how they exploited them and how difficult the exploits were, and the severity of the exploitation.

**2. Explain a “main-in-the-middle proxy” in non-technical terms.**

* A "man-in-the-middle proxy" is like having a border guard between countries, it inspects all the traffic that goes between borders.
If it finds something while inspecting the ongoing traffic it will intervene by allowing it go through, by blocking or removing what is not supposed to go through the border.

**3. What are the 2 spiders available for use in ZAP?**

* Traditional ZAP spider which discovers links by examining the HTML in responses from the web application. This spider is fast, but it is not always effective when exploring an AJAX web application that generates links using JavaScript.

*  ZAP’s AJAX spider is likely to be more effective. This spider explores the web application by invoking browsers which then follow the links that have been generated. The AJAX spider is slower than the traditional spider and requires additional configuration for use in a “headless” environment.

**4. What situations are they best suited for?**

* It is used to automatically discover new resources (URLs) on a particular Site. It begins with a list of URLs to visit, called the seeds, which depends on how the Spider is started. The Spider then visits these URLs, it identifies all the hyperlinks in the page and adds them to the list of URLs to visit and the process continues recursively as long as new resources are found.