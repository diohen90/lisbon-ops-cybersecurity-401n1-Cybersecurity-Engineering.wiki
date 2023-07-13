# XSS with w3af, DVWA

Cross-site scripting (also known as XSS) is a web security vulnerability that allows an attacker to compromise the interactions that users have with a vulnerable application. It allows an attacker to circumvent the same origin policy, which is designed to segregate different websites from each other. Cross-site scripting vulnerabilities normally allow an attacker to masquerade as a victim user, to carry out any actions that the user is able to perform, and to access any of the user's data. If the victim user has privileged access within the application, then the attacker might be able to gain full control over all of the application's functionality and data.

Cross-site scripting works by manipulating a vulnerable web site so that it returns malicious JavaScript to users. When the malicious code executes inside a victim's browser, the attacker can fully compromise their interaction with the application.

![](https://portswigger.net/web-security/images/cross-site-scripting.svg)


# Questions

1. **Explain how a cross-site scripting attack works in non-technical terms.**

* An attacker would try to insert some harmful code into the platform's pages during a cross-site scripting (XSS) assault. They might accomplish this by figuring out a means to smuggle their own script or piece of code into an unapproved place. This might appear as a message, a comment, or even a form on the website.

* Anyone who visits that page will receive the malicious code once it has been effectively installed and has become a part of the website. As a result, when additional users access that page, their web browsers unintentionally run the malicious code.

* What harm may this dangerous code cause now? It all depends on the attacker's goals. They may have created the code with the intention of stealing personal information or login credentials from users who visit the page. As an alternative, the code might be used to alter the website's content or carry out tasks on behalf of the unwary visitors.

* The risk comes from the fact that the malicious code is operating within the framework of the reputable website, giving it access to and control over resources that it shouldn't have. It resembles an unauthorised intrusion that temporarily takes over control of the website.

* A cross-site scripting attack typically aims to take advantage of users' trust in a website and use it as a front door to carry out malicious acts or obtain private data without the users' knowledge.

2. **What are the three types of XSS attacks?**

* Reflected XSS, where the malicious script comes from the current HTTP request.
* Stored XSS, where the malicious script comes from the website's database.
* DOM-based XSS, where the vulnerability exists in client-side code rather than server-side code.

3. **If an attacker successfully exploits a XSS vulnerability, what malicious actions would they be able to perform?**

* An attacker who exploits a cross-site scripting vulnerability is typically able to:

	- Impersonate or masquerade as the victim user;
	- Carry out any action that the user is able to perform;
	- Read any data that the user is able to access;
	- Capture the user's login credentials;
	- Perform virtual defacement of the web site;
	- Inject trojan functionality into the web site.

4. **What are some security controls that can be implemented to prevent XSS attacks?**

* Encode data on output:

	- Encoding should be applied directly before user-controllable data is written to a page, because the context you're writing into determines what kind of encoding you need to use. For example, values inside a JavaScript string require a different type of escaping to those in an HTML context.

	- In an HTML context, you should convert non-whitelisted values into HTML entities:

		+ < converts to: &lt; / > converts to: &gt;

	- In a JavaScript string context, non-alphanumeric values should be Unicode-escaped:

		+ < converts to: \u003c > / converts to: \u003e


	- Sometimes you'll need to apply multiple layers of encoding, in the correct order. For example, to safely embed user input inside an event handler, you need to deal with both the JavaScript context and the HTML context. So you need to first Unicode-escape the input, and then HTML-encode it:

		+ < a href="#" onclick="x='This string needs two layers of escaping'"> test < /a>
		
* Validate input on arrival

	- If a user submits a URL that will be returned in responses, validating that it starts with a safe protocol such as HTTP and HTTPS. Otherwise someone might exploit your site with a harmful protocol like javascript or data;
	- If a user supplies a value that it expected to be numeric, validating that the value actually contains an integer;
	- Validating that input contains only an expected set of characters.
