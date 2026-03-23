# Assignment 1
# DVWA Application Security Testing Lab

This report documents vulnerability testing performed on the Damn Vulnerable Web Application (DVWA) deployed locally using Docker.

The objective of this lab was to analyze how vulnerabilities behave across different security levels (Low, Medium, High) and understand the defensive mechanisms implemented by the application.

## SQL Injection

SQL Injection occurs when user input is directly incorporated into SQL queries without proper validation or sanitization.

### Security Level: Low

Payload Used:

```
1' OR '1'='1
```

Result:

The application returned all user records from the database.

Explanation:

At the low security level, the input provided by the user is directly concatenated into the SQL query without validation or sanitization. This allows attackers to manipulate the query logic.

Screenshot:

![SQL Injection Low](screenshots/sqli-low2.jpeg)

Screenshot:

![SQL Injection Low](screenshots/sqli-low.jpeg)

### Security Level: Medium

Result:

The application replaced the input field with a dropdown menu allowing only predefined ID values.

Explanation:

This prevents direct entry of malicious payloads through the user interface. However, this defense is implemented only on the client side and could potentially be bypassed by intercepting and modifying HTTP requests.

Screenshot:

![SQL Injection Medium](screenshots/sqli-medium.jpeg)

### Security Level: High

Result:

The application rejected invalid input and prompted the user to change the ID.

Explanation:

At the high security level, server-side validation is implemented. The application filters input before executing the SQL query, preventing SQL injection attempts.

Screenshot:

![SQL Injection High](screenshots/sqli-high.jpeg)




## File Inclusion

File inclusion vulnerabilities occur when an application dynamically includes files based on user input without proper validation.

### Security Level: Low

Payload Used:

```
../../../../etc/passwd
```

Result:

The application returned the message:

"Hacking attempt detected and logged."

The requested file was not included.

Explanation:

The application detected directory traversal patterns such as "../" and blocked the request. Although the File Inclusion module is designed to demonstrate Local File Inclusion vulnerabilities, the container configuration prevents access to sensitive system files.

Screenshot:

![File Inclusion Low](screenshots/file-injection-medium.jpeg)

---

### Security Level: Medium

Payload Used:

```
../../../../etc/passwd
```

Result:

The application again detected the malicious input and blocked the request.

Explanation:

Additional input validation mechanisms are implemented to detect directory traversal attempts.

Screenshot:

![File Inclusion Medium](screenshots/file-injection-medium.jpeg)

---

### Security Level: High

Payload Used:

```
../../../../etc/passwd
```

Result:

The application detected the attack and logged the attempt.

Explanation:

At the high security level, stronger validation and monitoring mechanisms prevent unauthorized file inclusion.

Screenshot:

![File Inclusion High](screenshots/file-injection-medium.jpeg)


## Command Injection

Command Injection occurs when an application passes unsanitized user input to a system shell.

### Security Level: Low

Normal Input:

```
127.0.0.1
```

The application executed a ping command successfully.

Attack Payload:

```
127.0.0.1; whoami
```

Result:

The output displayed:

```
www-data
```

This indicates that the injected command was executed by the server operating system.

Explanation:

The application concatenates user input directly into a system command without validation, allowing arbitrary command execution.

---

### Security Level: Medium

Payload Used:

```
127.0.0.1 && whoami
```

Result:

Command execution was still possible using an alternative command separator.

Explanation:

Basic filtering attempts to block some characters but fails to properly sanitize input.

---

### Security Level: High

Payload Used:

```
127.0.0.1; whoami
```

Result:

The application blocked the malicious input.

Explanation:

Improved input validation prevents command injection attempts.


///
Why Does SQL Injection Succeed at Low Security?

At the Low security level, the application does not properly validate or sanitize user input before inserting it into SQL queries.

User input is directly concatenated into database queries, allowing attackers to modify the query structure.

For example:

1' OR '1'='1

This alters the SQL query logic and causes the database to return unintended results, allowing attackers to bypass authentication or extract sensitive data.

What Control Prevents It at High Security?

At High security levels, the application introduces defensive mechanisms such as:

input validation

escaping special characters

prepared statements (parameterized queries)

Prepared statements separate user input from SQL commands, preventing user input from being interpreted as part of the SQL query.

These controls prevent attackers from injecting malicious SQL code.

Does HTTPS Prevent These Attacks? Why or Why Not?

HTTPS only encrypts data transmitted between the client and the server. This protects the communication channel from eavesdropping or tampering during transmission.

However, vulnerabilities such as SQL Injection or Cross-Site Scripting occur due to insecure application logic on the server side. Even when using HTTPS, malicious input sent by an attacker can still reach the server and exploit these vulnerabilities.

Therefore, HTTPS improves transport security but does not eliminate application-level vulnerabilities.

What Risks Exist if This Application Is Deployed Publicly?

If DVWA or a similarly vulnerable application is deployed publicly, several serious risks exist:

Unauthorized access to sensitive data

Database compromise through SQL Injection

Execution of arbitrary system commands

Persistent Cross-Site Scripting attacks affecting users

Unauthorized file uploads leading to remote code execution

Credential theft through brute-force attacks

These vulnerabilities could allow attackers to completely compromise the application and potentially gain access to the underlying server.

Mapping Vulnerabilities to OWASP Top 10

The vulnerabilities demonstrated in DVWA correspond to categories defined by the
OWASP Top 10.

Vulnerability	                OWASP Top 10 Category

1- SQL Injection	                A03: Injection
2- Command Injection	            A03: Injection
3- Cross-Site Scripting (XSS)	    A03: Injection
4- File Inclusion	                A05: Security Misconfiguration
5- Brute Force	                    A07: Identification and Authentication Failures
6- File Upload Vulnerability	    A05: Security Misconfiguration
7- CSRF	                            A01: Broken Access Control

