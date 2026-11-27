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

    
