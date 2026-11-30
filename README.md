# NETWORKWALKS-B084-Week4

# BLACK BOX PENETRATION TESTING REPORT

**NetworkWalks Cybersecurity Training**

| Project Information | Details |
|---|---|
| Project | Mediroza Hospital |
| Batch | B083 |
| Assessment | Week 4 |
| Target | medirozahospital.com |
| Testing Type | Black Box Penetration Testing |
| Duration | Five days |
| Report Date | November 29, 2026 |
| Classification | Confidential – Educational Purposes |

## 1. Executive Summary

This penetration testing assessment was conducted as part of the NetworkWalks Week 4 cybersecurity training program.

The primary objective was to identify security vulnerabilities, evaluate authentication mechanisms, investigate potential confidential information exposure, and assess the effectiveness of the target application's security controls.

The assessment involved reconnaissance, network scanning, web application analysis, authentication testing, and password recovery exercises.

A CMS version disclosure vulnerability was identified. A potential authentication bypass was also reported during testing, but additional evidence is required to validate its impact.

## 2. Scope and Rules of Engagement

The assessment was conducted within an authorized training environment.

- Target: medirozahospital.com
- Testing methodology: Black Box
- Testing limited to the authorized domain
- No denial-of-service attacks
- No social engineering
- Confidential information must be handled responsibly.

## 3. Tools and Testing Environment

| Tool | Purpose |
|---|---|
| Kali Linux | Penetration testing environment |
| Ubuntu | Linux workstation |
| WhatWeb | Web technology identification |
| WAFW00F | Web application firewall detection |
| Nmap | Network and service enumeration |
| Nslookup | DNS reconnaissance |
| cURL | HTTP response and header analysis |
| Burp Suite | Web application security testing |
| John the Ripper | Offline password recovery |
| PDF2John | PDF password hash extraction |
| RockYou | Password recovery wordlist |
| QPDF | PDF encryption verification |

## 4. Penetration Testing Methodology

### Phase 1 – Reconnaissance

Initial information gathering was performed to understand the target infrastructure.

Activities included:

- DNS enumeration
- Web server identification
- CMS fingerprinting
- HTTP response analysis
- WAF assessment
- Website source code inspection

**Results:**

- LiteSpeed web server identified.
- HTTP 200 response observed.
- HTTPS connectivity established.
- Staff and patient login portals identified.
- Mediroza CMS version 1.4.2 disclosed in the HTML source.

**Status: Completed**

### Phase 2 – Scanning and Enumeration

Nmap was used to identify accessible ports and potential network entry points.

The previously recorded Week 3 scan provided the following baseline:

| Scan Result | Count |
|---|---:|
| TCP ports scanned | 1,000 |
| Open ports | 12 |
| Closed ports | 1 |
| Filtered ports | 987 |

Open ports alone do not establish the existence of exploitable vulnerabilities.

**Status: Completed – baseline enumeration**

### Phase 3 – Vulnerability Assessment

The web application was assessed for potential weaknesses involving:

- Security misconfiguration
- Information disclosure
- Authentication weaknesses
- SQL injection
- Access control
- Sensitive information exposure
- HTTP security headers

Burp Suite was used to inspect authentication requests and application responses.

### Phase 4 – Controlled Exploitation

Authentication testing was conducted against the authorized training application.

Initial login attempts were unsuccessful. A subsequent authentication bypass was reported during the practical exercise.

Additional screenshots and HTTP request/response evidence are required to confirm the bypass and determine the extent of access obtained.

### Phase 5 – Password Recovery

An offline PDF password recovery exercise was performed using John the Ripper and supporting tools.

The exercise demonstrated password hash extraction, dictionary-based password recovery, and PDF decryption.

However, recovery of all three target-specific confidential PDFs has not yet been independently verified.

## 5. Security Findings

### Finding 01 – CMS Version Disclosure

**Risk Rating:** Low

**Status:** Confirmed

**Description:**  
The application publicly exposes its CMS version through the HTML source code.

**Evidence:**  
Mediroza CMS 1.4.2

**Potential Impact:**  
An attacker could use this information to research version-specific vulnerabilities and improve targeted reconnaissance.

**Recommendations:**

- Remove unnecessary CMS version information.
- Maintain updated software and dependencies.
- Conduct regular vulnerability assessments.

### Finding 02 – Potential SQL Injection Authentication Bypass

**Potential Risk Rating:** High

**Status:** Reported – validation pending

**Description:**  
A potential authentication bypass was reported during controlled login testing.

**Potential Impact:**

- Unauthorized application access
- Exposure of confidential records
- Authentication control circumvention
- Potential compromise of sensitive information

**Recommendations:**

- Implement parameterized database queries.
- Validate server-side input.
- Apply least-privilege database permissions.
- Implement authentication monitoring.
- Perform regular application security testing.

### Finding 03 – Potential Security Header Misconfiguration

**Potential Risk Rating:** Low

**Status:** Requires evidence validation

**Description:**  
HTTP response headers were inspected for missing or improperly configured browser security controls.

**Recommendations:**

- Implement appropriate Content Security Policy.
- Configure HTTP Strict Transport Security.
- Implement X-Content-Type-Options.
- Configure protection against unauthorized framing.

## 6. Milestone Assessment

| Milestone | Objective | Status |
|---|---|---|
| M1 | Initial access and retrieval of three confidential patient PDFs | Partial |
| M2 | Password recovery and decryption of three PDFs | Practical exercise completed; target files unverified |
| M3 | Identify employee salary and shareholder information exposure | Unverified |
| M4 | Prepare professional penetration testing report | Report prepared |

## 7. Risk Assessment Summary

| Finding | Severity | Verification |
|---|---|---|
| CMS version disclosure | Low | Confirmed |
| Potential authentication bypass | High | Pending |
| Security header misconfiguration | Low | Pending |
| Confidential PDF exposure | Not rated | Unverified |
| Employee and shareholder data exposure | Not rated | Unverified |

## 8. Remediation Recommendations

1. Strengthen application authentication mechanisms.
2. Use secure database query methods.
3. Remove unnecessary technology and version disclosures.
4. Enforce role-based access control.
5. Protect confidential documents against unauthorized access.
6. Apply strong encryption and password policies.
7. Implement appropriate HTTP security headers.
8. Conduct periodic penetration testing and security monitoring.

## 9. Skills Demonstrated

- Linux command-line operations
- Network reconnaissance
- DNS enumeration
- Port and service scanning
- Web application security assessment
- HTTP traffic analysis
- Authentication security testing
- Offline password recovery
- Vulnerability identification
- Risk assessment
- Professional security reporting

## 10. Conclusion

The Week 4 Black Box Penetration Testing project provided practical experience in assessing network and web application security within an authorized training environment.

The assessment successfully identified information disclosure and demonstrated practical reconnaissance, authentication testing, and password recovery techniques.

Further evidence is required to validate the reported authentication bypass and complete the confidential information exposure objectives.

The findings emphasize the importance of secure authentication, input validation, access control, encryption, and continuous security monitoring.

**End of Report**

*NetworkWalks – Week 4 Cybersecurity Practical Assessment*
