# Attacking Juice Shop with Burp Suite

Burp Suite is a suite of tools from PortSwigger designed to aid in the penetration testing of web applications over both HTTP and HTTPS. The primary tool is a proxy designed to allow the analysis and editing of web traffic. The proxy can intercept web requests and responses and read and edit them in real-time before they reach their respective destinations.

**1. Explain how Burp Suite allows us to analyse web application traffic.**

* Burp Suite acts as an HTTP proxy, it sits between the client and the server hosting the web application. When the client sends a request to the server, it is intercepted by Burp Suite before being forwarded to the server.
During the traffic interception we can see the data that is being sent to the server, we can then pause the traffic flow and analyse what is in the data.

**2. What does the Repeater tool allow us to do with requests?**

*  Repeater allows us to import a web request and then make manual modifications to it and see the response side by side, allowing us to make minor adjustments to attempted exploits and easily see if it’s working.

**3. Why might this be a useful tool for an attacker?**

* An attacker can use Burp Suite to discover web application vulnerabilities, modify and exploit HTTP requests and responses by enabling the ability to inject malicious code into these requests.
* An attacker can also steal a session cookie or authentication tokens, and it can also expose data unintentional leaked by the application.