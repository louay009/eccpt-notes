# PowerShell Loop Statements

> **Automation and Iteration Techniques for Penetration Testing**

## 🎯 Overview

Loop statements are fundamental programming constructs that repeatedly execute code based on specific conditions. In PowerShell, loops are essential for automation, data processing, and creating custom penetration testing tools.

## 🔄 Loop Fundamentals

### What are Loops?
- **Definition**: Programming constructs that iterate statements based on conditions
- **Purpose**: Repeat code execution until conditions are met
- **Components**: Loop statement + Loop body
- **Termination**: Continue until condition returns `False` or no additional data

### Loop Structure
```powershell
# Basic loop structure
foreach ($item in $collection) {
    # Loop body - code to execute for each item
}
```

## 🛠️ PowerShell Loop Types

### 1. **ForEach Loop**
Most commonly used for processing collections:

```powershell
# Basic foreach syntax
foreach ($variable in $collection) {
    # Process each item
}

# Service enumeration example
$services = Get-Service
foreach ($service in $services) {
    $service.Name
}
```

### 2. **For Loop**
Traditional counting loop:

```powershell
# Basic for syntax
for ($i = 1; $i -le 10; $i++) {
    Write-Host "Iteration: $i"
}

# Network scanning example
for ($i = 1; $i -le 254; $i++) {
    $ip = "192.168.1.$i"
    Test-Connection -ComputerName $ip -Count 1 -Quiet
}
```

### 3. **While Loop**
Continue while condition is true:

```powershell
# Basic while syntax
$counter = 1
while ($counter -le 5) {
    Write-Host "Count: $counter"
    $counter++
}

# Process monitoring example
while ((Get-Process -Name "notepad" -ErrorAction SilentlyContinue) -eq $null) {
    Write-Host "Waiting for notepad to start..."
    Start-Sleep 1
}
```

### 4. **Do-While Loop**
Execute at least once, then continue while condition is true:

```powershell
# Basic do-while syntax
$input = ""
do {
    $input = Read-Host "Enter 'quit' to exit"
    Write-Host "You entered: $input"
} while ($input -ne "quit")
```

### 5. **Do-Until Loop**
Execute until condition becomes true:

```powershell
# Basic do-until syntax
$attempts = 0
do {
    $attempts++
    Write-Host "Attempt: $attempts"
    # Try some operation
} until ($attempts -ge 3)
```

## ⚡ Advanced Loop Techniques

### ForEach-Object Cmdlet
Pipeline-based iteration:

```powershell
# Pipeline foreach
Get-Process | ForEach-Object {
    Write-Host "Process: $($_.Name) - PID: $($_.Id)"
}

# Alias versions
Get-Process | % { $_.Name }
Get-Service | foreach { $_.DisplayName }
```

### Where-Object with Loops
Filtering within loops:

```powershell
# Combined filtering and processing
Get-ChildItem C:\Windows\System32\*.exe | ForEach-Object {
    if ($_.Length -gt 1MB) {
        Write-Host "Large file: $($_.Name) - $($_.Length) bytes"
    }
}
```

## 🔧 Practical Loop Examples

### 1. **TCP Port Scanner**
```powershell
# Simple port scanner using foreach
$ports = @(21, 22, 23, 53, 80, 135, 139, 443, 445, 993, 995)
$target = "192.168.1.100"

foreach ($port in $ports) {
    try {
        $socket = New-Object System.Net.Sockets.TcpClient($target, $port)
        Write-Host "$target`:$port - OPEN" -ForegroundColor Green
        $socket.Close()
    } catch {
        Write-Host "$target`:$port - CLOSED" -ForegroundColor Red
    }
}
```

### 2. **Network Discovery**
```powershell
# Ping sweep using for loop
$network = "192.168.1"
$activeHosts = @()

for ($i = 1; $i -le 254; $i++) {
    $ip = "$network.$i"
    if (Test-Connection -ComputerName $ip -Count 1 -Quiet) {
        Write-Host "$ip is alive" -ForegroundColor Green
        $activeHosts += $ip
    }
}

Write-Host "Found $($activeHosts.Count) active hosts"
```

### 3. **File Search and Processing**
```powershell
# Search for sensitive files
$searchPaths = @("C:\Users", "C:\temp", "C:\inetpub")
$sensitiveFiles = @()

foreach ($path in $searchPaths) {
    if (Test-Path $path) {
        Get-ChildItem $path -Recurse -File -ErrorAction SilentlyContinue | ForEach-Object {
            if ($_.Name -match "(password|config|key|secret)") {
                $sensitiveFiles += $_.FullName
                Write-Host "Found: $($_.FullName)"
            }
        }
    }
}
```

### 4. **Service Enumeration and Analysis**
```powershell
# Analyze services for privilege escalation
$vulnerableServices = @()

Get-WmiObject -Class Win32_Service | ForEach-Object {
    $service = $_
    
    # Check if service path is writable
    if ($service.PathName -match '^"?([^"]*)"?') {
        $exePath = $matches[1]
        $directory = Split-Path $exePath -Parent
        
        if (Test-Path $directory) {
            try {
                # Test write access
                $testFile = Join-Path $directory "test.tmp"
                [System.IO.File]::WriteAllText($testFile, "test")
                Remove-Item $testFile -Force
                
                $vulnerableServices += [PSCustomObject]@{
                    Name = $service.Name
                    Path = $exePath
                    State = $service.State
                    StartMode = $service.StartMode
                }
                
                Write-Host "Potentially vulnerable service: $($service.Name)" -ForegroundColor Yellow
            } catch {
                # Access denied - not writable
            }
        }
    }
}
```

## 🎯 Loop Control Statements

### Break Statement
Exit loop immediately:

```powershell
# Break example
for ($i = 1; $i -le 10; $i++) {
    if ($i -eq 5) {
        break  # Exit loop when i equals 5
    }
    Write-Host $i
}
```

### Continue Statement
Skip current iteration:

```powershell
# Continue example
foreach ($number in 1..10) {
    if ($number % 2 -eq 0) {
        continue  # Skip even numbers
    }
    Write-Host "Odd number: $number"
}
```

## 🔍 Loop Performance Considerations

### Efficient Looping
```powershell
# Efficient: Pre-filter data
$runningServices = Get-Service | Where-Object {$_.Status -eq "Running"}
foreach ($service in $runningServices) {
    # Process only running services
}

# Less efficient: Filter inside loop
foreach ($service in Get-Service) {
    if ($service.Status -eq "Running") {
        # Process service
    }
}
```

### Memory Management
```powershell
# For large datasets, process items individually
Get-ChildItem C:\ -Recurse -File | ForEach-Object {
    # Process each file without storing entire collection in memory
    if ($_.Length -gt 100MB) {
        Write-Host "Large file: $($_.FullName)"
    }
}
```

## 💡 Advanced Patterns

### Nested Loops
```powershell
# Network and port scanning combination
$networks = @("192.168.1", "10.0.0")
$ports = @(80, 443, 445)

foreach ($network in $networks) {
    foreach ($host in 1..10) {
        $ip = "$network.$host"
        if (Test-Connection -ComputerName $ip -Count 1 -Quiet) {
            foreach ($port in $ports) {
                # Test port connectivity
                try {
                    $socket = New-Object System.Net.Sockets.TcpClient($ip, $port)
                    Write-Host "$ip`:$port - OPEN"
                    $socket.Close()
                } catch {
                    # Port closed
                }
            }
        }
    }
}
```

### Parallel Processing
```powershell
# Using ForEach-Object -Parallel (PowerShell 7+)
1..254 | ForEach-Object -Parallel {
    $ip = "192.168.1.$_"
    if (Test-Connection -ComputerName $ip -Count 1 -Quiet) {
        Write-Host "$ip is alive"
    }
} -ThrottleLimit 50
```

## 🔗 Related Topics

- **[[PowerShell Objects]]** - Working with object collections
- **[[PowerShell Pipelining]]** - ForEach-Object cmdlet
- **[[PowerShell Scripts]]** - Creating reusable loop-based tools
- **[[PowerShell Functions]]** - Encapsulating loop logic

## 📚 Best Practices

1. **Choose appropriate loop type** for the task
2. **Pre-filter data** before looping when possible
3. **Use break and continue** for flow control
4. **Handle errors** within loops with try/catch
5. **Consider memory usage** with large datasets
6. **Use meaningful variable names** in loops
7. **Add progress indicators** for long-running loops

## 🏷️ Tags

#powershell #loops #iteration #automation #foreach #while #for

---

**Previous**: [[PowerShell Objects]]  
**Next**: [[PowerShell Modules]]
