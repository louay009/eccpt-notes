
## Overview

**PowerShell Empire** (also known as Empire) is a pure PowerShell exploitation and post-exploitation framework built on cryptologically secure communications and flexible architecture.

### Key Features

- Runs PowerShell agents without needing PowerShell.exe
- Rapidly deployable post-exploitation modules (keyloggers, mimikatz, etc.)
- Adaptable communications to evade network detection
- Usability-focused framework

## Empire vs Metasploit Framework

### Metasploit Framework

- **Scope**: Complete penetration testing lifecycle
- **Phases**: Information gathering, port scanning, enumeration, vulnerability scanning, exploitation, post-exploitation, privilege escalation, persistence
- **Platforms**: Windows, Linux, macOS, Unix, BSD, web applications (PHP, JSP, ASP)
- **Use Case**: General-purpose exploitation framework

### PowerShell Empire

- **Scope**: Specialized exploitation and post-exploitation
- **Focus**: Primarily Windows targets (though not limited to)
- **Functionality**: No built-in information gathering, enumeration, or vulnerability scanning
- **Use Case**: Advanced framework for Red Teams and command & control
- **Specialization**: Advanced post-exploitation techniques for Windows

## Architecture Components

### Server

- Backend of the PowerShell Empire framework
- Manages listeners and agent callbacks
- Handles compilation plugins
- Runs RESTful API on port 1337
- Command: `sudo powershell-empire server`

### Client

- Interface to interact with Empire framework
- Similar to MSF console
- Command: `sudo powershell-empire client`

### Starkiller

- **Purpose**: Graphical user interface frontend for PowerShell Empire
- **Technology**: Electron application written in Vue.js
- **Connection**: Connects to Empire's RESTful API
- **Default Credentials**:
    - Username: `empireadmin`
    - Password: `password123`

## Installation (Kali Linux)

```bash
# Update repositories
sudo apt update

# Install Empire and Starkiller
sudo apt install powershell-empire starkiller
```

## Key Concepts

### Listeners

- Listen for connections from target systems
- Similar to Metasploit multi/handler
- **Types**: HTTP, HTTPS, HTTP hop, etc.
- **Recommendation**: Use HTTP or HTTP hop listener

### Stagers

- Pieces of code executed on target operating system
- Contains attacker's IP address/listener information
- Uses reverse connection methodology
- **Delivery Methods**:
    - Social engineering campaigns
    - Document macros
    - Executable injection
    - Various attack vectors

### Agents

- Compromised target systems
- Systems where stagers have been executed
- Provide remote access capability
- Can have multiple simultaneous agents

## Practical Workflow

### 1. Start Empire Server

```bash
sudo powershell-empire server
```

### 2. Start Empire Client (Optional)

```bash
sudo powershell-empire client
```

### 3. Launch Starkiller

- Access via GUI application
- Connect to localhost:1337
- Login with default credentials

### 4. Create Listener

- **Type**: HTTP (recommended)
- **Host**: Attacker's IP address
- **Port**: Custom port (e.g., 1335)
- **Configuration**: Default delay, jitter, profile settings

### 5. Generate Stager

- **Target**: Windows C# exe (for Windows targets)
- **Listener**: Select created HTTP listener
- **Language**: C#
- **Framework**: .NET 4.0
- **Output**: Executable file (e.g., stager.exe)

### 6. Deliver Stager

- Transfer to target system
- **Example Method**: Simple HTTP server

```bash
python3 -m http.server
```

### 7. Execute Stager

- Run on target system
- **Privileged Access**: Right-click → "Run as administrator"
- **Standard Access**: Normal execution

## Post-Exploitation Capabilities

### Agent Interaction

- **File Browser**: Graphical file system navigation
- **Command Execution**: Shell commands via GUI or CLI
- **File Operations**: Upload/download files
- **System Information**: Detailed target system data

### Modules (398+ available)

- **Categories**: Persistence, lateral movement, credential harvesting
- **Examples**:
    - Persistence modules
    - WMI lateral movement
    - Mimikatz integration
- **MITRE ATT&CK**: Mapped to attack framework techniques

### Advanced Features

- **Encryption**: Secure communications between agents and server
- **Obfuscation**: Code obfuscation capabilities
- **Multi-Platform**: Windows (primary), Linux, macOS support
- **Reporting**: Built-in logging and reporting functionality
- **Credential Management**: Store and manage harvested credentials

## Important Considerations

### Use Cases

- **Primary Users**: Red Teams, advanced penetration testers
- **Engagement Type**: Long-term assessments
- **Focus**: Persistent access and advanced post-exploitation

### Limitations

- Not real-time feedback (unlike Meterpreter)
- Commands may take time to execute and return results
- Requires understanding of PowerShell and Windows internals

### Best Practices

- Rename agents for better organization
- Use appropriate stager types for target environment
- Consider obfuscation for AV evasion
- Document all activities for reporting
