# 🎯 Script Templates for Quick Development

## Template 1: Network Scanner Foundation

```powershell
<#
.SYNOPSIS
    Quick Network Scanner - Foundation Template
.DESCRIPTION
    Template for building your network scanning capabilities
.NOTES
    Based on PowerSploit Invoke-PortScan concepts
    Add your implementation below each TODO comment
#>

param(
    [Parameter(Mandatory=$true)]
    [string]$Network,  # e.g., "192.168.1.0/24"
    
    [Parameter()]
    [string]$Ports = "21,22,23,25,53,80,110,443,993,995,1723,3389,5985,5986",
    
    [Parameter()]
    [string]$OutputFile = "scan_results.csv"
)

function Invoke-PingSweep {
    param([string]$NetworkRange)
    
    # TODO: Implement ping sweep functionality
    # Hint: Use Test-Connection or .NET classes
    # Goal: Return array of live hosts
}

function Invoke-PortScan {
    param(
        [string[]]$Hosts,
        [string[]]$PortList
    )
    
    # TODO: Implement port scanning
    # Hint: Use System.Net.Sockets.TcpClient
    # Goal: Return hosts with open ports
}

function Get-ServiceBanner {
    param(
        [string]$Host,
        [int]$Port
    )
    
    # TODO: Implement banner grabbing
    # Hint: Connect to service and read response
    # Goal: Identify service versions
}

# Main execution logic
Write-Host "Starting network scan of $Network" -ForegroundColor Green

# TODO: Parse network range and generate IP list
# TODO: Perform ping sweep
# TODO: Scan ports on live hosts
# TODO: Grab service banners
# TODO: Export results to CSV

Write-Host "Scan complete. Results saved to $OutputFile" -ForegroundColor Green
```

## Template 2: Reverse Shell Foundation

```powershell
<#
.SYNOPSIS
    Obfuscated Reverse Shell - Foundation Template
.DESCRIPTION
    Template for building obfuscated reverse shells
.NOTES
    Based on techniques from PowerShell Obfuscation module
#>

param(
    [Parameter(Mandatory=$true)]
    [string]$AttackerIP,
    
    [Parameter(Mandatory=$true)]
    [int]$AttackerPort
)

function Invoke-ReverseShell {
    param(
        [string]$IP,
        [int]$Port
    )
    
    # TODO: Implement basic TCP reverse shell
    # Based on your obfuscation notes - the original shell before obfuscation
    # Hint: Use System.Net.Sockets.TCPClient
}

function Invoke-ObfuscatedShell {
    param(
        [string]$IP,
        [int]$Port
    )
    
    # TODO: Implement obfuscated version
    # Apply string obfuscation, variable name randomization
    # Use base64 encoding, character substitution
}

function Test-Connection {
    param(
        [string]$IP,
        [int]$Port
    )
    
    # TODO: Test if target is reachable
    # Implement connection testing before shell
}

# Main execution
if (Test-Connection -IP $AttackerIP -Port $AttackerPort) {
    Write-Host "Target reachable, starting shell..." -ForegroundColor Green
    Invoke-ObfuscatedShell -IP $AttackerIP -Port $AttackerPort
} else {
    Write-Host "Target not reachable" -ForegroundColor Red
}
```

## Template 3: Information Harvester Foundation

```powershell
<#
.SYNOPSIS
    System Information Harvester - Foundation Template
.DESCRIPTION
    Template for comprehensive information gathering
.NOTES
    Based on Nishang Get-Information concepts
#>

param(
    [Parameter()]
    [string]$OutputPath = ".\system_info.html"
)

function Get-SystemInformation {
    # TODO: Implement system info collection
    # Hint: Use Get-ComputerInfo, Get-WmiObject
    
    $SystemInfo = @{}
    
    # TODO: Collect:
    # - OS Version and Build
    # - Hardware specifications
    # - System uptime
    # - TimeZone and locale
    
    return $SystemInfo
}

function Get-UserInformation {
    # TODO: Implement user enumeration
    # Hint: Use Get-LocalUser, Get-LocalGroup
    
    $UserInfo = @{}
    
    # TODO: Collect:
    # - Current user details
    # - Local users and groups
    # - Domain information (if applicable)
    # - User privileges
    
    return $UserInfo
}

function Get-NetworkInformation {
    # TODO: Implement network enumeration
    # Hint: Use Get-NetAdapter, Get-NetRoute
    
    $NetworkInfo = @{}
    
    # TODO: Collect:
    # - Network adapters and configuration
    # - Routing table
    # - ARP table
    # - Network shares
    # - Firewall status
    
    return $NetworkInfo
}

function Get-SecurityInformation {
    # TODO: Implement security enumeration
    
    $SecurityInfo = @{}
    
    # TODO: Collect:
    # - Antivirus status
    # - Windows Defender configuration
    # - UAC settings
    # - Audit policies
    # - Installed security software
    
    return $SecurityInfo
}

function Get-SoftwareInformation {
    # TODO: Implement software enumeration
    # Hint: Use Get-WmiObject Win32_Product
    
    $SoftwareInfo = @{}
    
    # TODO: Collect:
    # - Installed programs
    # - Windows features
    # - Running services
    # - Startup programs
    # - Scheduled tasks
    
    return $SoftwareInfo
}

function Export-HTMLReport {
    param(
        [hashtable]$Data,
        [string]$OutputFile
    )
    
    # TODO: Generate professional HTML report
    # Create styled HTML with all collected information
    # Include timestamp, system overview, detailed sections
}

# Main execution
Write-Host "Starting information gathering..." -ForegroundColor Green

$AllInfo = @{
    'System' = Get-SystemInformation
    'Users' = Get-UserInformation  
    'Network' = Get-NetworkInformation
    'Security' = Get-SecurityInformation
    'Software' = Get-SoftwareInformation
}

Export-HTMLReport -Data $AllInfo -OutputFile $OutputPath
Write-Host "Information gathering complete. Report saved to $OutputPath" -ForegroundColor Green
```

---

## 🚀 Implementation Tips

### For Network Scanner:
1. Start with a simple ping sweep using `Test-Connection`
2. Add TCP port scanning using `System.Net.Sockets.TcpClient`
3. Implement threading for faster scanning
4. Add error handling and timeouts

### For Reverse Shell:
1. Begin with the original shell from your obfuscation notes
2. Test it works before adding obfuscation
3. Apply obfuscation techniques one at a time
4. Test each obfuscated variant against Windows Defender

### For Information Harvester:
1. Start with basic system information using built-in cmdlets
2. Add more detailed WMI queries
3. Format output nicely (consider HTML or JSON)
4. Add stealth features to avoid detection

---

## 📋 Development Checklist

For each script:
- [ ] Basic functionality works
- [ ] Error handling implemented
- [ ] Help documentation added
- [ ] Output formatting completed
- [ ] Testing performed
- [ ] Obfuscation applied (where applicable)
- [ ] AV evasion tested

---

**Use these templates as starting points and build upon them with your own implementations!**
