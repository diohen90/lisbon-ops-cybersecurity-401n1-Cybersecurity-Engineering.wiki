# SQLi with Burp Suite, WebGoat

When online applications or software systems communicate with databases using SQL (Structured Query Language), they are vulnerable to SQL injection. Malicious users commonly use application input fields to alter the underlying SQL queries in this type of attack.

A web application that accepts user input (for example, through a form on a website) and uses that input to create SQL queries dynamically is the typical case. An attacker can insert malicious SQL code into the input fields if the programme does not properly validate, sanitise, or escape the user input before utilising it in the SQL query. Unauthorised access, data tampering, and maybe other harmful behaviours can result from this.


# Questions

**1. What is SQL injection?**

* When online applications or software systems communicate with databases using SQL (Structured Query Language), they are vulnerable to SQL injection. Malicious users commonly use application input fields to alter the underlying SQL queries in this type of attack.

**2. Can you give an example of how a hacker could use SQL injection to gain unauthorized access?**

* By using the following query an attacker could bypass the password check of a website ` ' OR 1=1; --.
* 1=1 is a constant, therefore the query will always return true. The -- symbol also comments out the remainder of the original question, thereby disabling the password check. The attacker thereby gains unauthorised access and may see sensitive data or carry out other damaging activities.


**3. What are some ways to prevent SQL injection attacks on a web server?**

* Use Parameterized Queries or Prepared Statements: Use the parameterized queries or prepared statements offered by your programming language or database architecture rather than creating SQL queries dynamically from user inputs. By ensuring that user input is handled as data rather than executable code, these techniques help mitigate SQL injection.

* Input Validation and Sanitization: Strict input validation and sanitization should be used to make sure that only safe and expected characters are accepted from the user. Any input that does not adhere to the desired format should be rejected or sanitised.

* Least Privilege Principle: Give the web application's database user account only those rights that are absolutely necessary. This rule restricts the harm an attacker can cause, even if they are successful in exploiting a weakness.

* Web Application Firewall (WAF): Deploy a Web Application Firewall that is able to identify and prevent shady SQL injection attempts. WAFs can help our application gain an additional layer of security.