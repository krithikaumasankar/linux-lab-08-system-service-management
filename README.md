# 🐧 Linux System Service Management
Linux Administration Laboratory — Experiment 08

A practical Linux command-line exercise focused on inspecting system services, controlling their execution, and monitoring service availability using the `systemctl` utility.

## 🔎 Experiment Overview

This experiment demonstrates how Linux services can be managed through systemd, the service manager used by many modern Linux distributions.

| Area | Activities |
|---|---|
| 🔍 Service Monitoring | Checking the current status of system services |
| ⚙️ Service Control | Starting, stopping, and restarting services |
| 🌐 Network Services | Managing NetworkManager and networking |
| 🔐 System Services | Inspecting SSH and DNS resolver services |

The commands provide basic experience in controlling background services and understanding their operational status.

## 🎯 Aim

To learn how to monitor and control Linux system services using the `systemctl` command and understand the basic operations involved in service administration.

## 🧩 Service Management Flow

```text
    Select Service
          |
          v
    Check Status
          |
          v
    Perform Operation
          |
     +----+----+
     |    |    |
   Start Stop Restart
     |    |    |
     +----+----+
          |
          v
    Verify Status
```

---

## ⚙️ Part A — Inspecting System Services

### 1. Check NetworkManager Status

**Command**
```bash
sudo systemctl status NetworkManager
```

**Alternative Command**

On systems using the traditional networking service:

```bash
sudo systemctl status networking
```

**Purpose**

Displays the current operational status of the network service.

**Information Available**

- Whether the service is active or inactive.
- Whether the service is enabled at boot.
- Process ID (PID), when applicable.
- Recent service-related log messages.

---

## 🔧 Part B — Controlling Services

### 2. Start a Service

**Command**
```bash
sudo systemctl start apache2
```

**Purpose**

Starts the Apache web server service.

### 3. Stop a Running Service

**Command**
```bash
sudo systemctl stop apache2
```

**Purpose**

Stops the Apache web server service.

### 4. Restart a Service

**Command**
```bash
sudo systemctl restart apache2
```

**Purpose**

Stops and starts the Apache service again.

### 5. Verify Apache Service Status

**Command**
```bash
sudo systemctl status apache2
```

**Purpose**

Checks whether the Apache service is running after the operation.

**Key Concept**

The `systemctl status` command helps verify whether a service is active, inactive, or has encountered an error.

---

## 🌐 Part C — Managing Individual Services

### 6. Restart the Nginx Service

**Command**
```bash
sudo systemctl restart nginx
```

**Verify Service Status**
```bash
sudo systemctl status nginx
```

**Purpose**

Restarts the Nginx web server and checks its current status.

### 7. Inspect the SSH Service

**Command**
```bash
sudo systemctl status ssh
```

**Alternative Command**

On some Linux distributions, the service is identified as `sshd`.

```bash
sudo systemctl status sshd
```

**Purpose**

Displays the current status of the SSH service, which supports secure remote login and communication.

### 8. Restart the DNS Resolver Service

**Commands**
```bash
sudo systemctl restart systemd-resolved
sudo systemctl status systemd-resolved
```

**Purpose**

Restarts the systemd DNS resolver and verifies its operational status.

The DNS resolver helps translate domain names into IP addresses.

---

## 🧰 systemctl Command Reference

| Command | Function |
|---|---|
| `systemctl start <service>` | Starts the specified service |
| `systemctl stop <service>` | Stops the specified service |
| `systemctl restart <service>` | Restarts the service |
| `systemctl status <service>` | Displays service information |
| `systemctl enable <service>` | Configures a service to start automatically at boot |
| `systemctl disable <service>` | Prevents automatic service startup at boot |

## 📊 Experiment at a Glance

| Category | Commands Practiced | Main Skill |
|---|---|---|
| Network Monitoring | `status NetworkManager` | Network service inspection |
| Service Startup | `start apache2` | Service activation |
| Service Shutdown | `stop apache2` | Service termination |
| Service Restart | `restart apache2` | Service recovery |
| Web Server Management | `restart nginx` | Web service administration |
| Remote Access | `status ssh` / `status sshd` | SSH service monitoring |
| DNS Management | `restart systemd-resolved` | DNS resolver administration |

## 🔄 Service Operation Sequence

```text
       SYSTEM SERVICE
             |
             v
      systemctl status
             |
             v
      Check Current State
             |
             v
       Choose Operation
             |
       +-----+------+
       |     |      |
     start  stop  restart
       |     |      |
       +-----+------+
             |
             v
       Check Status
             |
             v
      SERVICE VERIFIED
```

This sequence illustrates how administrators can inspect a service, perform the required operation, and verify its resulting state.

## 🧠 Concepts Practiced

- Linux system services
- systemd service manager
- Service status monitoring
- Starting and stopping services
- Restarting background services
- Network service administration
- Web server management
- SSH service monitoring
- DNS resolver management
- Automatic service startup configuration

## 💻 Laboratory Environment

| Component | Used For |
|---|---|
| Linux OS | Laboratory environment |
| Bash Shell | Executing commands |
| systemd | Managing system services |
| systemctl | Service administration |
| Apache2 | Web server service |
| Nginx | Web server service |
| SSH | Remote access service |
| systemd-resolved | DNS resolution |

## 🎓 Learning Outcomes

After completing this experiment, I gained practical experience in:

- Checking the operational status of Linux services.
- Understanding the role of the systemctl utility.
- Starting and stopping background services.
- Restarting services when required.
- Monitoring NetworkManager and networking services.
- Managing Apache and Nginx web server services.
- Inspecting SSH service availability.
- Restarting and verifying the DNS resolver service.
- Understanding service startup configuration using enable and disable.

## 🛠️ Practical Applications

System service management is useful in:

- Linux system administration
- Web server administration
- Network management
- Server maintenance
- Cloud infrastructure
- DevOps operations
- Remote server management
- System troubleshooting

## 📝 Quick Revision

```text
systemctl status       → Check service status
systemctl start        → Start a service
systemctl stop         → Stop a service
systemctl restart      → Restart a service
systemctl enable       → Enable startup at boot
systemctl disable      → Disable startup at boot
```

## ⚠️ Important Note

The availability and names of services may differ depending on the Linux distribution and installed packages.

For example:

- Apache generally uses `apache2` on Ubuntu/Debian and `httpd` on some other distributions.
- SSH may use `ssh` or `sshd`.
- NetworkManager and systemd-resolved must be installed and configured to use the corresponding service commands.

Service management commands require appropriate administrative privileges. Restarting network or other essential services may temporarily interrupt system connectivity.

## ✅ Result

Successfully practiced Linux system service management using the `systemctl` command, including checking service status, starting, stopping, and restarting services such as Apache, Nginx, SSH, NetworkManager, and the DNS resolver.

The experiment provided practical knowledge of systemd-based service administration and monitoring.

## 🌟 Skills Gained

⚙️ Service Administration  
🔍 Service Monitoring  
🌐 Network Service Management  
🖥️ Web Server Administration  
🔐 SSH Service Management  
📡 DNS Resolver Management  
🐧 Linux System Administration

---

### 👩‍💻 Academic Information

**Course:** Linux Administration & Shell Programming Laboratory  
**Experiment:** 08 — Control the Status of Services Using System Service Commands  
**Program:** B.E. Computer Science and Engineering  
**Institution:** Mepco Schlenk Engineering College

*Monitor services. Control operations. Maintain system availability.*
