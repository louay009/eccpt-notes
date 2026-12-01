# PowerShell Pipelining

> **Chaining Commands for Powerful Data Processing**

## 🎯 Overview

Pipelining is PowerShell's method of passing output from one cmdlet as input to another using the pipe operator (`|`). Unlike traditional shells that pass text, PowerShell passes rich **[[PowerShell Objects]]**, enabling powerful data manipulation and filtering.

## 🔧 Pipeline Fundamentals

### Basic Concept
- **Operator**: Pipe (`|`) symbol
- **Data Flow**: Output from left cmdlet becomes input to right cmdlet
- **Object-Based**: Passes complete objects, not just text
- **Chaining**: Multiple cmdlets can be chained together

### Simple Pipeline Example
```powershell
# Basic process enumeration with unique sorting
Get-Process | Sort-Object -Unique | Select-Object ProcessName
```

## 🔄 Core Pipeline Operations

### 1. **Sorting and Filtering**
```powershell
# Sort processes by name
Get-Process | Sort-Object Name

# Get unique process names
Get-Process | Sort-Object -Unique | Select-Object ProcessName

# Sort services by status (descending)
Get-Service "s*" | Sort-Object Status -Descending
```

### 2. **Property Selection**
```powershell
# Select specific properties
Get-Process chrome, firefox | Select-Object Name, Id, Path

# Select all properties
Get-WmiObject -Class Win32_OperatingSystem | Select-Object -Property *
```

### 3. **Formatting Output**
```powershell
# Format as table
Get-Service | Format-Table Name, Status -AutoSize

# Format as list
Get-Process chrome, firefox | Format-List Path, Id

# Format as list with all properties
Get-Process | Format-List *
```

## 🎯 Filtering with Where-Object

### Basic Filtering
```powershell
# Filter running services
Get-Service | Where-Object {$_.Status -eq "Running"}

# Filter files by extension
Get-ChildItem C:\Powershell\ | Where-Object {$_.Name -match "xls"}

# Filter processes by name pattern
Get-Process | Where-Object {$_.Name -like "*chrome*"}
```

### Advanced Filtering
```powershell
# Multiple conditions
Get-Service | Where-Object {$_.Status -eq "Running" -and $_.Name -like "W*"}

# Filter WMI objects
Get-WmiObject -Class Win32_Service | Where-Object {$_.State -eq "Running"}
```

## 🔁 Processing with ForEach-Object

### Basic Processing
```powershell
# Process each service name
Get-Service | ForEach-Object {$_.Name}

# Alternative syntax
Get-Service | % {$_.Name}

# Execute methods on each object
Get-Process -Name "notepad" | ForEach-Object {$_.Kill()}
```

### Complex Processing
```powershell
# Process files recursively
ls -r C:\users\user\Documents\ -File *.txt | % { 
    Select-String -Path $_ -Pattern "pass*" 
}
```

## 💾 Output Redirection

### File Operations
```powershell
# Redirect to file
Get-Process | Sort-Object -Unique | Select-Object ProcessName > uniq_procs.txt

# Export to CSV
Get-WmiObject -Class Win32_OperatingSystem | fl * | Export-Csv C:\host_info.csv

# Append to file
Get-Service | Out-File -Append services.txt
```

### Pipeline Variables
```powershell
# Use $_ for current pipeline object
Get-ChildItem *.txt | ForEach-Object {
    Write-Host "Processing file: $($_.Name)"
    Get-Content $_.FullName
}
```

## ⚡ Advanced Pipeline Techniques

### 1. **Complex System Enumeration**
```powershell
# Comprehensive process analysis
Get-Process | 
    Where-Object {$_.Name -notlike "System*"} |
    Sort-Object CPU -Descending |
    Select-Object Name, Id, CPU, Path |
    Format-Table -AutoSize
```

### 2. **Service Path Analysis**
```powershell
# Find services with questionable paths
Get-WmiObject -Class Win32_Service |
    Sort-Object -Unique PathName |
    Where-Object {$_.PathName -like "*temp*" -or $_.PathName -like "*users*"} |
    Format-List Name, PathName, State
```

### 3. **Network Port Enumeration**
```powershell
# Active network connections analysis
Get-NetTCPConnection |
    Where-Object {$_.State -eq "Listen"} |
    Sort-Object LocalPort |
    Select-Object LocalAddress, LocalPort, State |
    Format-Table -AutoSize
```

## 🛠️ Practical Examples

### Network Discovery Pipeline
```powershell
# Ping sweep with pipeline
1..254 | ForEach-Object {
    $ip = "192.168.1.$_"
    if (Test-Connection -ComputerName $ip -Count 1 -Quiet) {
        Write-Output "$ip is alive"
    }
}
```

### File Search Pipeline
```powershell
# Search for sensitive files
Get-ChildItem C:\ -Recurse -File -ErrorAction SilentlyContinue |
    Where-Object {$_.Name -like "*password*" -or $_.Name -like "*config*"} |
    Select-Object FullName, Length, LastWriteTime |
    Export-Csv sensitive_files.csv
```

### Registry Analysis Pipeline
```powershell
# Analyze registry startup programs
Get-ItemProperty "HKLM:\SOFTWARE\Microsoft\Windows\CurrentVersion\Run" |
    Get-Member -MemberType NoteProperty |
    Where-Object {$_.Name -ne "PSPath" -and $_.Name -ne "PSChildName"} |
    ForEach-Object {$_.Name}
```

## 🔍 Object Exploration in Pipelines

### Understanding Pipeline Data
```powershell
# Explore what objects are flowing through pipeline
Get-Process | Get-Member

# See object types
Get-Service | ForEach-Object {$_.GetType().FullName} | Select-Object -Unique

# Examine properties
Get-WmiObject -Class Win32_OperatingSystem | Format-List * | More
```

## 💡 Performance Considerations

### Efficient Pipelines
```powershell
# Efficient: Filter early
Get-Process | Where-Object {$_.Name -eq "chrome"} | Format-List

# Less efficient: Filter late
Get-Process | Format-List | Where-Object {$_.Name -eq "chrome"}
```

### Memory Management
```powershell
# For large datasets, process objects individually
Get-ChildItem C:\ -Recurse | ForEach-Object {
    # Process each file individually
    if ($_.Length -gt 1MB) {
        Write-Output $_.FullName
    }
}
```

## 🔗 Related Topics

- **[[PowerShell Objects]]** - Understanding object structure
- **[[PowerShell Cmdlets]]** - Core commands for pipelines

## 📚 Best Practices

1. **Filter early** in the pipeline for better performance
2. **Use meaningful variable names** with `$_`
3. **Format output last** in the pipeline chain
4. **Handle errors** with `-ErrorAction` parameters
5. **Use aliases** for interactive work, full names for scripts
6. **Test pipelines incrementally** by adding one stage at a time

## 🏷️ Tags

#powershell #pipelining #objects #filtering #processing #data-flow

---

**Previous**: [[PowerShell Cmdlets]]  
**Next**: [[PowerShell Objects]]
