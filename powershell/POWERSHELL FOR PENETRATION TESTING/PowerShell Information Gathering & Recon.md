
## Overview 📋

PowerShell is primarily a post-exploitation tool, but it can also be effectively used for Information Gathering and Reconnaissance during penetration testing. This is particularly valuable when:

- Working from client-supplied machines with limited toolsets
- Leveraging PowerShell's native availability on Windows systems
- Needing to perform reconnaissance with minimal detection

## Host Discovery & Port Scanning 🌐

### Basic One-Liner Port Scan

```powershell
$ports=(80,8080,443,22);$ip="1.1.1.1"; foreach ($port in $ports) {try{$socket=New-Object System.Net.Sockets.TcpClient($ip,$port);} catch{}; if ($socket -eq $null) {echo $ip":"$port" - Closed";}else{echo $ip":"$port" - Open"; $socket = $null;}}
```

**Limitations:** Only scans one IP address at a time - not suitable for entire network blocks.

## PowerSploit Framework 🛠️

### Invoke-PortScan

**Reference:** https://github.com/PowerShellMafia/PowerSploit

#### Host Discovery (Ping Scan)

```powershell
# Scan entire network range
PS C:\> Invoke-Portscan -Hosts "192.168.13.1/24" -PingOnly

# Use host file for targeted scanning
PS C:\> Invoke-Portscan -HostFile ips.txt -PingOnly

# Export results to CSV
PS C:\> Invoke-Portscan -HostFile ips.txt -PingOnly | Export-Csv C:\ping_scan.csv
```

#### Port Scanning

```powershell
# Scan specific port range on live hosts
PS C:\> Invoke-Portscan -HostFile live_hosts.txt -ports "53-81"

# Scan broader range with greppable output
PS C:\> Invoke-Portscan -HostFile live_hosts.txt -ports "1-81" -f -oG port_scan.gnmap
```

**Key Features:**

- Results show "True" for live hosts
- Open ports identified by "openPorts" value
- Supports Nmap-compatible .gnmap output format

### Get-HttpStatus 🌐

**Purpose:** Directory and file enumeration on web servers (similar to dirsearch, dirb)

**Reference:** https://powersploit.readthedocs.io/en/latest/Recon/Get-HttpStatus/

```powershell
# Basic directory enumeration
PS C:\> Get-HttpStatus -Target 192.168.13.62 -Path dictionary.txt -Port 80 | ? {$_.Status -match "ok"}
```

**Features:**

- Works with dictionary files
- Can be filtered using Where-Object alias (?)
- Returns list of accessible pages/directories

## Posh-SecMod Framework 🔧

**Reference:** https://github.com/darkoperator/Posh-SecMod

### Invoke-ARPScan

**Advantage:** Generates fewer alerts than traditional SYN or TCP scans

```powershell
# ARP scan of network segment
PS C:\> Invoke-ARPScan -CIDR 192.168.13.1/24
```

**Output Example:**

```
Address          MAC
-------          ---
192.168.13.172   00:0C:29:5B:D4:43
192.168.13.58    00:19:CA:53:2B:4C
192.168.13.59    14:F4:B4:3A:2F:6B
```

### DNS Reconnaissance

#### Invoke-ReverseDNSLookup

```powershell
# Reverse DNS lookup for entire subnet
PS C:\> Invoke-ReverseDnsLookup -CIDR 192.168.13.0/24
```

**Output Example:**

```
HostName                 AddressList              Aliases
--------                 -----------              -------
devbox.localdomain       {192.168.13.128}         {}
sales.localdomain        {192.168.13.130}         {}
Win10-lt20.localdomain   {192.168.13.48}          {}
Win7-lt17.localdomain    {192.168.13.49}          {}
```

#### Additional DNS Cmdlets

- **Resolve-HostRecord** - Host record resolution
- **Resolve-DNSRecord** - DNS record enumeration

### Exploring Posh-SecMod

```powershell
# List all available cmdlets in Posh-SecMod
PS C:\> Get-Command –Module Posh-SecMod
```

## Key Takeaways 🎯

1. **Stealth Advantage:** PowerShell-based reconnaissance can be less detectable than traditional tools
2. **Native Availability:** Leverages built-in Windows functionality
3. **Flexibility:** Can be used when traditional pen-testing tools aren't available
4. **Integration:** Results can be easily exported and processed with standard PowerShell cmdlets
5. **Framework Benefits:** Third-party frameworks like PowerSploit and Posh-SecMod extend capabilities significantly

## References 📚

- **PowerSploit:** https://github.com/PowerShellMafia/PowerSploit
- **Posh-SecMod:** https://github.com/darkoperator/Posh-SecMod
- **Get-HttpStatus Documentation:** https://powersploit.readthedocs.io/en/latest/Recon/Get-HttpStatus/
- **Invoke-Portscan.ps1:** https://github.com/PowerShellMafia/PowerSploit/blob/master/Recon/Invoke-Portscan.ps1

---

_Note: Always ensure proper authorization before conducting any reconnaissance activities during penetration testing engagements._