# Web Application Security Capstone Project

## Scope
Assessment of a deliberately vulnerable web application as part of SCSA training.
The objective was to identify security weaknesses, analyze impact, and propose remediation.

## Methodology
- Directory and file enumeration
- Frontend logic analysis
- Authentication testing
- File upload testing
- Impact evaluation

## Key Findings

### Exposed Frontend Logic
Several JavaScript files were publicly accessible and revealed backend logic, including:
- Status codes
- Authentication behavior
- Application flow details

This information significantly reduced the effort required to bypass controls.

### File Upload Vulnerability
A privileged user role allowed file uploads with insufficient validation.
An injected payload executed when content was viewed by other users.

### Cross-Site Scripting (XSS)
A stored XSS vulnerability was identified, triggering automatically when a specific page was loaded.

**Impact**
- Session compromise
- Account impersonation
- Loss of user trust

## Risk Assessment
The XSS vulnerability was classified as critical due to the potential for session hijacking and
persistent exploitation.

## Recommendations
- Restrict access to frontend logic files
- Properly validate and sanitize all user input
- Implement strict file upload controls
- Apply secure cookie attributes
- Conduct regular security testing

## Conclusion
The project demonstrated how multiple moderate issues can combine into a critical security failure
when proper controls are not enforced.

A sanitized version of the original capstone report is included for additional context.
