# LearningTheory
learning stuffs about hacking from hacksplaining.com. Thought there would be practical also but ig not. Just gives baisc knowledge about what the attack is and how it is performed on basic level. Will try some of those attacks later with kali

<div align="center">
  <img src="https://unavatar.io/domain/hacksplaining.com" width="250">

  <h1 align="center">
    <a href="https://www.hacksplaining.com/">Hacksplaining</a>
  </h1>
</div>

## 1. SQL Injection
SQL injection is an injection attack in which an attacker submits crafted input that an application pastes into a database query, changing what the query does. It happens when SQL statements are built by concatenating strings with untrusted input. Attackers use it to bypass logins, read or alter data, and delete entire tables.


1. Risks

    Data theft: Stealing sensitive information (credit cards, personal details).

    Account compromise: Stealing usernames and passwords.

    Data destruction: Deleting records or database tables.

    Malicious code injection: Injecting code that affects website visitors.

    Website disruption: Corrupting databases and making websites unusable.

2. Protection

A. Parameterized Statements

    Treat user inputs as data, not SQL commands.

    Use prepared statements.

    Avoid SQL string concatenation.

    Most effective primary defense against SQL injection.

B. Object Relational Mapping (ORM)

    Uses frameworks to interact with databases.

    Usually uses parameterized queries internally.

    Avoid manually constructing SQL queries inside ORM methods.

C. Escaping Inputs

    Escape special characters such as single quotes (').

    Prevent user input from breaking SQL strings.

    Less reliable than parameterized statements.

    Must be applied consistently.

D. Sanitizing Inputs

    Validate user input before processing.

    Check email formats.

    Restrict unexpected symbols in numeric fields.

    Reject inappropriate whitespace and newline characters.

    Client-side validation alone is not sufficient; always validate on the server.

3. Key Takeaway

    Always use parameterized statements.

    Never directly concatenate user input into SQL queries.

    Use ORM frameworks safely.

    Validate and sanitize inputs as an additional security layer.

## 2. Cross-Site Scripting(XSS)
Cross-site scripting (XSS) is an injection attack in which an attacker gets malicious JavaScript to run in other users' browsers. In stored XSS the script is saved on your site, for instance in a comment, and runs for everyone who views it. Attackers use it to steal session cookies, capture keystrokes and impersonate users.

1. Risks

    Session hijacking: Stealing session IDs to impersonate users.

    Identity theft: Stealing personal and financial information.

    Password theft: Capturing users' login credentials.

    Worm spreading: Spreading malicious scripts across social media.

    Denial of Service (DoS): Disrupting website availability.

    Website vandalism: Altering website content.

    Financial fraud: Stealing money through compromised banking websites.

2. Protection

A. Escape Dynamic Content

    Convert special HTML characters into safe HTML entities.

    Prevent user input from being interpreted as executable HTML or JavaScript.

    Escape dynamic content before rendering it.

B. Allowlist Values

    Accept only predefined, trusted values.

    Use dropdown menus instead of unrestricted text input where appropriate.

    Reject unexpected input.

C. Content Security Policy (CSP)

    Restrict where JavaScript can be loaded from.

    Block unauthorized scripts and inline JavaScript.

    Use CSP response headers.

    Use CSP reporting to identify policy violations.

D. Sanitize HTML

    Use HTML sanitization libraries when storing or displaying user-submitted HTML.

    Remove malicious scripts and unsafe HTML elements.

    Preserve legitimate HTML formatting.

3. Key Takeaway

    Escape dynamic content.

    Validate input using allowlists.

    Implement Content Security Policy (CSP).

    Sanitize user-submitted HTML.

    Never trust user-generated content.

## 3. DOM-based XSS

DOM-based XSS is a cross-site scripting (XSS) attack, a type of injection attack, that takes place entirely in the browser. Client-side JavaScript reads attacker-controlled data, often from the URI fragment, and writes it into the page without escaping, so the attacker's script runs. Because the payload may never be sent to the server, server-side defenses cannot detect it.

Risks

    Data theft: Stealing sensitive information from users, such as personal details and login credentials.

    Account compromise: Gaining unauthorized access to user accounts.

    Malicious script execution: Executing harmful JavaScript in users' browsers.

    Session hijacking: Stealing session information to impersonate legitimate users.

    Website manipulation: Modifying webpage content or redirecting users to malicious websites.

    Server-side detection difficulty: DOM-based XSS vulnerabilities are difficult to detect from the server side because they occur in the browser.

2. Protection
A. Use JavaScript Frameworks

    Use frameworks such as Angular and React.

    Use templates to avoid creating HTML dynamically.

    Reduce unsafe DOM manipulation.

    Follow secure coding practices.

B. Audit Your Code Carefully

    Regularly review JavaScript code for vulnerabilities.

    Check references to window.location.hash.

    Establish coding standards for handling URI fragments.

    Centralize URI fragment handling in a core library.

C. Use Safe DOM Methods

    Avoid unsafe methods such as:

        innerHTML

        outerHTML

        document.write()

    Use textContent to insert text safely.

    In jQuery, prefer .text() instead of .html() when handling untrusted input.

D. Parse JSON Carefully

    Never use eval() to convert JSON into JavaScript objects.

    Use JSON.parse() to safely parse JSON data.

    Avoid executing untrusted input as JavaScript code.

E. Use Security Testing Tools

    Use Burp Suite to detect DOM-based XSS vulnerabilities.

    Perform regular security testing.

    Identify and fix unsafe JavaScript operations.

F. Avoid URI Fragments When Possible

    Avoid using URI fragments if they are not necessary.

    Check JavaScript code for references to window.location.hash.

    Use unit tests to detect unwanted references.

    Handle URI fragments safely whenever they are required.

G. Implement Content Security Policy (CSP)

    Use CSP to control which sources can load and execute JavaScript.

    Allow scripts only from trusted sources.

    Block inline JavaScript to reduce XSS risks.

    Configure CSP through HTTP response headers or meta tags.

H. Use CSP Report-Only Mode

    Monitor CSP violations before enforcing security policies.

    Configure reporting endpoints to receive violation reports.

    Identify and fix unsafe scripts before applying strict CSP rules.

3. Key Takeaway

    Use JavaScript frameworks such as Angular and React.

    Avoid unsafe DOM manipulation methods.

    Use textContent instead of innerHTML.

    Always use JSON.parse() instead of eval().

    Avoid unnecessary URI fragments.

    Regularly audit and test JavaScript code.

    Implement Content Security Policy (CSP) for additional protection.

Remember: Always treat user-controlled input as untrusted and use safe DOM methods to prevent DOM-based XSS attacks.

## 4. Cross-Site Request Forgery(CSRF)

Cross-site request forgery (CSRF) is a request forgery attack in which a malicious website, email or link causes a victim's browser to send a request to a site where the victim is logged in. If the browser attaches the session cookie, the site treats the request as genuine and performs the attacker's chosen action.


1. Risks

    Data theft: Stealing confidential and sensitive user information.

    Unauthorized actions: Tricking users into performing actions without their knowledge or permission.

    Worm spreading: Spreading malicious code through social media platforms.

    Malware installation: Tricking users into installing malware on mobile devices.

    Account misuse: Performing actions using a victim's authenticated session.

    Website compromise: Exploiting forged requests to modify or delete data.

2. Protection

A. Keep GET Requests Side-Effect Free

    Use GET requests only to retrieve information.

    Do not use GET requests to update or delete data.

    Use POST, PUT, or DELETE for actions that change data.

B. Use Anti-Forgery Tokens

    Generate a unique and secret token for each user session or request.

    Include tokens in HTML forms and AJAX requests.

    Validate tokens on the server.

    Reject requests with missing or invalid tokens.

C. Check Where Requests Come From

    Use Sec-Fetch-Site and Origin HTTP headers.

    Allow trusted same-origin requests.

    Reject suspicious cross-site requests that change data.

    Use HTTPS and HSTS for secure communication.

D. Use SameSite Cookie Attribute

    Set cookies with SameSite=Strict or SameSite=Lax.

    Strict prevents cookies from being sent with cross-site requests.

    Lax provides better usability while offering CSRF protection.

    Disable unsafe GET-based method overrides.

E. Use Additional Authentication

    Require users to re-enter their passwords for sensitive actions.

    Use additional authentication before important operations.

    Confirm user identity before password changes or other critical actions.

F. Use Security Frameworks

    Use modern frameworks that provide built-in CSRF protection.

    Configure security features properly.

    Keep frameworks updated.

3. Key Takeaway

    Keep GET requests side-effect free.

    Always use anti-forgery tokens for sensitive requests.

    Verify request origins using HTTP headers.

    Set cookies with the SameSite attribute.

    Require additional authentication for sensitive actions.

    Use modern frameworks with built-in CSRF protection.

## 5. Broken Access Control

Broken access control is an authorization vulnerability in which an application fails to check whether a user is permitted to reach a resource or perform an action. Attackers exploit it by guessing URLs or changing identifiers in requests, gaining access to other users' data or to admin functions that were hidden rather than protected.

Risks

    Data Theft: Unauthorized users can access sensitive information.

    Account Compromise: Attackers can access accounts without proper permission.

    Data Modification: Unauthorized users can change or manipulate important records.

    Data Destruction: Attackers can delete files, records, or databases.

    Privacy Violation: Users may access other users' personal or confidential data.

    Security Breach: Can cause financial losses, reputational damage, and legal penalties.

Protection

A. Authentication

    Verify the identity of users before granting access.

    Use strong passwords and multi-factor authentication (MFA).

    Prevent unauthorized users from logging in.

B. Authorization

    Define what actions each user can perform.

    Use role-based access control (RBAC), such as Admin and Regular User.

    Give users only the permissions they need.

C. Permission Checking

    Check user permissions whenever they perform an action.

    Verify access to specific files, records, and resources.

    Prevent users from accessing resources belonging to others.

D. Centralized Access Control

    Use a standard method to manage access permissions.

    Apply consistent access control rules throughout the application.

    Avoid inconsistent permission checks.

E. Security Testing

    Regularly test access control mechanisms.

    Try to identify unauthorized access vulnerabilities.

    Perform penetration testing to find security weaknesses.

Key Takeaway

    Always authenticate users before granting access.

    Apply proper authorization and permission checking.

    Follow role-based and ownership-based access rules.

    Centralize access control decisions.

    Regularly test the application to prevent unauthorized access.


## 6. Session Fixation

Session fixation is a session hijacking attack in which an attacker chooses a session ID and tricks a victim into logging in with it, often by sending a link containing the ID. If the application keeps the same session ID after login, the attacker can use it to access the victim's account as that authenticated user.

Risks

    Unauthorized Access: Hackers can access user accounts without knowing their passwords.

    Account Takeover: Attackers can control a victim's active session.

    Data Theft: Hackers can steal sensitive personal and financial information.

    Privacy Violation: Attackers can access private user activities and data.

    Identity Theft: Attackers can impersonate legitimate users.

    Security Breach: Session hijacking can bypass authentication and compromise the application.

Protection

A. Don't Pass Session IDs in GET/POST Variables

    Never pass session IDs through URLs or POST request data.

    Use HTTP cookies to store and transfer session IDs.

    Prevent session IDs from leaking through browser history, logs, and links.

B. Regenerate Session ID at Authentication

    Generate a new session ID whenever a user logs in.

    Prevent session fixation attacks.

    Avoid reusing old session IDs.

C. Accept Only Server-Generated Session IDs

    Allow only valid, server-generated session IDs.

    Reject invalid or unknown session IDs.

    Prevent attackers from choosing their own session IDs.

D. Timeout and Replace Old Session IDs

    Set automatic session expiration.

    Periodically regenerate session IDs.

    Replace old session IDs to reduce the risk of misuse.

E. Implement a Strong Logout Function

    Invalidate the session ID when the user logs out.

    Clear session cookies.

    Prevent reuse of old sessions.

F. Require a New Session for Suspicious Referrers

    Detect suspicious login or access activities.

    Ask users to authenticate again when necessary.

    Use additional security checks for unusual access attempts.

Key Takeaway

    Never pass session IDs through URLs.

    Always use secure HTTP cookies.

    Regenerate session IDs after login.

    Accept only server-generated session IDs.

    Set session timeouts and invalidate old sessions.

    Implement a proper logout function.

## 7. User Enumeration

User enumeration is a reconnaissance attack in which an attacker probes an application to discover which usernames or email addresses have accounts. It works when login, signup or password reset pages respond differently for accounts that exist, in their messages or their timing. The harvested usernames are then used for password guessing and phishing.

Risks

    Brute-force attacks: Attackers can identify valid usernames and repeatedly attempt different passwords to gain access to user accounts.

    Account compromise: When username enumeration is combined with weak passwords or brute-force attacks, attackers may gain unauthorized access to accounts.

    Targeted attacks: Attackers can use discovered usernames or email addresses to conduct phishing and other targeted attacks.

    Privacy exposure: Revealing valid usernames can expose information about registered users and reduce their privacy.

Protection
A. Make Login Failures Indistinguishable

    Display a generic error message, such as "No such username or password," whenever login fails.

    Do not reveal whether the username or password is incorrect.

    Ensure HTTP responses are the same for both invalid usernames and incorrect passwords.

    Make response times similar so attackers cannot identify valid usernames through timing differences.

Supporting detail: Using identical error messages, HTTP responses, and response times prevents attackers from discovering valid usernames through the login process.
B. Don't Reveal Usernames During Password Resets

    Ensure the forgotten-password page does not reveal whether a username exists.

    Ask users to enter their registered email address.

    If the account exists, send an email containing a password-reset link.

    Display the same confirmation message whether the email address is registered or not.

Supporting detail: This prevents attackers from using the password-reset feature to identify registered users.
C. Don't Reveal Usernames During Registration

    Avoid displaying messages such as "Username already taken."

    If usernames are email addresses, provide a password-reset option when someone attempts to register with an existing email address.

    If usernames are not email addresses, protect the registration page with CAPTCHA.

    Ensure registration responses do not expose existing account information.

Supporting detail: These measures prevent attackers from using the registration process to discover valid usernames.
D. Hide Profile Pages from Anonymous Users

    Allow profile pages to be viewed only by authenticated (logged-in) users.

    Prevent anonymous visitors from accessing user profile information.

    Ensure that hidden profiles and non-existent profiles produce indistinguishable responses.

Supporting detail: Restricting profile access prevents anonymous attackers from discovering valid usernames through publicly accessible profile pages.
Key Takeaway

    Never reveal whether a username or account exists through login error messages.

    Use generic error messages and consistent HTTP responses and response times.

    Do not expose usernames through password-reset or registration processes.

    Protect profile pages from anonymous users.

    Use CAPTCHA to make automated username discovery more difficult.

## 8. Open Redirects

An open redirect is a redirection vulnerability in which an application forwards users to a URL taken from untrusted input, such as a query string parameter, without validating it. Attackers use it in phishing attacks, crafting links that start on your trusted domain but deliver the victim to a malicious site that steals credentials or installs malware.

Risks

    Phishing attacks: Attackers can use open redirects to send users from a trusted website to a malicious website, making phishing links appear legitimate.

    Malware distribution: Users may be redirected to malicious websites where they are tricked into downloading malware or harmful files.

    Website reputation damage: Attackers can misuse a trusted website's domain to make malicious links appear safe, damaging the website's reputation.

    User deception: Users may trust a link because it contains a familiar website address, but they may unknowingly end up on an attacker's website.

    Email security bypass: Spammers and attackers can exploit open redirects to bypass email spam filters and make malicious links less likely to be detected.

Protection
A. Disallow Offsite Redirects

    Prevent redirects to external domains unless they are specifically required.

    Check the URL before passing it to the redirect function.

    Allow only relative URLs that begin with a single / character.

    Reject URLs beginning with // because browsers interpret them as absolute URLs pointing to external domains.

    If external redirects are necessary, maintain a whitelist of trusted domains.

Supporting detail: Restricting redirects to internal website URLs prevents attackers from using your website as a gateway to malicious external websites.
B. Check the Referrer When Doing Redirects

    Allow redirects triggered by pages belonging to your own website.

    Check the HTTP Referer header before performing redirects.

    Ensure the referrer matches your website's domain.

    Treat redirect requests originating from external websites with suspicion.

    Use referrer checking as an additional layer of security, not as the only protection.

Supporting detail: Checking the referrer helps identify redirect requests initiated from external websites and reduces the possibility of attackers abusing redirect functionality.
Key Takeaway

    Never allow unrestricted redirects to external websites.

    Validate redirect URLs before processing them.

    Allow only safe relative URLs beginning with a single /.

    Reject URLs beginning with //.

    Use a whitelist when external redirects are required.

    Check the HTTP Referer header as an additional security measure.

## 9. Remote Code Execution

Remote code execution (RCE) is a code injection attack in which an attacker runs code of their choosing on a server from across the network. On a web server it often happens when untrusted input from an HTTP request is evaluated as code. It gives the attacker control of the process, and often the whole system

Risks

    File deletion: Attackers can execute malicious code on the server to delete important files and damage the application.

    Sensitive data theft: Attackers can access and steal confidential information, including user details, passwords, and other sensitive data.

    Malware installation: Attackers can install malicious software on the server to compromise its security.

    Unauthorized access: Attackers can execute commands and access server resources without permission.

    Server compromise: Attackers can perform malicious operations on the server, potentially affecting the entire website or application.

Protection
A. Only Pass Trusted Strings to Code Execution APIs

    Never pass untrusted user input directly to code execution functions or APIs.

    Ensure strings passed to code execution APIs come from trusted sources.

    Validate user input against an allow-list of permitted commands or scripts.

    Reject any input that does not match the approved list.

    Avoid dynamic code execution whenever it is not necessary.

Supporting detail: Many programming languages, such as Java, Python, Ruby, Node.js, and C#, support dynamic code execution. If an attacker controls the input passed to these functions, they may execute arbitrary code on the server. Allow-list validation ensures that only approved scripts can be executed.
B. Execute Domain-Specific Languages (DSLs) in a Sandbox

    Use a sandbox environment when executing Domain-Specific Language (DSL) statements.

    Restrict the permissions available to executed code.

    Limit access to sensitive resources, such as files and networks.

    Define the grammar of the DSL to control which commands and functions users can execute.

    Use a parser to validate and evaluate DSL statements safely.

    Prevent DSL scripts from accessing or modifying resources outside their permitted environment.

Supporting detail: A sandbox provides a restricted environment where user-provided scripts can execute without having full access to the server. For example, if users only need to perform mathematical calculations, they should not have access to server files or network resources.
Key Takeaway

    Never execute untrusted user input directly as code.

    Only pass trusted strings to code execution APIs.

    Validate commands and scripts using an allow-list.

    Avoid dynamic code execution whenever possible.

    Execute user-provided DSL statements inside a restricted sandbox.

    Limit file system, network, and other sensitive resource permissions.

## 10. XML External Entities

Unsecured XML parsers can permit an attacker to probe your file system for sensitive information. If your site accepts XML in any fashion, you need to ensure your parser is correctly configured.

Risks

    Sensitive file theft: Attackers can exploit XML External Entity (XXE) vulnerabilities to read arbitrary files from the server's file system.

    Server information disclosure: Attackers may access confidential configuration files, system information, and other sensitive data.

    Server compromise: Access to the server's file system can provide attackers with an initial step toward compromising the entire system.

    XML Bomb attacks: Attackers can exploit XML parsing features to consume excessive server resources, potentially causing the application to slow down or become unavailable.

    Undetected attacks: Without proper monitoring or intrusion detection, organizations may not realize that attackers are accessing their server files until significant damage has occurred.

Protection
A. Disable Parsing of Inline DTDs

    Disable inline Document Type Definitions (DTDs) in XML parser configurations.

    Ensure XML external entity processing is disabled.

    Check the security settings of XML parsing libraries because some libraries enable these features by default.

    Follow the recommended secure configuration provided by the XML parser's documentation.

    Use secure XML parsing settings to protect against both XXE and XML Bomb attacks.

Supporting detail: Inline DTDs can define external entities that reference files or resources outside the XML document. Disabling DTD processing prevents attackers from exploiting these features to access sensitive server files.
B. Limit the Permissions of Your Web Server Process

    Run web server processes with only the permissions necessary to perform their tasks.

    Follow the Principle of Least Privilege.

    Restrict access to sensitive directories and files in the server's file system.

    Prevent the web server from accessing unnecessary system resources.

    Consider using a chroot jail in Unix-based systems to restrict the server process to a specific file-system directory.

Supporting detail: Limiting server permissions reduces the damage an attacker can cause even if the web server is successfully compromised. This security approach is known as Defense in Depth.
Key Takeaway

    Disable inline DTD parsing in XML parsers.

    Disable XML external entity processing.

    Configure XML parsing libraries securely.

    Follow the Principle of Least Privilege.

    Restrict web server access to sensitive files and directories.

    Use additional isolation techniques, such as chroot jail, where appropriate.

