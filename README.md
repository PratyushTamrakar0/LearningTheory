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

SQL Injection: Risks & Protection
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

## 2. Cross-Site Scripting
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

