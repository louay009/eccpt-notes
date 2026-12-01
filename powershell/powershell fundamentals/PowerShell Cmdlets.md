# PowerShell Cmdlets

> **Essential PowerShell Commands for Penetration Testing**

## 🎯 Overview

Cmdlets (command-lets) are the foundation of PowerShell functionality. They are native commands derived from .NET Framework classes, following a consistent **Verb-Noun** naming convention that makes them intuitive to use.

## 🏗️ Cmdlet Fundamentals

### Structure and Design
- **Format**: Verb-Noun (e.g., `Get-Process`, `Set-Location`)
- **Origin**: Derived from .NET Framework **[[Cmdlet Base Class]]**
- **Function**: Lightweight scripts performing single functions
- **Output**: Return **[[PowerShell Objects]]** (not just text)
- **Parameters**: Each cmdlet has specific parameters discoverable via **[[Get-Help]]**

### Key Characteristics
- **Consistent**: Follow standard naming conventions
- **Discoverable**: Use `Get-Command` to find cmdlets
- **Self-documenting**: Built-in help system
- **Chainable**: Support **[[PowerShell Pipelining]]**

## 🔍 Essential Enumeration Cmdlets

### [[Get-Process]] - Process Enumeration
```powershell
# Basic process listing
Get-Process

# Detailed process information
Get-Process | Format-List *

# Specific processes with path information
Get-Process chrome, firefox | Format-List Path, Id

# Unique process names only
Get-Process | Sort-Object -Unique | Select-Object ProcessName
```

### [[Get-ChildItem]] - File System Navigation
```powershell
# List directory contents (alias: ls, dir, gci)
Get-ChildItem
ls
dir

# Recursive listing
Get-ChildItem -Recurse

# Filter by file type
Get-ChildItem *.txt

# Find files matching pattern
Get-ChildItem C:\Powershell\ | Where-Object {$_.Name -match "xls"}
```

### [[Get-Service]] - Service Enumeration
```powershell
# List all services
Get-Service

# Services starting with 's' sorted by status
Get-Service "s*" | Sort-Object Status -Descending

# Running services only
Get-Service | Where-Object {$_.Status -eq "Running"}
```

### [[Get-WmiObject]] - System Information
```powershell
# Operating system information
Get-WmiObject -Class Win32_OperatingSystem | Select-Object -Property *

# Alternative with Format-List
Get-WmiObject -Class Win32_OperatingSystem | fl *

# Service information with executable paths
Get-WmiObject -Class Win32_Service | Format-List *

# Unique service executable paths
Get-WmiObject -Class Win32_Service | Sort-Object -Unique PathName | fl PathName
```

## 📄 File and Content Operations

### [[Get-Content]] - File Reading
```powershell
# Read file contents
Get-Content C:\Users\user\Documents\passwords.txt

# Read with variable
$file = "users.txt"
Get-Content $file
```

### [[Select-String]] - Pattern Matching
```powershell
# Search for patterns in files
Select-String -Path C:\users\user\Documents\*.txt -Pattern "pass*"

# Alias version (sls)
ls -r C:\users\user\Documents\ -File *.txt | % { sls -Pattern "pass*" }
```

### [[Export-Csv]] - Data Export
```powershell
# Export results to CSV
Get-WmiObject -Class Win32_OperatingSystem | fl * | Export-Csv C:\host_info.csv
```

## 🌐 Network and System Cmdlets

### Network Information
```powershell
# Network connections
Get-NetTCPConnection | Where-Object {$_.State -eq "Listen"}

# IP configuration
Get-NetIPConfiguration

# Network adapters
Get-NetAdapter
```

### Registry Operations
```powershell
# Navigate to registry hive
cd HKLM:\

# List registry keys
cd .\SOFTWARE\Microsoft\Windows\CurrentVersion\
ls
```

## 🔧 Discovery and Help Cmdlets

### [[Get-Command]] - Command Discovery
```powershell
# List all commands
Get-Command

# Find firewall-related commands
Get-Command -Name "*Firewall*"

# Commands from specific module
Get-Command -Module PowerSploit
```

### [[Get-Help]] - Documentation
```powershell
# Basic help
Get-Help Get-Process

# Full help with examples
Get-Help Get-Process -Full

# Examples only
Get-Help Get-Process -Examples

# Online help
Get-Help Get-Process -Online
```

### [[Get-Member]] - Object Exploration
```powershell
# Explore object properties and methods
Get-Process | Get-Member

# Show only methods
Get-Process | Get-Member -MemberType Method

# Show only properties
Get-Process | Get-Member -MemberType Property
```

## 🔄 Cmdlet Aliases

Many cmdlets have shorter aliases for convenience:

| Cmdlet | Aliases | Purpose |
|--------|---------|---------|
| `Get-ChildItem` | `ls`, `dir`, `gci` | List directory contents |
| `Select-Object` | `select` | Select object properties |
| `Format-List` | `fl` | Format output as list |
| `Where-Object` | `where`, `?` | Filter objects |
| `ForEach-Object` | `foreach`, `%` | Process each object |

### Finding Aliases
```powershell
# Find aliases for a cmdlet
Get-Alias -Definition Get-ChildItem

# Result: dir, gci, ls
```

## ⚡ Advanced Cmdlet Usage

### Pipelining Commands
```powershell
# Chain multiple cmdlets
Get-Process | Sort-Object -Unique | Select-Object ProcessName | Out-File procs.txt

# Complex filtering and formatting
Get-Service | Where-Object {$_.Status -eq "Running"} | Format-Table Name, Status -AutoSize
```

### Parameter Usage
```powershell
# Using parameters effectively
Get-Process -Name "chrome" | Stop-Process -Force

# Multiple parameter values
Get-Process chrome, firefox, notepad
```

## 💡 Practical Examples

### System Enumeration Script
```powershell
# Quick system information gathering
$os = Get-WmiObject -Class Win32_OperatingSystem
$computer = Get-WmiObject -Class Win32_ComputerSystem
$processes = Get-Process | Select-Object Name, Id, Path

Write-Host "OS: $($os.Caption)"
Write-Host "Computer: $($computer.Name)"
Write-Host "Processes: $($processes.Count)"
```

### Service Vulnerability Check
```powershell
# Find services with interesting paths
Get-WmiObject -Class Win32_Service | 
    Where-Object {$_.PathName -like "*temp*" -or $_.PathName -like "*users*"} |
    Select-Object Name, PathName, State
```

## 🔗 Related Topics

- **[[PowerShell Pipelining]]** - Chaining cmdlets together
- **[[PowerShell Objects]]** - Understanding cmdlet output
- **[[PowerShell Aliases]]** - Shortcut commands
- **[[Get-Help]]** - Detailed help system
- **[[Get-Member]]** - Object exploration

## 🏷️ Tags

#powershell #cmdlets #commands #enumeration #discovery #system-info

---

**Previous**: [[PowerShell CLI Usage]]  
**Next**: [[PowerShell Pipelining]]
