# Securify-Bug-Bounty-Program

# Bug Bounty Program Policy

**Last Updated:** 26-07-2026

**We are actively working on conducting BUG BOUNTY PROGRAM STAY TURNED**

**NOTE: INDIAN RESEARCHERS ONLY WE MADE PAYMENTS ONLY VIA PHONEPE , GPAY , NAVI UPI , PayTM.** 

Welcome to the **Securify Bug Bounty Program**.

We value the security community and appreciate the efforts of security researchers who help us identify and responsibly disclose vulnerabilities. This policy explains what systems are in scope, what qualifies for rewards, and the rules for participating.

---

# Program Goals

Our goal is to improve the security of our products and protect our users by encouraging responsible vulnerability disclosure.

---

# Scope

The following assets are eligible for testing unless otherwise noted.

### Mobile Applications

* Android application: Announcing soon

Only assets explicitly listed above are considered in scope.

---

# Eligible Vulnerabilities

Examples include, but are not limited to:

* Remote Code Execution (RCE)
* SQL Injection (SQLi)
* NoSQL Injection
* Command Injection
* Server-Side Request Forgery (SSRF)
* Cross-Site Scripting (Stored, Reflected, DOM)
* Authentication Bypass
* Authorization Issues (IDOR/BOLA)
* Privilege Escalation
* Account Takeover
* Sensitive Information Disclosure
* Directory Traversal
* XML External Entity (XXE)
* Deserialization
* Template Injection
* Business Logic Vulnerabilities
* Race Conditions
* Security Misconfigurations
* Open Redirects (where meaningful security impact exists)
* CSRF (where impactful)
* Clickjacking (when exploitable)
* CORS Misconfigurations
* OAuth/OIDC Security Issues
* JWT Vulnerabilities
* Session Management Issues
* Rate Limiting Bypass
* Payment or Purchase Manipulation
* Stored File Upload Vulnerabilities
* Cache Poisoning
* Host Header Injection
* Email Verification Bypass
* Password Reset Vulnerabilities

---

# Out of Scope

The following are generally not eligible for rewards:

* Missing HTTP security headers
* Missing email security records (SPF, DKIM, DMARC)
* Self-XSS
* CSRF without meaningful impact
* Clickjacking on non-sensitive pages
* Open redirects without demonstrated security impact
* Rate limiting issues causing inconvenience only
* Username enumeration
* Banner disclosure
* Version disclosure
* Missing cookie flags without exploitability
* Weak SSL/TLS configurations without practical impact
* Information available from public sources
* Social engineering attacks
* Phishing
* Physical attacks
* Denial of Service (DoS)
* Distributed Denial of Service (DDoS)
* Brute-force attacks against production systems
* Automated vulnerability scanner results without proof of exploitability
* Missing best practices without security impact
* Duplicate reports
* Recently disclosed third-party library CVEs without a working exploit against our systems

---

# Exclusions

The following activities are prohibited:

* Accessing data belonging to other users beyond what is necessary to demonstrate the issue.
* Modifying or deleting customer data.
* Permanently disrupting services.
* Malware deployment.
* Spam.
* Cryptocurrency mining.
* Destructive testing.
* Mass account creation.
* Automated scanning that significantly impacts availability.
* Attacks against employees.
* Public disclosure before remediation.
* Violating applicable laws.

---

# Safe Harbor

We will not pursue legal action against researchers who:

* Follow this policy.
* Act in good faith.
* Report vulnerabilities responsibly.
* Avoid unnecessary access to user data.
* Stop testing after confirming a vulnerability.

---

# Report Requirements

Please include:

* Vulnerability title
* Target URL or application
* Severity assessment
* Detailed description
* Impact
* Step-by-step reproduction
* Proof of Concept
* Screenshots or videos (if applicable)
* Suggested remediation
* CVSS score (optional)

Incomplete reports may require additional information before review.

---

# Reward Eligibility

Rewards are based on:

* Severity
* Exploitability
* Business impact
* Quality of report
* Novelty
* Reproducibility

Duplicates are generally not eligible.

---

# Reward Guidelines

| Severity      |           Reward |
| ------------- | ---------------: |
| Execptional   | INR upto 2000    |
| Critical      | INR200 – 1000    |
| High          | INR150 –200      |
| Medium        | INR 50-100       |
| Low           | INR 20-50        |
| Informational | Recognition only |

Rewards are discretionary and depend on the quality and impact of the submission.

---

# Disclosure Timeline

* Initial response: within 3 business days
* Triage: within 7 business days
* Status updates: at least every 14 days
* Target remediation: depends on severity
* Public disclosure: only after written approval or remediation

---

# Recognition

Researchers may be listed in our Hall of Fame unless they request anonymity.

---

# Report Submission

Please send reports to:

**Email:** [support@navisecagents.shop](mailto:support@navisecagents.shop)

Subject:

Security Vulnerability Report – [Title]

---

# Hall of Fame

We sincerely thank the security researchers who help keep our users safe.

---

# Legal

Participation in this program constitutes acceptance of this policy. We reserve the right to modify or terminate the program at any time.

Thank you for helping improve the security of our products.
