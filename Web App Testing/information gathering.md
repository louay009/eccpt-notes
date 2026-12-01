# Enumeration Methodology - HTB Notes

## Table of Contents

1. [Methodology Overview](#methodology-overview)
2. [Why a Methodology Matters](#why-a-methodology-matters)
3. [The 6-Layer Model](#the-6-layer-model)
4. [Three Enumeration Levels](#three-enumeration-levels)
5. [Layer 1: Internet Presence](#layer-1-internet-presence)
6. [Layer 2: Gateway](#layer-2-gateway)
7. [Layer 3: Accessible Services](#layer-3-accessible-services)
8. [Layer 4: Processes](#layer-4-processes)
9. [Layer 5: Privileges](#layer-5-privileges)
10. [Layer 6: OS Setup](#layer-6-os-setup)
11. [Practical Application](#practical-application)
12. [Key Principles](#key-principles)

---

## Methodology Overview

### What is a Methodology?

**Methodology** = A systematic approach to obtaining knowledge within a specific objective

**NOT a step-by-step guide**  
**IS a framework** for systematic procedures

### Purpose of Enumeration Methodology

- Provides **standardized approach**
- Helps **maintain bearings** during complex processes
- Prevents **overlooking critical aspects**
- Allows **flexibility** and adaptation
- Creates **reproducible** process

### Dynamic vs Static

**Penetration Testing is Dynamic**:

- Every target is different
- Requires adaptation
- Unpredictable challenges
- Changing environments

**Methodology is Static**:

- Consistent framework
- Reliable structure
- Repeatable process
- With room for flexibility

---

## Why a Methodology Matters

### Problems Without Methodology

❌ **Experience-based approach only**:

- Inconsistent results
- Missing critical information
- No systematic coverage
- Hard to reproduce
- Difficult to teach/learn

❌ **Following personal habits**:

- May skip important areas
- Relies on memory
- Not standardized
- Gaps in coverage

### Benefits of Methodology

✅ **Systematic coverage** ✅ **Consistent approach** ✅ **Prevents oversight** ✅ **Structured documentation** ✅ **Teachable and repeatable** ✅ **Adapts to different environments**

### The Labyrinth Analogy

**Think of penetration testing as a labyrinth**:

- Multiple paths exist
- Some are dead ends
- Looking for "gaps" (vulnerabilities)
- Need systematic approach
- Can't try every wall randomly

**Squares = Gaps/Vulnerabilities**

**Key Insight**: Not all gaps lead inside - need methodology to identify the right ones efficiently

### Time Constraints Reality

**Important Truth**:

- All pentests are time-limited
- Cannot find 100% of vulnerabilities
- Even after weeks of testing
- Someone studying for months knows more
- **There is nearly always a way in**

**Example**: SolarWinds attack - long-term study vs short assessment

---

## The 6-Layer Model
![[enum-method33.png]]

### Layer Structure

Each layer represents a **boundary** or **obstacle** to pass through:

```
Layer 6: OS Setup
Layer 5: Privileges
Layer 4: Processes
Layer 3: Accessible Services
Layer 2: Gateway
Layer 1: Internet Presence
```

### Conceptual View

**Think of layers as walls**:

1. Look around to find entrance
2. Find gaps to fit through
3. Climb over obstacles
4. Move strategically (don't brute force)

**Goal**: Pass through each layer efficiently to reach the target

---

## Three Enumeration Levels

### Level Categories

|Level|Focus|Scope|
|---|---|---|
|**Infrastructure-based**|External network presence|Internet-facing infrastructure|
|**Host-based**|Individual systems|Specific hosts and services|
|**OS-based**|Operating system internals|System configuration and setup|
![[pentest-labyrinth.png]]
### Relationship to Layers

**Infrastructure-based Enumeration**:

- Layer 1: Internet Presence
- Layer 2: Gateway

**Host-based Enumeration**:

- Layer 3: Accessible Services
- Layer 4: Processes

**OS-based Enumeration**:

- Layer 5: Privileges
- Layer 6: OS Setup

### Note on Internal Networks

**Layers 1 & 2 primarily for external pentests**

For **internal infrastructure** (e.g., Active Directory):

- Start at Layer 3 (Accessible Services)
- Layers 1 & 2 less applicable
- Different approach needed

---

## Layer 1: Internet Presence

### Purpose

**Identify all possible target systems and interfaces** that can be tested.

### Focus Areas

Finding the company's footprint on the internet:

- What exists online?
- What can be reached?
- What infrastructure is exposed?
- What is the attack surface?

### Information Categories

|Category|Description|Examples|
|---|---|---|
|**Domains**|Primary domains owned|example.com, company.net|
|**Subdomains**|Subdomains and branches|mail.example.com, dev.example.com|
|**vHosts**|Virtual hosts|Multiple sites on same IP|
|**ASN**|Autonomous System Numbers|Network ownership|
|**Netblocks**|IP address ranges|192.168.1.0/24|
|**IP Addresses**|Individual IPs|Specific targets|
|**Cloud Instances**|Cloud-hosted resources|AWS, Azure, GCP|
|**Security Measures**|External protections|WAF, CDN, DDoS protection|

### Enumeration Techniques

#### Domain Discovery

```bash
# WHOIS lookup
whois example.com

# DNS enumeration
dig example.com
nslookup example.com

# Subdomain enumeration
gobuster dns -d example.com -w wordlist.txt
amass enum -d example.com
```

#### IP Range Discovery

```bash
# ASN lookup
whois -h whois.radb.net -- '-i origin AS15169' | grep route

# Netblock enumeration
nmap -sL 192.168.1.0/24
```

#### Certificate Transparency

```bash
# Search certificate logs
https://crt.sh/?q=example.com
```

### Key Questions to Answer

- What domains does the company own?
- What subdomains exist?
- What IP ranges are assigned?
- What cloud services are used?
- What external security measures are in place?

### Tools for Layer 1

- **WHOIS**: Domain registration info
- **dig/nslookup**: DNS queries
- **Amass**: Comprehensive subdomain enumeration
- **Shodan**: Search engine for internet-connected devices
- **Censys**: Internet-wide scanning data
- **crt.sh**: Certificate transparency logs
- **theHarvester**: OSINT gathering

### Scope Considerations

**If scope allows additional hosts**:

- Layer 1 becomes critical
- Extensive enumeration needed
- Discover unknown assets

**If scope is fixed targets only**:

- Still important for context
- Understanding infrastructure
- Finding related systems

---

## Layer 2: Gateway

### Purpose

**Understand the interface, protections, and network location** of reachable targets.

### Focus Areas

- How is the target protected?
- What security measures exist?
- Where is it in the network?
- What do we need to watch out for?

### Information Categories

|Category|Description|Purpose|
|---|---|---|
|**Firewalls**|Packet filtering systems|Block unauthorized access|
|**DMZ**|Demilitarized Zone|Isolated network segment|
|**IPS/IDS**|Intrusion Prevention/Detection|Monitor and block attacks|
|**EDR**|Endpoint Detection & Response|Host-based security|
|**Proxies**|Intermediary systems|Filter and monitor traffic|
|**NAC**|Network Access Control|Authenticate devices|
|**Network Segmentation**|Network isolation|Contain breaches|
|**VPN**|Virtual Private Network|Encrypted remote access|
|**Cloudflare**|CDN/WAF service|DDoS protection, caching|

### Detection Techniques

#### Firewall Detection

```bash
# ACK scan
sudo nmap <target> -sA

# Port state analysis
sudo nmap <target> -p- --reason
```

#### WAF Detection

```bash
# WAF fingerprinting
wafw00f http://target.com

# Header analysis
curl -I http://target.com
```

#### IDS/IPS Detection

```bash
# Aggressive scan to trigger
sudo nmap <target> -T5 -p-

# Watch for blocks/filtering
```

### Key Questions to Answer

- What firewalls protect the target?
- Is there a DMZ architecture?
- Are IDS/IPS systems active?
- What proxies filter traffic?
- How is the network segmented?
- What VPN access exists?

### Security Measures Impact

**Understanding protections helps**:

- Choose appropriate evasion techniques
- Avoid detection and blocking
- Plan attack strategy
- Manage scan aggressiveness

---

## Layer 3: Accessible Services

### Purpose

**Understand the reason and functionality** of target systems and services.

### Focus Areas

- What services are running?
- Why were they installed?
- What functionality do they provide?
- How do they work?
- How can we interact with them?

### Information Categories

|Category|Description|Examples|
|---|---|---|
|**Service Type**|Type of service|HTTP, FTP, SSH, SMB|
|**Functionality**|What service does|File sharing, web hosting|
|**Configuration**|How it's configured|Settings, parameters|
|**Port**|Network port|80, 443, 21, 22|
|**Version**|Software version|Apache 2.4.29, OpenSSH 7.2|
|**Interface**|How to interact|GUI, CLI, API|

### Enumeration Process

#### Service Discovery

```bash
# Port scan
nmap -sV -sC -p- <target>

# Service fingerprinting
nmap -A <target>

# Banner grabbing
nc <target> <port>
```

#### Service-Specific Enumeration

**HTTP/HTTPS**:

```bash
# Web enumeration
gobuster dir -u http://target
nikto -h http://target
whatweb http://target
```

**FTP**:

```bash
# Anonymous access
ftp <target>
# login: anonymous

# FTP enumeration
nmap --script ftp-* <target> -p 21
```

**SMB**:

```bash
# Share enumeration
smbclient -L //<target>

# Enum4linux
enum4linux <target>
```

**SSH**:

```bash
# SSH enumeration
nmap --script ssh-* <target> -p 22
```

### Key Questions to Answer

- What services are accessible?
- What versions are running?
- What is each service's purpose?
- How is each service configured?
- What functionality can we exploit?
- What credentials are needed?

### This Layer is Core Module Content

**Note**: This layer is the **primary focus** of most enumeration modules.

Most detailed work happens here:

- Service identification
- Version detection
- Vulnerability assessment
- Exploitation preparation

---

## Layer 4: Processes

### Purpose

**Understand the factors and dependencies** between processes, sources, and destinations.

### Focus Areas

- What processes are running?
- What data is being processed?
- What tasks are executing?
- Where is data coming from?
- Where is data going?

### Information Categories

|Category|Description|Details|
|---|---|---|
|**PID**|Process ID|Unique process identifier|
|**Processed Data**|Data being handled|Files, network data, user input|
|**Tasks**|Process functions|Specific operations|
|**Source**|Origin of data|User, network, file|
|**Destination**|Target of data|Database, file, network|

### Enumeration Techniques

#### Process Listing (Linux)

```bash
# List processes
ps aux

# Process tree
pstree -p

# Detailed process info
ps -ef

# Running services
systemctl list-units --type=service --state=running
```

#### Process Listing (Windows)

```cmd
# Task list
tasklist /v

# Services
sc query

# Process details
wmic process list full
```

#### Network Connections

```bash
# Linux
netstat -tulpn
ss -tulpn

# Windows
netstat -ano
```

### Understanding Dependencies

**Key relationships**:

- Process → Service (what runs what)
- Process → User (who runs what)
- Process → Port (what listens where)
- Process → File (what accesses what)
- Process → Network (what connects where)

### Key Questions to Answer

- What processes are running?
- What services spawn which processes?
- What user runs each process?
- What files does process access?
- What network connections exist?
- What are the data flows?

### Security Implications

**Process analysis reveals**:

- Running services and versions
- Potential vulnerabilities
- User context (privileges)
- Network communication
- File access patterns
- Exploitation opportunities

---

## Layer 5: Privileges

### Purpose

**Identify permissions, privileges, and potential misconfigurations** that can be exploited.

### Focus Areas

- What permissions exist?
- Who has what privileges?
- What can each user do?
- What restrictions apply?
- What is misconfigured?

### Information Categories

|Category|Description|Examples|
|---|---|---|
|**Groups**|User groups|admin, developers, users|
|**Users**|Individual accounts|root, administrator, service accounts|
|**Permissions**|Access rights|read, write, execute|
|**Restrictions**|Limitations|sudo restrictions, ACLs|
|**Environment**|System context|PATH, environment variables|

### Enumeration Techniques

#### Linux Privileges

```bash
# Current user
whoami
id
groups

# Sudo privileges
sudo -l

# SUID binaries
find / -perm -4000 -type f 2>/dev/null

# Capabilities
getcap -r / 2>/dev/null
```

#### Windows Privileges

```cmd
# Current user
whoami
whoami /priv
whoami /groups

# Local users
net user
net localgroup administrators

# Token privileges
whoami /all
```

#### File Permissions

```bash
# Linux
ls -la

# World-writable files
find / -perm -222 -type f 2>/dev/null

# Windows
icacls <file>
```

### Common Misconfigurations

**Linux**:

- Weak sudo configuration
- Excessive SUID permissions
- World-writable files
- Weak file permissions

**Windows**:

- SeImpersonatePrivilege
- Weak service permissions
- Insecure file ACLs
- Misconfigured registry

**Active Directory**:

- Multiple admin responsibilities
- Excessive group memberships
- Service account misuse
- Delegation issues

### Key Questions to Answer

- What privileges does current user have?
- What groups exist and who's in them?
- What SUID/SGID binaries exist?
- What Windows token privileges are enabled?
- What files/folders are writable?
- What services can be modified?

### Why This Layer is Critical

**Administrators often overlook**:

- Service account privileges
- Group membership implications
- Inherited permissions
- Nested group memberships
- Default configurations

**Especially common in**:

- Active Directory environments
- Multi-admin environments
- Complex infrastructure
- Rapid deployment scenarios

---

## Layer 6: OS Setup

### Purpose

**Understand how systems are managed** and identify sensitive internal information.

### Focus Areas

- How is the OS configured?
- What is the patch level?
- What security measures exist?
- What sensitive files are accessible?
- What administrative practices are used?

### Information Categories

|Category|Description|Examples|
|---|---|---|
|**OS Type**|Operating system|Ubuntu 20.04, Windows Server 2019|
|**Patch Level**|Update status|Kernel version, Windows updates|
|**Network Config**|Network settings|IP, DNS, routing, interfaces|
|**OS Environment**|System environment|Variables, paths, settings|
|**Configuration Files**|System configs|/etc/passwd, web.config|
|**Sensitive Private Files**|Credentials, keys|SSH keys, passwords, tokens|

### Enumeration Techniques

#### System Information (Linux)

```bash
# OS version
cat /etc/os-release
uname -a

# Kernel version
uname -r

# Installed packages
dpkg -l
rpm -qa

# Patch level
apt list --installed
yum list installed
```

#### System Information (Windows)

```cmd
# System info
systeminfo

# OS version
ver

# Installed updates
wmic qfe list

# Installed software
wmic product get name,version
```

#### Network Configuration

```bash
# Linux
ip a
ip route
cat /etc/resolv.conf
cat /etc/hosts

# Windows
ipconfig /all
route print
```

#### Configuration Files (Linux)

```bash
# User accounts
cat /etc/passwd
cat /etc/shadow

# System configs
ls -la /etc/

# Application configs
find /etc/ -name "*.conf"
```

#### Configuration Files (Windows)

```cmd
# System configs
dir C:\Windows\System32\config\

# IIS configs
type C:\inetpub\wwwroot\web.config

# Application configs
dir /s /b C:\*.config
```

#### Sensitive Files

```bash
# SSH keys (Linux)
cat ~/.ssh/id_rsa
cat /root/.ssh/id_rsa

# History files
cat ~/.bash_history
cat ~/.mysql_history

# Credentials in files
grep -r "password" /home/
find / -name "*password*" 2>/dev/null
```

### Key Questions to Answer

- What OS and version is running?
- Is the system patched?
- How is networking configured?
- What configuration files exist?
- What sensitive files are accessible?
- What do configs reveal about security?
- What admin practices can we observe?

### Insights from OS Setup

**Reveals**:

- **Administrative skill level** - Patch management, hardening
- **Security posture** - Configurations, defaults
- **Company practices** - Standards, policies
- **Sensitive information** - Credentials, internal details
- **Infrastructure design** - Network layout, services

### Security Assessment Value

**This layer shows**:

- How well systems are maintained
- Internal security practices
- Potential privilege escalation vectors
- Sensitive data exposure
- Administrative capabilities

---

## Practical Application

### Complete Enumeration Workflow

```
┌─────────────────────────────────────────┐
│   LAYER 1: INTERNET PRESENCE            │
│   • Identify domains, IPs, infrastructure│
└─────────────┬───────────────────────────┘
              │
              ▼
┌─────────────────────────────────────────┐
│   LAYER 2: GATEWAY                      │
│   • Identify security measures           │
└─────────────┬───────────────────────────┘
              │
              ▼
┌─────────────────────────────────────────┐
│   LAYER 3: ACCESSIBLE SERVICES          │
│   • Enumerate services and versions      │
└─────────────┬───────────────────────────┘
              │
              ▼
┌─────────────────────────────────────────┐
│   LAYER 4: PROCESSES                    │
│   • Identify running processes           │
└─────────────┬───────────────────────────┘
              │
              ▼
┌─────────────────────────────────────────┐
│   LAYER 5: PRIVILEGES                   │
│   • Enumerate permissions and groups     │
└─────────────┬───────────────────────────┘
              │
              ▼
┌─────────────────────────────────────────┐
│   LAYER 6: OS SETUP                     │
│   • System configuration analysis        │
└─────────────────────────────────────────┘
```

### External Black Box Pentest Example

**Scenario**: External black box penetration test

#### Layer 1: Internet Presence

```bash
# Domain enumeration
whois target.com
amass enum -d target.com
subfinder -d target.com

# IP discovery
nmap -sL target.com
shodan search hostname:target.com
```

**Output**: Domains, subdomains, IP ranges, cloud instances

#### Layer 2: Gateway

```bash
# Firewall detection
sudo nmap target.com -sA

# WAF detection
wafw00f http://target.com

# Security measure identification
curl -I http://target.com
```

**Output**: Firewalls, WAF, CDN, protection mechanisms

#### Layer 3: Accessible Services

```bash
# Service scan
nmap -sV -sC -p- target.com

# Web enumeration
gobuster dir -u http://target.com

# Service-specific enum
nmap --script vuln target.com
```

**Output**: Services, versions, configurations, vulnerabilities

#### Layer 4: Processes (After gaining access)

```bash
# Process enumeration
ps aux
netstat -tulpn

# Service analysis
systemctl status
```

**Output**: Running processes, network connections, dependencies

#### Layer 5: Privileges

```bash
# Privilege check
sudo -l
find / -perm -4000 2>/dev/null

# User enumeration
id
groups
```

**Output**: Permissions, SUID binaries, group memberships

#### Layer 6: OS Setup

```bash
# System info
uname -a
cat /etc/os-release

# Config files
cat /etc/passwd
ls -la /etc/

# Sensitive files
find / -name "*password*" 2>/dev/null
```

**Output**: OS version, configurations, sensitive data

---

## Key Principles

### 1. Methodology vs Cheat Sheet

**Methodology**:

- Systematic framework
- Approach and structure
- "What to look for"
- Strategic thinking

**Cheat Sheet**:

- Specific commands
- Tool usage
- "How to find it"
- Tactical execution

**Relationship**: Methodology guides strategy, cheat sheet provides tactics

### 2. Dynamic Execution, Static Framework

**Static (Methodology)**:

- 6 layers always apply
- Consistent approach
- Repeatable structure

**Dynamic (Execution)**:

- Different tools for different scenarios
- Adapted techniques
- Environment-specific approaches

### 3. Not All Gaps Lead Inside

**Remember**:

- Many vulnerabilities exist
- Not all are exploitable
- Time is limited
- Prioritize effectively
- Systematic approach prevents wasted effort

### 4. Flexibility Within Structure

**Framework allows**:

- Adaptation to environment
- Tool substitution
- Technique variation
- Creative problem-solving

**While maintaining**:

- Systematic coverage
- Consistent approach
- Complete enumeration

### 5. Documentation is Essential

**At each layer, document**:

- What you found
- What you tested
- What worked
- What didn't work
- Next steps

---

## Comparison: Methodology vs Ad-hoc Approach

|Aspect|Methodology|Ad-hoc Approach|
|---|---|---|
|**Coverage**|Systematic, complete|Random, gaps likely|
|**Reproducibility**|High|Low|
|**Documentation**|Structured|Inconsistent|
|**Training**|Teachable|Personal experience|
|**Efficiency**|Optimized|Hit-or-miss|
|**Quality**|Consistent|Variable|

---

## Key Takeaways

✅ **Methodology provides structure** - Systematic approach prevents oversight  
✅ **6 layers cover complete attack surface** - From internet presence to OS setup  
✅ **Flexible framework** - Adapts to different environments  
✅ **Not a step-by-step guide** - Framework for systematic procedures  
✅ **Tools are dynamic** - Methodology is static  
✅ **Time is limited** - Can't find everything, need efficiency  
✅ **Not all vulnerabilities exploitable** - Need systematic prioritization  
✅ **Documentation essential** - Track progress through layers  
✅ **Experience + Methodology** - Combination is most effective  
✅ **Labyrinth analogy** - Finding the right path through obstacles

---

## Additional Resources

### HTB Academy Modules

- **Network Enumeration with Nmap** - Layer 3 techniques
- **Footprinting** - Comprehensive enumeration guide
- **Active Directory Enumeration** - Internal infrastructure focus

### External Resources

- **PTES Technical Guidelines** - Industry standard methodology
- **OSSTMM** - Open Source Security Testing Methodology Manual

---

_These notes cover the essential enumeration methodology framework for penetration testing certifications (OSCP, PNPT, eCPPT, etc.)_