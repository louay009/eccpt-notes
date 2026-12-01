# PowerShell Modules

> **Extending PowerShell Functionality for Penetration Testing**

## 🎯 Overview

PowerShell modules are collections of related cmdlets, functions, variables, and other components packaged together for easy distribution and use. For penetration testers, modules provide powerful extensions to PowerShell's built-in capabilities.

## 📦 Module Fundamentals

### What are Modules?
- **Definition**: Collections of PowerShell functionalities grouped in single files
- **Extension**: Typically `.psm1` files (PowerShell Module)
- **Purpose**: Organize related cmdlets and functions
- **Distribution**: Easy sharing and installation of tools
- **Scope**: Loaded into current PowerShell session

### Module Components
1. **Module Manifest** (`.psd1`): Metadata and configuration
2. **Script Module** (`.psm1`): PowerShell functions and cmdlets
3. **Binary Module** (`.dll`): Compiled .NET assemblies
4. **Help Files**: Documentation and examples
5. **Additional Files**: Dependencies, scripts, etc.

## 🔧 Module Types

### 1. **Script Modules**
Most common for pentesting tools:
```powershell
# Example script module structure
# MyModule.psm1
function Get-SystemInfo {
    Get-WmiObject -Class Win32_OperatingSystem | Select-Object Caption, Version
}

function Invoke-PortScan {
    param($Target, $Ports)
    # Port scanning logic
}

Export-ModuleMember -Function Get-SystemInfo, Invoke-PortScan
```

### 2. **Binary Modules**
Compiled .NET assemblies:
- Higher performance
- More complex functionality
- Harder to analyze/modify

### 3. **Dynamic Modules**
Created at runtime:
```powershell
# Create dynamic module
$module = New-Module -Name "DynamicTools" -ScriptBlock {
    function Get-QuickInfo {
        hostname; whoami; ipconfig
    }
    Export-ModuleMember -Function Get-QuickInfo
}
```

### 4. **Manifest Modules**
Include metadata and dependencies:
```powershell
# Example module manifest
@{
    ModuleVersion = '1.0'
    GUID = 'uuid-here'
    Author = 'Pentester'
    Description = 'Penetration testing utilities'
    PowerShellVersion = '3.0'
    FunctionsToExport = @('Get-SystemInfo', 'Invoke-PortScan')
    CmdletsToExport = @()
    VariablesToExport = @()
    AliasesToExport = @()
}
```

## 🛠️ Module Management

### Finding Module Paths
```powershell
# Show module search paths
$Env:PSModulePath

# Common paths:
# - C:\Users\<user>\Documents\WindowsPowerShell\Modules
# - C:\Program Files\WindowsPowerShell\Modules
# - C:\Windows\System32\WindowsPowerShell\v1.0\Modules
```

### Discovering Available Modules
```powershell
# List all available modules
Get-Module -ListAvailable

# Find specific modules
Get-Module -ListAvailable *Security*

# Show module details
Get-Module PowerSploit -ListAvailable | Format-List
```

### Loading Modules
```powershell
# Import specific module
Import-Module PowerSploit

# Import from path
Import-Module C:\Tools\MyModule.psm1

# Import with force (reload)
Import-Module PowerSploit -Force

# Import specific functions only
Import-Module PowerSploit -Function Invoke-Mimikatz
```

### Managing Loaded Modules
```powershell
# List loaded modules
Get-Module

# Remove module from session
Remove-Module PowerSploit

# Get module commands
Get-Command -Module PowerSploit
```

## 🎯 Essential Penetration Testing Modules

### 1. **[[PowerSploit Module]]**
Premier offensive PowerShell framework:
```powershell
# Import PowerSploit
Import-Module PowerSploit

# Key modules:
# - Invoke-Mimikatz (credential extraction)
# - Get-System (privilege escalation)
# - Invoke-Shellcode (code execution)
# - Get-NetDomain (domain enumeration)
```

### 2. **[[Powershell Empire]]**
Post-exploitation framework:
```powershell
# Empire agent modules
# - situational_awareness/*
# - persistence/*
# - lateral_movement/*
# - credentials/*
```

### 3. **Nishang**
PowerShell for penetration testing:
```powershell
# Example Nishang functions
# - Get-Information (system enumeration)
# - Invoke-PowerShellTcp (reverse shell)
# - Copy-VSS (volume shadow copy)
```

### 4. **PowerView**
Domain enumeration (part of PowerSploit):
```powershell
# PowerView functions
Get-NetDomain
Get-NetUser -AdminCount
Get-NetComputer -Ping
Get-NetGroup "Domain Admins"
```

## 🔨 Creating Custom Modules

### Simple Script Module
```powershell
# Create PentestUtils.psm1
function Get-SystemInfo {
    [CmdletBinding()]
    param()
    
    $os = Get-WmiObject -Class Win32_OperatingSystem
    $computer = Get-WmiObject -Class Win32_ComputerSystem
    
    [PSCustomObject]@{
        ComputerName = $computer.Name
        OS = $os.Caption
        Version = $os.Version
        Architecture = $os.OSArchitecture
        Domain = $computer.Domain
        TotalMemory = [math]::Round($computer.TotalPhysicalMemory/1GB, 2)
    }
}

function Invoke-QuickPortScan {
    [CmdletBinding()]
    param(
        [Parameter(Mandatory=$true)]
        [string]$Target,
        
        [int[]]$Ports = @(21,22,23,25,53,80,110,135,139,143,443,445,993,995,1723,3306,3389,5432,5900,8080)
    )
    
    $results = @()
    foreach ($port in $Ports) {
        try {
            $socket = New-Object System.Net.Sockets.TcpClient($Target, $port)
            $results += [PSCustomObject]@{
                Host = $Target
                Port = $port
                Status = "Open"
            }
            $socket.Close()
        } catch {
            $results += [PSCustomObject]@{
                Host = $Target
                Port = $port
                Status = "Closed"
            }
        }
    }
    return $results
}

# Export functions
Export-ModuleMember -Function Get-SystemInfo, Invoke-QuickPortScan
```

### Module with Manifest
```powershell
# Create PentestUtils.psd1
@{
    RootModule = 'PentestUtils.psm1'
    ModuleVersion = '1.0.0'
    GUID = 'a1b2c3d4-e5f6-7890-abcd-ef1234567890'
    Author = 'Penetration Tester'
    CompanyName = 'Security Company'
    Copyright = '(c) 2025'
    Description = 'Utilities for penetration testing'
    PowerShellVersion = '3.0'
    FunctionsToExport = @('Get-SystemInfo', 'Invoke-QuickPortScan')
    CmdletsToExport = @()
    VariablesToExport = @()
    AliasesToExport = @()
    RequiredModules = @()
    FileList = @('PentestUtils.psm1', 'PentestUtils.psd1')
}
```

## ⚡ Advanced Module Techniques

### Module Auto-loading
```powershell
# Place module in auto-load path
$modulePath = "$env:USERPROFILE\Documents\WindowsPowerShell\Modules\PentestUtils"
New-Item -ItemType Directory -Path $modulePath -Force
Copy-Item PentestUtils.* $modulePath
```

### Conditional Function Export
```powershell
# In module file
if ($PSVersionTable.PSVersion.Major -ge 5) {
    function Advanced-Function {
        # Advanced functionality for PS 5+
    }
    Export-ModuleMember -Function Advanced-Function
}
```

### Module Initialization
```powershell
# Module initialization script
$MyInvocation.MyCommand.ScriptBlock.Module.OnRemove = {
    Write-Host "PentestUtils module removed from session"
}

# Run on import
Write-Host "PentestUtils module loaded successfully" -ForegroundColor Green
```

## 🔒 Security Considerations

### Module Signing
```powershell
# Sign module for trusted execution
Set-AuthenticodeSignature -FilePath ".\PentestUtils.psm1" -Certificate $cert

# Verify signature
Get-AuthenticodeSignature ".\PentestUtils.psm1"
```

### Execution Policy
```powershell
# Bypass execution policy for modules
Import-Module .\PentestUtils.psm1 -Force

# Set execution policy for modules
Set-ExecutionPolicy -ExecutionPolicy RemoteSigned -Scope CurrentUser
```

## 💡 Best Practices

### Module Development
1. **Use proper verb-noun naming** for functions
2. **Include parameter validation** and help
3. **Export only necessary functions**
4. **Include comprehensive error handling**
5. **Document functions with comment-based help**

### Module Usage
1. **Verify module source** before importing
2. **Use specific function imports** when possible
3. **Remove unused modules** to reduce memory footprint
4. **Keep modules updated** for latest features
5. **Test modules** in isolated environments first

## 🔗 Related Topics

- **[[PowerSploit Module]]** - Premier PowerShell exploitation framework
- **[[PowerShell Scripts]]** - Creating standalone PowerShell tools
- **[[PowerShell Functions]]** - Building reusable code blocks
- **[[PowerShell Cmdlets]]** - Understanding PowerShell commands
- **[[Import-Module]]** - Loading modules into sessions

## 🏷️ Tags

#powershell #modules #powersploit #extensions #pentesting #tools #import

---

**Previous**: [[PowerShell Loop Statements]]  
**Next**: [[PowerSploit Module]]
