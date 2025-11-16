# DefaultCreds-cheat-sheet Project Analysis

## Executive Summary

The DefaultCreds-cheat-sheet is a comprehensive security research project that aggregates default credentials for various products and vendors. This repository serves as a critical resource for penetration testers, red teamers, and blue teamers during security assessments and infrastructure hardening efforts.

## Project Overview

### Purpose
- **Primary Goal**: Centralized repository of default credentials for known vendors and products
- **Security Context**: Educational and authorized security testing only
- **Use Cases**:
  - Penetration testing engagements
  - Red team operations
  - Blue team defensive security assessments
  - Vulnerability discovery and remediation
  - Security awareness training

### Key Statistics
- **Total Entries**: 3,343+ default credential combinations
- **Unique Products/Vendors**: 1,071
- **Unique Usernames**: 1,059
- **Unique Passwords**: 1,546
- **Most Common Vendor**: Oracle (235 entries)
- **Most Common Username**: `<blank>` (703 occurrences)
- **Most Common Password**: `<blank>` (455 occurrences)

## Project Structure

### Core Files

#### 1. DefaultCreds-Cheat-Sheet.csv
- **Type**: Primary dataset
- **Format**: CSV (Comma-Separated Values)
- **Size**: 3,356 lines
- **Columns**: Product/Vendor, Username, Password
- **Purpose**: Main database of default credentials in human-readable format

#### 2. DefaultCreds_db.json
- **Type**: JSON database
- **Size**: 270,960 bytes (~265 KB)
- **Format**: TinyDB compatible JSON structure
- **Purpose**: Optimized database for the CLI tool
- **Structure**:
  ```json
  {
    "_default": {
      "id": {
        "product": "product name",
        "username": "username",
        "password": "password"
      }
    }
  }
  ```

#### 3. creds (Python CLI Tool)
- **Type**: Executable Python script
- **Location**: `/creds`
- **Version**: 0.1 (Development)
- **Author**: ihebski
- **Purpose**: Command-line interface for searching default credentials
- **Dependencies**:
  - tinydb (4.3): Lightweight document-oriented database
  - requests: HTTP library for downloading updates
  - prettytable: ASCII table formatting
  - fire: CLI framework
  - pathlib: File path operations

#### 4. ssh_keys/ Directory
- **Type**: Directory containing default SSH keys
- **Purpose**: Collection of known default SSH private/public key pairs
- **Source**: Extracted from RouterSploit project
- **Format**: JSON files with key metadata + .key files with actual keys
- **Count**: 10 different products with vulnerable SSH keys

### Documentation Files

#### README.md
- **Size**: 101,536 bytes (~99 KB)
- **Content**: Comprehensive project documentation with full credential table
- **Sections**:
  - Motivation
  - Statistics
  - Sources attribution
  - Usage instructions
  - Contribution guidelines
  - Disclaimer

#### CONTRIBUTING.md
- **Purpose**: Contribution guidelines for adding new credentials
- **Guidelines**:
  - Blank passwords standardized as `<blank>`
  - Alphabetical sorting required
  - Duplicate checking before submission
  - Case-sensitive vendor name reuse

#### LICENSE
- **Type**: Open source license file
- **Purpose**: Legal terms and conditions

### Analysis Files

#### DefaultCreds-Cheat-Sheet.ipynb
- **Type**: Jupyter Notebook
- **Purpose**: Data analysis and visualization
- **Library**: pandas
- **Analysis**: Statistical overview of the dataset
- **Output**: Dataset statistics and distribution

## Technical Architecture

### CLI Tool Architecture

The `creds` script implements a simple but effective architecture:

```
┌─────────────────────┐
│   User Command      │
│   python3 creds     │
│   search <keyword>  │
└──────────┬──────────┘
           │
           ▼
┌─────────────────────┐
│   Fire CLI          │
│   Framework         │
└──────────┬──────────┘
           │
           ▼
┌─────────────────────┐
│   search()          │
│   Function          │
└──────────┬──────────┘
           │
           ▼
┌─────────────────────┐
│   TinyDB Query      │
│   Engine            │
└──────────┬──────────┘
           │
           ▼
┌─────────────────────┐
│   Results           │
│   Formatter         │
│   (PrettyTable)     │
└─────────────────────┘
```

### Database Management

**Initialization Process**:
1. First run checks if database is empty
2. If empty, downloads latest CSV from GitHub
3. Converts CSV to JSON format
4. Stores in TinyDB with caching middleware
5. Subsequent searches use cached database

**Update Mechanism**:
- Manual update: Delete `DefaultCreds_db.json` and run search
- Auto-downloads from: `https://raw.githubusercontent.com/ihebski/DefaultCreds-cheat-sheet/main/DefaultCreds-Cheat-Sheet.csv`

## Data Sources

The project aggregates credentials from multiple trusted sources:

1. **Changeme** (https://github.com/ztgrace/changeme)
   - Automated default credential scanner
   - Well-maintained credential database

2. **RouterSploit** (https://github.com/threat9/routersploit)
   - Exploitation framework for embedded devices
   - SSH keys and router credentials

3. **betterdefaultpasslist** (https://github.com/govolution/betterdefaultpasslist)
   - Curated default password lists

4. **SecLists** (https://github.com/danielmiessler/SecLists)
   - Security tester's companion
   - Comprehensive password lists

5. **ics-default-passwords** (https://github.com/arnaudsoullie/ics-default-passwords)
   - Industrial Control Systems credentials
   - Critical infrastructure focus

6. **Vendor Documentation**
   - Official manuals and documentation
   - Public security advisories

## Security Considerations

### Responsible Use
- **Educational Purpose Only**: This tool is for authorized security testing
- **Authorization Required**: Only use on systems you own or have permission to test
- **Legal Compliance**: Follow all applicable laws and regulations
- **Ethical Guidelines**: Align with OWASP testing guidelines

### OWASP Alignment
The project supports OWASP Web Security Testing Guide:
- **WSTG-ATHN-02**: Testing for Default Credentials
- Helps identify and mitigate this common security flaw

### Risk Categories Covered
- **Web Applications**: Admin panels, web interfaces
- **Network Devices**: Routers, switches, firewalls
- **IoT Devices**: Cameras, sensors, smart devices
- **Industrial Systems**: SCADA, ICS, PLCs
- **Enterprise Software**: Databases, application servers
- **Operating Systems**: Default OS credentials

## Notable Product Categories

### Top Vendors by Entry Count
1. **Oracle**: 235 entries (databases, applications)
2. **3com**: Extensive network device coverage
3. **Apache Tomcat**: Multiple application server versions
4. **Weblogic**: Various authentication combinations
5. **Network Equipment**: Cisco, Juniper, Fortinet, etc.

### Access Types Covered
- **Web Interfaces** (marked as "web")
- **SSH Access** (marked as "ssh")
- **FTP Services** (marked as "ftp")
- **Operating Systems** (marked as "OS")
- **General/Unspecified** (no marker)

## Integration with Other Tools

### Pass Station
- **Created by**: noraj
- **Type**: Advanced CLI & library
- **Repository**: https://github.com/sec-it/pass-station
- **Features**:
  - Advanced search (fields, switches, regex)
  - Multiple output formats (table, JSON, YAML, CSV)
  - Syntax highlighting
  - More powerful than basic `creds` script
- **Use Case**: Production penetration testing workflows

## Data Quality & Standards

### Standardization
- **Blank Passwords**: Represented as `<blank>`
- **Empty Fields**: Represented as `<N/A>` or empty string
- **Case Sensitivity**: Preserved from original sources
- **Sorting**: Alphabetically by Product/Vendor name

### Known Issues
- Some duplicate entries exist (different case variations)
- Not all entries include access method (web/ssh/ftp)
- Password complexity varies widely
- Some entries are product families rather than specific versions

## Development Status

- **Current Status**: ✓ Project in progress
- **Version**: 0.1 (Development)
- **Last Update**: Recent (actively maintained)
- **Community**: Accepting contributions via pull requests

## Contribution Workflow

1. Search for existing credentials before adding
2. Verify credentials are legitimate defaults
3. Follow standardization guidelines
4. Sort alphabetically
5. Submit pull request
6. Include source/reference if possible

## Files Excluded from Analysis

### .git/
- Standard Git version control directory
- Contains repository history and metadata

## Potential Improvements

1. **Data Enhancement**:
   - Add CVE references where applicable
   - Include product version numbers
   - Add affected product years/versions
   - Link to vendor security advisories

2. **Tool Enhancement**:
   - Add export functionality to `creds` tool
   - Implement credential verification module
   - Add filtering by access type (web/ssh/ftp)
   - Create API endpoint for integration

3. **Documentation**:
   - Add usage examples for common scenarios
   - Create video tutorials
   - Provide mitigation strategies per product
   - Add testing methodology guide

4. **Automation**:
   - Automated credential verification
   - Integration with popular pentesting frameworks
   - CI/CD for data validation
   - Automated duplicate detection

## Related Projects & Tools

1. **Changeme**: Automated credential scanner
2. **RouterSploit**: Router exploitation framework
3. **Metasploit**: Integration potential
4. **Nmap NSE Scripts**: Complementary scanning
5. **Hydra**: Credential brute-forcing
6. **Medusa**: Parallel credential testing

## Conclusion

The DefaultCreds-cheat-sheet project represents a valuable community resource for security professionals. With over 3,300 credential combinations covering 1,071 products, it serves as an essential tool for:

- Identifying systems with default credentials
- Security assessment and penetration testing
- Infrastructure hardening
- Security awareness and training

The project's strength lies in its:
- Comprehensive coverage across multiple vendors
- Multiple data formats (CSV, JSON)
- Simple CLI interface
- Active community maintenance
- Clear ethical guidelines

For organizations, this project highlights the critical importance of changing default credentials during system deployment and regular security audits to identify exposed systems.

---

**Analysis Date**: 2025-11-16
**Analyzed by**: Claude Code
**Project Repository**: https://github.com/ihebski/DefaultCreds-cheat-sheet
