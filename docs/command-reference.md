# Command Reference

Complete reference guide for using the DefaultCreds-cheat-sheet tools and resources.

## Table of Contents

1. [Prerequisites](#prerequisites)
2. [Installation](#installation)
3. [CLI Tool Usage](#cli-tool-usage)
4. [Advanced Usage](#advanced-usage)
5. [SSH Keys Usage](#ssh-keys-usage)
6. [Data Manipulation](#data-manipulation)
7. [Integration Examples](#integration-examples)
8. [Troubleshooting](#troubleshooting)

## Prerequisites

### System Requirements
- Python 3.x
- pip (Python package manager)
- Git (for cloning repository)
- Internet connection (for initial database download)

### Supported Platforms
- Linux (tested)
- macOS
- Windows (with Python installed)

## Installation

### Step 1: Clone the Repository

```bash
git clone https://github.com/ihebski/DefaultCreds-cheat-sheet.git
cd DefaultCreds-cheat-sheet
```

### Step 2: Install Dependencies

```bash
pip install -r requirements.txt
```

Or install manually:

```bash
pip install tinydb==4.3 requests prettytable fire pathlib
```

### Step 3: Make CLI Tool Executable (Linux/macOS)

```bash
chmod +x creds
```

## CLI Tool Usage

### Basic Search

The `creds` script provides a simple interface to search for default credentials.

#### Syntax

```bash
python3 creds search <keyword>
```

#### Example 1: Search for Tomcat Credentials

```bash
python3 creds search tomcat
```

**Output:**
```
+----------------------------------+------------+------------+
| Product                          |  username  |  password  |
+----------------------------------+------------+------------+
| apache tomcat (web)              |   tomcat   |   tomcat   |
| apache tomcat (web)              |   admin    |   admin    |
| apache tomcat (web)              |  ovwebusr  | OvW*busr1  |
| apache tomcat (web)              | j2deployer | j2deployer |
| apache tomcat (web)              |   cxsdk    |   kdsxc    |
| apache tomcat (web)              |   ADMIN    |   ADMIN    |
| apache tomcat (web)              |   xampp    |   xampp    |
| apache tomcat (web)              |   tomcat   |  s3cret    |
| apache tomcat (web)              |    QCC     | QLogic66   |
| apache tomcat (web)              |   admin    |   None     |
| apache tomcat (web)              |   admin    |  tomcat    |
| apache tomcat (web)              |   root     |   root     |
| apache tomcat (web)              |   role1    |   role1    |
| apache tomcat (web)              |   role     | changethis |
| apache tomcat (web)              |   tomcat   | changethis |
| apache tomcat (web)              |   admin    |  j5Brn9    |
| apache tomcat (web)              |   role1    |  tomcat    |
+----------------------------------+------------+------------+
```

#### Example 2: Search for Cisco Devices

```bash
python3 creds search cisco
```

**Use Case:** Finding default credentials for Cisco routers, switches, and other network devices.

#### Example 3: Search for Oracle Databases

```bash
python3 creds search oracle
```

**Use Case:** Testing Oracle database instances for default credentials during security assessments.

#### Example 4: Search for IoT Devices

```bash
python3 creds search camera
```

**Use Case:** Identifying default credentials for IP cameras and surveillance systems.

#### Example 5: Search for Web Interfaces

```bash
python3 creds search "web"
```

**Note:** Searches are case-insensitive and use substring matching.

### First Run Behavior

On first execution, the tool will:
1. Check if `DefaultCreds_db.json` exists
2. If missing, download the latest CSV from GitHub
3. Convert CSV to JSON database
4. Cache for future searches

**Example First Run:**

```bash
python3 creds search admin
```

**Output:**
```
[+] Download database...
+----------------------------------+------------+------------+
| Product                          |  username  |  password  |
+----------------------------------+------------+------------+
| ...search results...
+----------------------------------+------------+------------+
```

### Updating the Database

To get the latest credentials:

```bash
# Remove old database
rm DefaultCreds_db.json

# Run search to trigger download
python3 creds search test
```

## Advanced Usage

### Using as a Python Module

You can import the creds module into your own Python scripts:

```python
#!/usr/bin/env python3

import sys
sys.path.append('/path/to/DefaultCreds-cheat-sheet')

from tinydb import TinyDB, where
from tinydb.storages import JSONStorage
from tinydb.middlewares import CachingMiddleware

# Open database
db = TinyDB('DefaultCreds_db.json', storage=CachingMiddleware(JSONStorage))

# Search for credentials
results = db.search(where('product').search('tomcat'))

# Process results
for result in results:
    print(f"Product: {result['product']}")
    print(f"Username: {result['username']}")
    print(f"Password: {result['password']}")
    print("-" * 40)

db.close()
```

### Exporting Search Results

#### Export to CSV

```python
import csv
from tinydb import TinyDB, where
from tinydb.storages import JSONStorage
from tinydb.middlewares import CachingMiddleware

db = TinyDB('DefaultCreds_db.json', storage=CachingMiddleware(JSONStorage))
results = db.search(where('product').search('cisco'))

with open('cisco_creds.csv', 'w', newline='') as f:
    writer = csv.DictWriter(f, fieldnames=['product', 'username', 'password'])
    writer.writeheader()
    writer.writerows(results)

db.close()
print("Exported to cisco_creds.csv")
```

#### Export to JSON

```python
import json
from tinydb import TinyDB, where
from tinydb.storages import JSONStorage
from tinydb.middlewares import CachingMiddleware

db = TinyDB('DefaultCreds_db.json', storage=CachingMiddleware(JSONStorage))
results = db.search(where('product').search('oracle'))

with open('oracle_creds.json', 'w') as f:
    json.dump(results, f, indent=2)

db.close()
print("Exported to oracle_creds.json")
```

## SSH Keys Usage

The `ssh_keys/` directory contains default SSH private keys for various products.

### Listing Available SSH Keys

```bash
ls ssh_keys/*.json
```

**Output:**
```
ssh_keys/array-networks-vapv-vxag.json
ssh_keys/barracuda_load_balancer_vm.json
ssh_keys/ceragon-fibeair-cve-2015-0936.json
ssh_keys/exagrid-cve-2016-1561.json
ssh_keys/f5-bigip-cve-2012-1493.json
ssh_keys/loadbalancer.org-enterprise-va.json
ssh_keys/monroe-dasdec-cve-2013-0137.json
ssh_keys/quantum-dxi-v1000.json
ssh_keys/vagrant.json
```

### Viewing SSH Key Information

```bash
cat ssh_keys/vagrant.json
```

**Output:**
```json
{
    "username": "vagrant",
    "pub_key": "ssh-rsa AAAAB3NzaC1yc2EAAAABIwAAAQEA6NF8iallvQVp22WDkT..."
}
```

### Using SSH Keys

#### Example: Testing Vagrant SSH Key

```bash
# Extract the private key
cat ssh_keys/vagrant.key > /tmp/vagrant_key
chmod 600 /tmp/vagrant_key

# Attempt SSH connection (authorized testing only!)
ssh -i /tmp/vagrant_key vagrant@<target-ip>

# Clean up
rm /tmp/vagrant_key
```

#### Example: Testing F5 BigIP (CVE-2012-1493)

```bash
# Extract key
cp ssh_keys/f5-bigip-cve-2012-1493.key /tmp/f5_key
chmod 600 /tmp/f5_key

# Test connection
ssh -i /tmp/f5_key root@<f5-device-ip>
```

**Warning:** Only test on systems you own or have explicit permission to test.

## Data Manipulation

### Searching the CSV Directly

#### Using grep

```bash
# Search for specific vendor
grep -i "cisco" DefaultCreds-Cheat-Sheet.csv

# Search for blank passwords
grep "<blank>" DefaultCreds-Cheat-Sheet.csv

# Count entries for a vendor
grep -i "oracle" DefaultCreds-Cheat-Sheet.csv | wc -l
```

#### Using awk

```bash
# Extract only usernames for Apache
awk -F',' '/apache/ {print $2}' DefaultCreds-Cheat-Sheet.csv

# Find entries with blank usernames
awk -F',' '$2 == "<blank>"' DefaultCreds-Cheat-Sheet.csv

# Extract unique passwords
awk -F',' '{print $3}' DefaultCreds-Cheat-Sheet.csv | sort -u
```

### Using Pandas (Python)

```python
import pandas as pd

# Load dataset
df = pd.read_csv('DefaultCreds-Cheat-Sheet.csv')

# View first 10 entries
print(df.head(10))

# Search for specific vendor
tomcat = df[df['Product/Vendor'].str.contains('tomcat', case=False, na=False)]
print(tomcat)

# Get statistics
print(df.describe())

# Find most common passwords
print(df['Password'].value_counts().head(10))

# Find all web interfaces
web_interfaces = df[df['Product/Vendor'].str.contains('web', case=False, na=False)]
print(f"Total web interfaces: {len(web_interfaces)}")

# Export filtered results
tomcat.to_csv('tomcat_only.csv', index=False)
```

### Using Jupyter Notebook

The project includes a Jupyter notebook for analysis:

```bash
# Install Jupyter if not installed
pip install jupyter pandas

# Start Jupyter
jupyter notebook DefaultCreds-Cheat-Sheet.ipynb
```

**Notebook cells:**
```python
# Cell 1: Import
import pandas as pnd

# Cell 2: Load data
df = pnd.read_csv("DefaultCreds-Cheat-Sheet.csv", delimiter=",")

# Cell 3: View sample
df.head()

# Cell 4: Statistics
df.describe()
```

## Integration Examples

### Integration with Nmap

```bash
# Scan for web servers
nmap -p 80,443,8080,8443 -sV <target-network> -oG web_servers.txt

# Extract IPs with Tomcat
grep "Apache Tomcat" web_servers.txt | awk '{print $2}' > tomcat_servers.txt

# Test with credentials from database
python3 creds search tomcat
```

### Integration with Hydra

```bash
# Create user list and password list from search
python3 creds search tomcat

# Manual creation of lists
echo "tomcat" > users.txt
echo "admin" >> users.txt

echo "tomcat" > passwords.txt
echo "admin" >> passwords.txt

# Use with Hydra
hydra -L users.txt -P passwords.txt <target-ip> http-post-form "/manager/html:j_username=^USER^&j_password=^PASS^:F=Invalid"
```

### Integration with Metasploit

```ruby
# Create a Metasploit auxiliary module
use auxiliary/scanner/http/tomcat_mgr_login

# Set options from DefaultCreds data
set RHOSTS <target>
set USER_FILE /path/to/tomcat_users.txt
set PASS_FILE /path/to/tomcat_passes.txt

# Run scanner
run
```

### Integration with Custom Scripts

#### Bash Script Example

```bash
#!/bin/bash
# Test default credentials on a web interface

TARGET="$1"
PRODUCT="$2"

if [ -z "$TARGET" ] || [ -z "$PRODUCT" ]; then
    echo "Usage: $0 <target-ip> <product-name>"
    exit 1
fi

# Get credentials
python3 creds search "$PRODUCT" | grep -A 100 "username" | tail -n +4 | while read line; do
    USERNAME=$(echo "$line" | awk '{print $2}')
    PASSWORD=$(echo "$line" | awk '{print $4}')

    if [ "$USERNAME" != "username" ]; then
        echo "Testing: $USERNAME:$PASSWORD"
        # Add your authentication test here
        # curl -u "$USERNAME:$PASSWORD" "http://$TARGET/admin"
    fi
done
```

#### Python Script Example

```python
#!/usr/bin/env python3
import requests
from tinydb import TinyDB, where
from tinydb.storages import JSONStorage
from tinydb.middlewares import CachingMiddleware

def test_credentials(target, product_keyword):
    """Test default credentials on target"""

    # Load database
    db = TinyDB('DefaultCreds_db.json', storage=CachingMiddleware(JSONStorage))
    results = db.search(where('product').search(product_keyword.lower()))

    print(f"Testing {len(results)} credential combinations on {target}")

    for cred in results:
        username = cred['username'].replace('<blank>', '')
        password = cred['password'].replace('<blank>', '')

        print(f"Trying {cred['product']}: {username}/{password}")

        try:
            response = requests.post(
                f"http://{target}/login",
                data={'username': username, 'password': password},
                timeout=5
            )

            if response.status_code == 200 and 'dashboard' in response.text.lower():
                print(f"[+] SUCCESS: {username}/{password}")
                return True
        except Exception as e:
            print(f"[-] Error: {e}")

    db.close()
    return False

if __name__ == "__main__":
    import sys
    if len(sys.argv) != 3:
        print("Usage: python3 test_creds.py <target> <product>")
        sys.exit(1)

    test_credentials(sys.argv[1], sys.argv[2])
```

## Troubleshooting

### Issue: Database Not Downloading

**Symptoms:**
```
[+] Download database...
Error: Connection timeout
```

**Solutions:**
1. Check internet connection
2. Verify GitHub is accessible
3. Download manually:
   ```bash
   wget https://raw.githubusercontent.com/ihebski/DefaultCreds-cheat-sheet/main/DefaultCreds-Cheat-Sheet.csv
   ```
4. Check firewall/proxy settings

### Issue: Module Import Errors

**Symptoms:**
```
ModuleNotFoundError: No module named 'tinydb'
```

**Solutions:**
```bash
# Reinstall dependencies
pip install -r requirements.txt

# Or install individually
pip install tinydb requests prettytable fire
```

### Issue: Permission Denied

**Symptoms:**
```bash
./creds search tomcat
-bash: ./creds: Permission denied
```

**Solutions:**
```bash
# Make executable
chmod +x creds

# Or run with python
python3 creds search tomcat
```

### Issue: Empty Search Results

**Symptoms:**
```
+----------+----------+----------+
| Product  | username | password |
+----------+----------+----------+
+----------+----------+----------+
```

**Solutions:**
1. Check spelling of search term
2. Try partial matches: `search tom` instead of `search tomcat`
3. Verify database exists: `ls -la DefaultCreds_db.json`
4. Regenerate database: `rm DefaultCreds_db.json && python3 creds search test`

### Issue: Special Characters in Output

**Symptoms:**
Garbled characters or encoding issues in terminal output.

**Solutions:**
```bash
# Set UTF-8 encoding
export LC_ALL=en_US.UTF-8
export LANG=en_US.UTF-8

# Or pipe through iconv
python3 creds search test | iconv -f UTF-8 -t ASCII//TRANSLIT
```

## Best Practices

### Security Testing Workflow

1. **Obtain Authorization**
   - Get written permission for testing
   - Define scope of engagement
   - Understand legal boundaries

2. **Reconnaissance**
   - Identify products and versions
   - Document findings

3. **Search for Defaults**
   ```bash
   python3 creds search <product-name>
   ```

4. **Test Systematically**
   - Test each credential combination
   - Document successful authentications
   - Screenshot evidence

5. **Report Findings**
   - Document affected systems
   - Provide remediation steps
   - Assign risk ratings

### Data Management

1. **Keep Updated**
   ```bash
   # Weekly update
   rm DefaultCreds_db.json
   python3 creds search test
   ```

2. **Version Control**
   ```bash
   git pull origin main
   ```

3. **Backup Custom Additions**
   ```bash
   cp DefaultCreds-Cheat-Sheet.csv DefaultCreds-Cheat-Sheet.csv.backup
   ```

## Quick Reference Card

### Common Commands

| Command | Description |
|---------|-------------|
| `python3 creds search <keyword>` | Search for credentials |
| `rm DefaultCreds_db.json` | Force database update |
| `grep -i "<vendor>" DefaultCreds-Cheat-Sheet.csv` | Direct CSV search |
| `ls ssh_keys/` | List available SSH keys |
| `cat ssh_keys/<product>.json` | View SSH key info |

### Common Search Terms

| Search Term | Use Case |
|-------------|----------|
| `cisco` | Network devices |
| `oracle` | Databases |
| `tomcat` | Web servers |
| `admin` | Generic admin accounts |
| `web` | Web interfaces |
| `ssh` | SSH-enabled devices |
| `camera` | IP cameras |
| `router` | Routers |
| `switch` | Network switches |

---

**Last Updated**: 2025-11-16
**Version**: 1.0
**Maintainer**: Claude Code Analysis
