# DefaultCreds-cheat-sheet Documentation Index

Welcome to the comprehensive documentation for the DefaultCreds-cheat-sheet project.

## Documentation Overview

This documentation suite provides complete guidance for using, understanding, and contributing to the DefaultCreds-cheat-sheet project.

### Table of Contents

1. [Quick Start](#quick-start)
2. [Documentation Structure](#documentation-structure)
3. [Main Documentation Files](#main-documentation-files)
4. [Additional Resources](#additional-resources)
5. [Navigation Guide](#navigation-guide)

## Quick Start

### For First-Time Users

1. **Read**: [Project Analysis (claude.md)](../claude.md) - Understand what this project is about
2. **Install**: Follow the [Installation Guide](#installation-guide) below
3. **Learn**: Review the [Command Reference](command-reference.md) - Learn how to use the tools
4. **Practice**: Try the [Usage Examples](usage-examples.md) - Hands-on examples
5. **Explore**: Check [Best Practices](best-practices.md) - Professional usage guidelines

### For Security Professionals

1. **Quick Reference**: [Command Reference](command-reference.md)
2. **Integration**: [Integration Guide](integration-guide.md)
3. **Best Practices**: [Best Practices](best-practices.md)
4. **API Reference**: [API Documentation](api-reference.md)

### For Contributors

1. **Contributing**: [../CONTRIBUTING.md](../CONTRIBUTING.md)
2. **Data Standards**: [Data Standards](data-standards.md)
3. **Development**: [Development Guide](development-guide.md)

## Documentation Structure

```
DefaultCreds-cheat-sheet/
├── README.md                    # Main project README
├── claude.md                    # Comprehensive project analysis
├── CONTRIBUTING.md              # Contribution guidelines
├── LICENSE                      # License information
│
└── docs/                        # Documentation directory
    ├── index.md                 # This file - Documentation index
    ├── command-reference.md     # Complete command reference
    ├── usage-examples.md        # Practical usage examples
    ├── best-practices.md        # Security and usage best practices
    ├── integration-guide.md     # Integration with other tools
    ├── api-reference.md         # API and programmatic usage
    ├── data-standards.md        # Data format and standards
    ├── development-guide.md     # Development and contribution guide
    ├── faq.md                   # Frequently asked questions
    └── troubleshooting.md       # Common issues and solutions
```

## Main Documentation Files

### 1. Project Analysis ([claude.md](../claude.md))

**Audience**: Everyone
**Purpose**: Comprehensive project analysis and overview

**Contents**:
- Executive summary
- Project structure
- Technical architecture
- Data sources
- Security considerations
- Statistics and insights

**When to Read**: First time learning about the project

### 2. Command Reference ([command-reference.md](command-reference.md))

**Audience**: Practitioners, Security Professionals
**Purpose**: Complete command and usage reference

**Contents**:
- Installation instructions
- CLI tool usage
- Advanced usage patterns
- SSH keys usage
- Data manipulation
- Integration examples
- Troubleshooting

**When to Read**: When you need to use the tools

### 3. Usage Examples ([usage-examples.md](usage-examples.md))

**Audience**: Beginners, Practitioners
**Purpose**: Practical, real-world usage scenarios

**Contents**:
- Basic search examples
- Pentesting scenarios
- Automation examples
- Script templates
- Common workflows

**When to Read**: When learning to use the tools practically

### 4. Best Practices ([best-practices.md](best-practices.md))

**Audience**: Security Professionals
**Purpose**: Professional and ethical usage guidelines

**Contents**:
- Security testing ethics
- Authorization requirements
- Responsible disclosure
- Documentation standards
- Reporting guidelines

**When to Read**: Before conducting security assessments

### 5. Integration Guide ([integration-guide.md](integration-guide.md))

**Audience**: Advanced Users, Developers
**Purpose**: Integrating with other security tools

**Contents**:
- Metasploit integration
- Nmap integration
- Hydra/Medusa usage
- Custom script development
- API integrations

**When to Read**: When building automated workflows

### 6. API Reference ([api-reference.md](api-reference.md))

**Audience**: Developers, Automation Engineers
**Purpose**: Programmatic access and library usage

**Contents**:
- Python API documentation
- Function references
- Database schema
- Code examples
- Library integration

**When to Read**: When developing custom tools

### 7. Data Standards ([data-standards.md](data-standards.md))

**Audience**: Contributors, Data Analysts
**Purpose**: Understanding data format and standards

**Contents**:
- CSV structure
- JSON schema
- Naming conventions
- Standardization rules
- Quality guidelines

**When to Read**: When contributing data or analyzing dataset

### 8. Development Guide ([development-guide.md](development-guide.md))

**Audience**: Developers, Contributors
**Purpose**: Contributing code and features

**Contents**:
- Development setup
- Code style guidelines
- Testing procedures
- Pull request process
- Feature roadmap

**When to Read**: When contributing to the project

### 9. FAQ ([faq.md](faq.md))

**Audience**: Everyone
**Purpose**: Quick answers to common questions

**Contents**:
- Common questions
- Quick troubleshooting
- Usage tips
- Legal and ethical questions

**When to Read**: When you have a specific question

### 10. Troubleshooting ([troubleshooting.md](troubleshooting.md))

**Audience**: Everyone
**Purpose**: Solving common problems

**Contents**:
- Installation issues
- Runtime errors
- Database problems
- Network issues
- Platform-specific problems

**When to Read**: When encountering problems

## Additional Resources

### Project Files

| File | Description | Location |
|------|-------------|----------|
| `README.md` | Main project documentation | [/README.md](../README.md) |
| `CONTRIBUTING.md` | Contribution guidelines | [/CONTRIBUTING.md](../CONTRIBUTING.md) |
| `LICENSE` | Project license (MIT) | [/LICENSE](../LICENSE) |
| `requirements.txt` | Python dependencies | [/requirements.txt](../requirements.txt) |

### Data Files

| File | Description | Size | Format |
|------|-------------|------|--------|
| `DefaultCreds-Cheat-Sheet.csv` | Main credential database | ~100 KB | CSV |
| `DefaultCreds_db.json` | JSON database for CLI | ~265 KB | JSON |
| `DefaultCreds-Cheat-Sheet.ipynb` | Jupyter analysis notebook | ~5 KB | Jupyter |

### Code Files

| File | Description | Language |
|------|-------------|----------|
| `creds` | CLI search tool | Python 3 |

### SSH Keys

| Directory | Description | Count |
|-----------|-------------|-------|
| `ssh_keys/` | Default SSH keys | 10 products |

## Navigation Guide

### By User Type

#### Security Analyst / Pentester
1. Start: [Command Reference](command-reference.md)
2. Learn: [Usage Examples](usage-examples.md)
3. Follow: [Best Practices](best-practices.md)
4. Integrate: [Integration Guide](integration-guide.md)

#### Developer / Automation Engineer
1. Understand: [Project Analysis](../claude.md)
2. Reference: [API Reference](api-reference.md)
3. Build: [Development Guide](development-guide.md)
4. Integrate: [Integration Guide](integration-guide.md)

#### Researcher / Analyst
1. Analyze: [Project Analysis](../claude.md)
2. Standards: [Data Standards](data-standards.md)
3. Explore: [Usage Examples](usage-examples.md)

#### Contributor
1. Guidelines: [CONTRIBUTING.md](../CONTRIBUTING.md)
2. Standards: [Data Standards](data-standards.md)
3. Development: [Development Guide](development-guide.md)

### By Task

#### Installing the Tool
→ [Command Reference - Installation](command-reference.md#installation)

#### Searching for Credentials
→ [Command Reference - CLI Tool Usage](command-reference.md#cli-tool-usage)
→ [Usage Examples](usage-examples.md)

#### Integrating with Other Tools
→ [Integration Guide](integration-guide.md)
→ [Command Reference - Integration Examples](command-reference.md#integration-examples)

#### Contributing Data
→ [CONTRIBUTING.md](../CONTRIBUTING.md)
→ [Data Standards](data-standards.md)

#### Developing Custom Scripts
→ [API Reference](api-reference.md)
→ [Development Guide](development-guide.md)

#### Troubleshooting Issues
→ [Troubleshooting](troubleshooting.md)
→ [FAQ](faq.md)

## Installation Guide

Quick installation reference (see [Command Reference](command-reference.md) for details):

### Prerequisites
```bash
# Python 3.x required
python3 --version

# Pip required
pip --version
```

### Installation Steps

```bash
# 1. Clone repository
git clone https://github.com/ihebski/DefaultCreds-cheat-sheet.git
cd DefaultCreds-cheat-sheet

# 2. Install dependencies
pip install -r requirements.txt

# 3. Make executable (Linux/macOS)
chmod +x creds

# 4. Test installation
python3 creds search test
```

## Usage Quick Reference

### Basic Search
```bash
python3 creds search <product-name>
```

### Examples
```bash
# Search for Tomcat
python3 creds search tomcat

# Search for Cisco devices
python3 creds search cisco

# Search for Oracle databases
python3 creds search oracle
```

## Key Concepts

### Default Credentials
Factory-set usernames and passwords that come pre-configured on devices, applications, and systems. These are often:
- Documented in manuals
- Publicly known
- Rarely changed by users
- A major security vulnerability

### Use Cases
1. **Penetration Testing**: Identifying systems with unchanged defaults
2. **Security Audits**: Discovering vulnerable systems
3. **Red Team Operations**: Initial access vectors
4. **Blue Team Defense**: Identifying and remediating default credentials
5. **Security Research**: Understanding credential patterns

### Legal and Ethical Notice

**IMPORTANT**: This tool is for authorized security testing only.

- ✓ Use on systems you own
- ✓ Use with written permission
- ✓ Use for defensive security
- ✓ Use for education and research
- ✗ Do NOT use for unauthorized access
- ✗ Do NOT use for malicious purposes
- ✗ Do NOT violate applicable laws

## Documentation Standards

All documentation in this project follows these standards:

### Markdown Format
- GitHub-flavored Markdown
- Clear headings hierarchy
- Code blocks with syntax highlighting
- Tables for structured data
- Links for cross-references

### Structure
- Table of contents for long documents
- Clear section headings
- Examples for all features
- Troubleshooting sections

### Code Examples
- Tested and working
- Comments for clarity
- Best practices demonstrated
- Security warnings where appropriate

## Getting Help

### Documentation
1. Check this index for the right document
2. Read the relevant documentation
3. Check [FAQ](faq.md) and [Troubleshooting](troubleshooting.md)

### Community
1. GitHub Issues: https://github.com/ihebski/DefaultCreds-cheat-sheet/issues
2. Pull Requests: For contributions
3. Discussions: For questions and ideas

### External Resources
1. **Pass Station**: Advanced CLI tool - https://github.com/sec-it/pass-station
2. **OWASP Testing Guide**: WSTG-ATHN-02
3. **ChangeME**: Automated scanner - https://github.com/ztgrace/changeme
4. **RouterSploit**: Router exploitation - https://github.com/threat9/routersploit

## Version Information

- **Documentation Version**: 1.0
- **Last Updated**: 2025-11-16
- **Project Version**: 0.1 (Development)
- **Compatible Python**: 3.x
- **Dataset Entries**: 3,343+

## Document Status

| Document | Status | Last Updated |
|----------|--------|--------------|
| index.md | ✓ Complete | 2025-11-16 |
| command-reference.md | ✓ Complete | 2025-11-16 |
| usage-examples.md | ⚠ Pending | - |
| best-practices.md | ⚠ Pending | - |
| integration-guide.md | ⚠ Pending | - |
| api-reference.md | ⚠ Pending | - |
| data-standards.md | ⚠ Pending | - |
| development-guide.md | ⚠ Pending | - |
| faq.md | ⚠ Pending | - |
| troubleshooting.md | ⚠ Pending | - |

## Contributing to Documentation

Documentation contributions are welcome! See [Development Guide](development-guide.md) for:
- Documentation style guide
- How to add new documents
- Review process
- Building documentation

## License

This documentation is part of the DefaultCreds-cheat-sheet project and is licensed under the same terms. See [LICENSE](../LICENSE) for details.

---

**Documentation Maintained By**: Community Contributors
**Original Project By**: ihebski
**Project Repository**: https://github.com/ihebski/DefaultCreds-cheat-sheet

---

## Quick Links

- [← Back to Main README](../README.md)
- [Command Reference →](command-reference.md)
- [Usage Examples →](usage-examples.md)
- [GitHub Repository](https://github.com/ihebski/DefaultCreds-cheat-sheet)
- [Report Issues](https://github.com/ihebski/DefaultCreds-cheat-sheet/issues)
