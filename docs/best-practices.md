# Best Practices Guide

Professional and ethical guidelines for using the DefaultCreds-cheat-sheet project.

## Table of Contents

1. [Legal and Ethical Considerations](#legal-and-ethical-considerations)
2. [Authorization and Scope](#authorization-and-scope)
3. [Testing Methodology](#testing-methodology)
4. [Documentation Standards](#documentation-standards)
5. [Responsible Disclosure](#responsible-disclosure)
6. [Operational Security](#operational-security)
7. [Tool Maintenance](#tool-maintenance)

## Legal and Ethical Considerations

### Fundamental Principles

**Always Remember:**
- Default credential testing is ONLY legal with proper authorization
- Unauthorized access is illegal in most jurisdictions
- "Educational purposes" is NOT a legal defense
- Ignorance of the law is NOT an excuse

### Legal Framework

#### United States
- **Computer Fraud and Abuse Act (CFAA)**: Criminalizes unauthorized access
- **Stored Communications Act**: Protects electronic communications
- **State Laws**: Many states have additional computer crime laws

#### European Union
- **Network and Information Systems Directive**: Security requirements
- **GDPR**: Data protection implications
- **National Laws**: Each member state has specific cybercrime laws

#### International
- **Budapest Convention**: International cybercrime treaty
- **National Laws**: Always check local legislation

### Ethical Guidelines

Follow industry-standard ethical frameworks:

1. **Respect Privacy**: Only access data necessary for testing
2. **Minimize Impact**: Avoid disruption to services
3. **Maintain Confidentiality**: Protect client information
4. **Professional Conduct**: Follow professional codes of ethics
5. **Responsible Disclosure**: Report vulnerabilities responsibly

## Authorization and Scope

### Getting Proper Authorization

#### Written Authorization Required

Always obtain written authorization before testing. Authorization should include:

```
SECURITY TESTING AUTHORIZATION

Client: [Company Name]
Tester: [Your Name/Company]
Date: [Date]

Scope:
- Target Systems: [Specific IP ranges, domains, or systems]
- Testing Types: [Default credential testing, credential brute-forcing]
- Timeline: [Start date] to [End date]
- Restrictions: [Out-of-scope systems, prohibited actions]

Authorized by:
Name: [Authorizing person]
Title: [Title]
Signature: __________________
Date: __________________
```

#### Scope Definition

Clearly define:
- **In-Scope**: Systems you CAN test
- **Out-of-Scope**: Systems you CANNOT test
- **Timeframe**: When testing is allowed
- **Restrictions**: Actions that are prohibited
- **Emergency Contacts**: Who to contact if issues arise

### Types of Engagements

#### 1. Internal Security Audit
**Authorization**: Company security team or management
**Scope**: Internal systems only
**Purpose**: Identify default credentials in internal infrastructure

#### 2. External Penetration Test
**Authorization**: Signed contract and statement of work
**Scope**: Defined external-facing systems
**Purpose**: Assess external security posture

#### 3. Red Team Engagement
**Authorization**: Executive-level approval
**Scope**: May be broader, potentially unknown to some staff
**Purpose**: Simulate real-world attack scenarios

#### 4. Bug Bounty Program
**Authorization**: Program terms and conditions
**Scope**: Defined in program policy
**Purpose**: Identify vulnerabilities for rewards

## Testing Methodology

### Systematic Approach

#### Phase 1: Reconnaissance
```bash
# 1. Identify systems and services
nmap -sV -p- <target-range> -oA recon

# 2. Identify technologies
whatweb <target>
nmap -sC <target>

# 3. Document findings
# Create inventory of discovered systems
```

#### Phase 2: Credential Research
```bash
# 1. Search for default credentials based on discovered technologies
python3 creds search <technology>

# 2. Document potential credentials
# Create organized lists per system type

# 3. Prioritize testing
# Start with high-value targets
```

#### Phase 3: Testing
```bash
# 1. Test systematically
# - One system at a time
# - Document each attempt
# - Note successful authentications

# 2. Verify findings
# - Confirm access is repeatable
# - Document exact credentials used
# - Take screenshots as evidence

# 3. Avoid detection
# - Rate limit attempts
# - Use realistic user agents
# - Avoid triggering security alerts
```

#### Phase 4: Documentation
```bash
# 1. Document findings immediately
# - System details
# - Credentials used
# - Level of access gained
# - Business impact

# 2. Create evidence
# - Screenshots
# - Command outputs
# - Timestamps
```

### Rate Limiting and Throttling

**Avoid aggressive testing that could:**
- Trigger security alerts
- Lock out legitimate users
- Cause service disruptions
- Generate excessive logs

**Best Practice: Rate Limiting**
```python
import time

def test_with_rate_limit(credentials, delay=2):
    """Test credentials with rate limiting"""
    for cred in credentials:
        test_credential(cred)
        time.sleep(delay)  # Wait between attempts
```

**Recommended Delays:**
- SSH: 5-10 seconds between attempts
- Web forms: 2-5 seconds between attempts
- API endpoints: 1-3 seconds between attempts

### Account Lockout Awareness

**Warning Signs:**
- Multiple failed authentication attempts
- Account lockout policies in place
- Monitoring/alerting systems

**Best Practices:**
1. **Check lockout policies** before testing
2. **Limit attempts** to avoid lockouts
3. **Coordinate with client** to whitelist testing source
4. **Have recovery plan** if lockouts occur

## Documentation Standards

### Testing Documentation

#### Test Record Template

```markdown
### Test Record: Default Credential Test

**Test ID**: TEST-001
**Date**: 2025-11-16
**Tester**: [Your Name]
**Target**: 192.168.1.100
**Product**: Apache Tomcat 9.0.x

**Credentials Tested**:
1. admin:admin - FAILED
2. tomcat:tomcat - FAILED
3. admin:tomcat - SUCCESS

**Successful Authentication**:
- Username: admin
- Password: tomcat
- Access Level: Full administrative access
- URL: http://192.168.1.100:8080/manager/html

**Evidence**:
- Screenshot: evidence/TEST-001-success.png
- Response headers: evidence/TEST-001-headers.txt

**Business Impact**: HIGH
- Full administrative access to application server
- Ability to deploy malicious applications
- Access to application configuration and data

**Recommendations**:
1. Change default credentials immediately
2. Implement strong password policy
3. Enable multi-factor authentication
4. Review access logs for unauthorized access
```

### Report Writing

#### Executive Summary Template

```markdown
# Security Assessment Report: Default Credentials

## Executive Summary

**Assessment Period**: [Start] to [End]
**Systems Tested**: [Number] systems
**Findings**: [Number] systems with default credentials

### Key Findings:
- [X] systems accessible with default credentials
- [Y] high-risk findings requiring immediate remediation
- [Z] medium-risk findings requiring remediation

### Business Impact:
[Brief description of overall risk to organization]

### Recommendations:
1. [Priority 1 recommendations]
2. [Priority 2 recommendations]
3. [Priority 3 recommendations]
```

#### Technical Findings Template

```markdown
## Finding: Default Credentials on [System]

**Severity**: Critical / High / Medium / Low
**System**: [IP/Hostname]
**Product**: [Product name and version]
**Credentials**: [username]/[password]

### Description:
[Detailed description of the finding]

### Impact:
[Business and technical impact]

### Affected Systems:
- System 1: [IP/Hostname]
- System 2: [IP/Hostname]

### Steps to Reproduce:
1. Navigate to [URL]
2. Enter username: [username]
3. Enter password: [password]
4. Observe successful authentication

### Evidence:
[Screenshots, logs, outputs]

### Remediation:
**Immediate Actions**:
1. Change default credentials
2. [Additional immediate actions]

**Long-term Actions**:
1. Implement password policy
2. [Additional long-term actions]

### References:
- OWASP: WSTG-ATHN-02
- CWE-798: Use of Hard-coded Credentials
```

## Responsible Disclosure

### Disclosure Timeline

**Standard Timeline:**
- **Day 0**: Discovery
- **Day 1-7**: Document and verify finding
- **Day 7**: Initial disclosure to vendor/organization
- **Day 30**: Follow-up if no response
- **Day 60**: Second follow-up
- **Day 90**: Consider public disclosure (if critical and unpatched)

**Critical Findings:**
- Reduce timeline for actively exploited vulnerabilities
- Coordinate with CERT/CC or similar organizations
- May require immediate disclosure

### Disclosure Template

```markdown
Subject: Security Disclosure: Default Credentials in [Product]

Dear Security Team,

I am writing to responsibly disclose a security vulnerability I have discovered in [Product].

**Vulnerability Details**:
- Product: [Product name and version]
- Vulnerability Type: Default Credentials
- Severity: [Critical/High/Medium/Low]
- Affected Versions: [Version range]

**Description**:
[Brief description]

**Impact**:
[Business impact]

**Proof of Concept**:
[Non-harmful PoC demonstrating the issue]

**Recommended Remediation**:
[Your recommendations]

**Disclosure Timeline**:
I plan to publicly disclose this finding on [date], approximately 90 days from today. This timeline allows for patch development and deployment.

**Contact Information**:
[Your contact details]

I am available to discuss this finding and provide additional information as needed.

Best regards,
[Your Name]
```

## Operational Security

### Protecting Test Data

#### Secure Storage
```bash
# Encrypt findings
gpg --symmetric --cipher-algo AES256 findings.txt

# Secure file permissions
chmod 600 sensitive_data.txt

# Use encrypted containers
# Consider VeraCrypt or LUKS for sensitive data
```

#### Secure Communication
- Use encrypted email (PGP/GPG)
- Use secure file transfer (SFTP, SCP)
- Avoid transmitting credentials in plain text
- Use secure collaboration platforms

### Logging and Audit Trail

#### Test Activity Logging
```python
import logging
from datetime import datetime

# Configure logging
logging.basicConfig(
    filename=f'test_log_{datetime.now().strftime("%Y%m%d")}.log',
    level=logging.INFO,
    format='%(asctime)s - %(levelname)s - %(message)s'
)

# Log test activity
logging.info(f"Testing target: {target}")
logging.info(f"Credentials: {username}/{password}")
logging.info(f"Result: {result}")
```

### Evidence Handling

**Chain of Custody:**
1. Document when evidence was collected
2. Document who collected it
3. Document how it was stored
4. Document who has accessed it
5. Maintain integrity (hashing)

**Evidence Integrity:**
```bash
# Create hash of evidence
sha256sum evidence.png > evidence.png.sha256

# Verify integrity later
sha256sum -c evidence.png.sha256
```

## Tool Maintenance

### Keeping DefaultCreds Updated

#### Regular Updates
```bash
# Weekly update routine
cd DefaultCreds-cheat-sheet
git pull origin main
rm DefaultCreds_db.json
python3 creds search test  # Rebuild database
```

#### Contributing Back
When you discover new default credentials:

1. Verify they are legitimate defaults
2. Check for duplicates
3. Follow contribution guidelines
4. Submit pull request

### Security of Testing Systems

**Secure Your Testing Environment:**
1. Use dedicated testing systems
2. Keep tools updated
3. Use VM snapshots for clean states
4. Isolate testing network
5. Encrypt testing data

**Testing System Checklist:**
- [ ] Operating system updated
- [ ] Python and dependencies updated
- [ ] DefaultCreds database updated
- [ ] VPN configured (if required)
- [ ] Logging enabled
- [ ] Data encrypted
- [ ] Backup configured

## Compliance Considerations

### Industry Standards

#### PCI DSS
- Requirement 2.1: Change vendor-supplied defaults
- Regular scanning for default credentials
- Quarterly security assessments

#### NIST Cybersecurity Framework
- PR.AC-1: Identities and credentials are managed
- DE.CM-7: Monitoring for unauthorized credentials

#### ISO 27001
- A.9.2.3: Management of privileged access rights
- A.9.4.3: Password management system

### Documentation Requirements

Different standards require different documentation:
- **Test plans**: What you will test
- **Test results**: What you found
- **Remediation tracking**: How issues were fixed
- **Compliance reports**: Proof of compliance

## Training and Awareness

### Continuous Learning

Stay current with:
- New default credentials
- Emerging products and technologies
- Changes in legal landscape
- New testing techniques

### Resources
- OWASP Testing Guide
- NIST Special Publications
- SANS Reading Room
- Security conferences and training

---

**Remember**: With great power comes great responsibility. Use these tools ethically and legally.

**Last Updated**: 2025-11-16
**Version**: 1.0
