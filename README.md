# Python_Devops_Projects
Absolutely! Let's build your Python for DevOps / DevSecOps practical learning environment directly on your AWS EC2 instance.

# 🐍 Python DevOps & DevSecOps Projects

<p align="center">
  <b>Learn Python Through Real-World DevOps and DevSecOps Automation</b>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Python-3.x-blue?logo=python" />
  <img src="https://img.shields.io/badge/Domain-DevOps-orange" />
  <img src="https://img.shields.io/badge/Domain-DevSecOps-red" />
  <img src="https://img.shields.io/badge/Platform-Linux-green?logo=linux" />
  <img src="https://img.shields.io/badge/Cloud-AWS%20EC2-orange?logo=amazonaws" />
  <img src="https://img.shields.io/badge/Repository-Learning%20Projects-blue?logo=github" />
</p>

---

## 📌 1. About This Repository

Welcome to the **Python DevOps & DevSecOps Projects** repository!

This repository is created to learn Python programming through practical, real-world DevOps and DevSecOps automation projects.

Instead of learning Python only through theoretical examples, this repository focuses on building small automation tools that solve common system administration, server monitoring, configuration management, security auditing, and CI/CD problems.

The main objective is to understand how Python can be used to automate repetitive manual tasks and improve operational efficiency.

### 🎯 Learning Objectives

By completing these projects, you will learn:

- Python programming fundamentals.
- Automating Linux server administration tasks.
- Monitoring server health and application services.
- Reading and analyzing Linux log files.
- Managing server configurations using JSON.
- Automating security checks.
- Executing Linux commands using Python.
- Handling errors and exceptions.
- Generating automated reports.
- Integrating Python scripts into CI/CD pipelines.
- Working with AWS EC2 environments.
- Understanding practical DevOps and DevSecOps workflows.

### 👨‍💻 Who Can Use This Repository?

This repository is suitable for:

- Python beginners.
- Aspiring DevOps Engineers.
- Aspiring DevSecOps Engineers.
- Linux System Administrators.
- Cloud Engineers.
- AWS beginners.
- Software Developers interested in automation.
- Students preparing for DevOps interviews.

No advanced Python knowledge is required to start.

---

## 🛠️ 2. Technologies and Tools Used

The following tools and technologies are used throughout this learning journey.

| Technology / Tool | Purpose |
|---|---|
| Python 3 | Automation and scripting |
| VS Code | Python code development |
| Linux / Ubuntu | Server environment |
| AWS EC2 | Cloud-based Linux server |
| Git | Version control |
| GitHub | Source code management |
| SSH | Secure remote server access |
| JSON | Configuration management |
| Subprocess Module | Executing system commands |
| Linux Commands | Server administration |
| CI/CD | Automation and deployment workflows |

### Development Environment

The projects can be developed locally and executed on a Linux server.

Example environment:

- Operating System: Windows / Linux
- Cloud Platform: AWS
- Compute Service: Amazon EC2
- Server OS: Ubuntu Linux
- Programming Language: Python 3
- Code Editor: Visual Studio Code
- Repository: GitHub

---

## 📚 3. Python Concepts Covered

Before working on advanced DevOps automation, understand these Python fundamentals.

| Python Concept | Where It Is Used |
|---|---|
| Variables | Store server information and command results |
| Data Types | Handle strings, numbers and Boolean values |
| Conditions | Check service status and security conditions |
| Loops | Process multiple services and log entries |
| Functions | Create reusable automation logic |
| Lists | Store multiple services and errors |
| Dictionaries | Store structured server information |
| Strings | Process log messages and command outputs |
| File Handling | Read and write log and report files |
| JSON | Read configuration files |
| Modules | Organize reusable Python code |
| Subprocess | Execute Linux commands |
| Exception Handling | Handle runtime and command errors |

---

# 🚀 4. Python Mini Projects for DevOps / DevSecOps

These five projects form the initial practical learning roadmap.

## Project 1: Server Status Checker

<details>
<summary><b>View Project Details</b></summary>

### 📌 Project Overview

The Server Status Checker is a beginner-level Python automation project that checks basic server information and determines whether important services are running.

In real-world DevOps environments, engineers regularly monitor server health and application services.

This project introduces the fundamentals of server monitoring using Python.

### 🎯 Objectives

- Retrieve server information.
- Check whether required services are running.
- Execute Linux system commands.
- Display service status.
- Identify unavailable services.

### 🛠️ Python Concepts

- Variables
- Conditions
- Functions
- Subprocess module
- Exception handling

### 🔧 Tools Used

- Python 3
- Linux / Ubuntu
- AWS EC2
- SSH
- VS Code

### ⚙️ How It Works

1. Execute the Python script.
2. Collect server information.
3. Execute the required system commands.
4. Check service availability.
5. Identify running or stopped services.
6. Display the results.

### 📊 Expected Output

```text
====================================
       SERVER STATUS REPORT
====================================

Server Information:
Hostname       : ubuntu-server
Operating System: Ubuntu Linux

Service Status:
SSH Service       : RUNNING
Apache Service    : RUNNING
Nginx Service     : STOPPED

====================================
Server Check Completed
====================================
```

*Note: This is an illustrative output. Actual results depend on the server and configured services.*

### 💡 Real-World DevOps Application

- Basic server health monitoring.
- Checking application services.
- Identifying stopped services.
- Supporting troubleshooting activities.

### ⚠️ Common Errors and Troubleshooting

| Error | Possible Solution |
|---|---|
| `FileNotFoundError` | Check whether the Linux command exists |
| `PermissionError` | Verify user permissions |
| `CalledProcessError` | Check the command and its exit status |
| Service not found | Verify the installed service name |
| SSH connection failure | Verify IP address, security group and SSH configuration |

### ⭐ Benefits

- Understand Python automation.
- Learn Linux command execution.
- Reduce manual service checks.
- Build a foundation for automated monitoring.

### 📌 Project Status

**Completed / Initial Project**

</details>

---

## Project 2: Log Analyzer

<details>
<summary><b>View Project Details</b></summary>

### 📌 Project Overview

The Log Analyzer is a Python automation project that reads Linux log files and identifies errors and warnings.

Linux servers and applications continuously generate log files. DevOps engineers analyze these logs to identify application failures, server problems, and unexpected behavior.

This project automates basic log analysis.

### 🎯 Objectives

- Read Linux log files.
- Identify error messages.
- Identify warning messages.
- Count errors and warnings.
- Generate a log analysis report.

### 🛠️ Python Concepts

- Strings
- Loops
- Conditions
- File handling
- Functions

### 🔧 Tools Used

- Python 3
- Linux / Ubuntu
- VS Code
- Linux log files

### 📂 Example Log File

```text
2026-12-26 09:00:00 INFO Application started successfully
2026-12-26 09:05:00 WARNING CPU usage is high
2026-12-26 09:10:00 ERROR Database connection failed
2026-12-26 09:15:00 INFO Database connection restored
2026-12-26 09:20:00 ERROR Application timeout
```

### ⚙️ How It Works

1. Open the specified log file.
2. Read the log file line by line.
3. Search for ERROR messages.
4. Search for WARNING messages.
5. Count matching entries.
6. Generate an analysis report.

### 📊 Expected Output

```text
====================================
          LOG ANALYZER
====================================

Total Log Entries : 5

INFO Messages     : 2
WARNING Messages  : 1
ERROR Messages    : 2

Detected Errors:
1. Database connection failed
2. Application timeout

Detected Warnings:
1. CPU usage is high

====================================
Log Analysis Completed
====================================
```

*Note: Illustrative output based on the sample log file above.*

### 💡 Real-World DevOps Application

- Application troubleshooting.
- Identifying application failures.
- Monitoring server logs.
- Detecting warning and error patterns.
- Supporting incident investigation.

### ⚠️ Common Errors and Troubleshooting

| Error | Possible Solution |
|---|---|
| `FileNotFoundError` | Verify the log file path |
| `PermissionError` | Check read permissions |
| Empty report | Verify the log file contains data |
| Incorrect error count | Check the matching conditions |
| Encoding error | Open the file with an appropriate encoding |

### ⭐ Benefits

- Reduce manual log analysis.
- Identify application errors faster.
- Understand Python file handling.
- Learn basic troubleshooting automation.

### 📌 Project Status

**Planned / Upcoming Project**

</details>

---

## Project 3: Configuration Reader

<details>
<summary><b>View Project Details</b></summary>

### 📌 Project Overview

The Configuration Reader is a Python project that reads server configuration information from JSON files.

In DevOps environments, applications and servers use configuration files to manage settings such as application ports, environment names, server details, and service configurations.

This project demonstrates how Python can read and process structured configuration data.

### 🎯 Objectives

- Read JSON configuration files.
- Extract server configuration details.
- Access configuration values.
- Validate required configuration fields.
- Generate a configuration report.

### 🛠️ Python Concepts

- Dictionaries
- JSON
- Functions
- Modules
- Exception handling

### 🔧 Tools Used

- Python 3
- JSON
- VS Code
- Linux / Ubuntu

### 📂 Example Configuration File

**server_config.json**

```json
{
    "server_name": "production-server",
    "environment": "production",
    "ip_address": "192.168.1.100",
    "application_port": 8080,
    "services": [
        "ssh",
        "nginx",
        "docker"
    ]
}
```

### ⚙️ How It Works

1. Create a JSON configuration file.
2. Read the file using Python.
3. Parse JSON data into Python dictionaries.
4. Extract required configuration values.
5. Validate configuration details.
6. Generate a configuration report.

### 📊 Expected Output

```text
====================================
      SERVER CONFIGURATION REPORT
====================================

Server Name       : production-server
Environment       : production
IP Address        : 192.168.1.100
Application Port  : 8080

Configured Services:
1. SSH
2. NGINX
3. DOCKER

====================================
Configuration Reading Completed
====================================
```

*Note: Illustrative output based on the sample JSON configuration.*

### 💡 Real-World DevOps Application

- Server configuration management.
- Environment-based configuration.
- Application deployment settings.
- Infrastructure automation.
- Configuration validation.

### ⚠️ Common Errors and Troubleshooting

| Error | Possible Solution |
|---|---|
| `FileNotFoundError` | Verify the JSON file path |
| `JSONDecodeError` | Validate JSON syntax |
| `KeyError` | Check whether the required key exists |
| Incorrect configuration | Verify the configuration values |
| Permission error | Check file access permissions |

### ⭐ Benefits

- Understand JSON processing.
- Learn structured configuration management.
- Avoid hardcoding configuration values.
- Build a foundation for infrastructure automation.

### 📌 Project Status

**Planned / Upcoming Project**

</details>

---

## Project 4: Security Checklist Automation

<details>
<summary><b>View Project Details</b></summary>

### 📌 Project Overview

The Security Checklist Automation project checks basic Linux server security configurations.

In DevSecOps, security should be considered throughout the software development and deployment lifecycle.

This project introduces automated security checks for SSH settings, firewall status, and other basic server configurations.

### 🎯 Objectives

- Check SSH configuration.
- Verify firewall status.
- Check basic security settings.
- Identify potential configuration issues.
- Generate a security checklist report.

### 🛠️ Python Concepts

- Functions
- Conditions
- Subprocess
- Exception handling
- File handling

### 🔧 Tools Used

- Python 3
- Linux / Ubuntu
- SSH
- UFW Firewall
- VS Code
- AWS EC2

### ⚙️ How It Works

1. Execute the Python security checklist.
2. Check SSH configuration.
3. Retrieve firewall status.
4. Validate selected security settings.
5. Identify potential issues.
6. Generate a security checklist report.

### 📊 Example Security Checklist

| Security Check | Expected Result |
|---|---|
| SSH Service | Running |
| Firewall | Enabled |
| SSH Root Login | Disabled |
| Password Authentication | Based on security policy |
| Unnecessary Services | Reviewed |
| SSH Configuration | Validated |

### 📊 Expected Output

```text
====================================
       SECURITY CHECKLIST REPORT
====================================

SSH Service             : PASS
Firewall Status         : PASS
SSH Root Login          : PASS
Password Authentication : REVIEW
Service Configuration   : PASS

------------------------------------
Security Review Summary
------------------------------------

Passed Checks : 4
Review Items  : 1
Failed Checks : 0

====================================
Security Check Completed
====================================
```

*Note: Illustrative output only. Actual checks and results depend on the configured security rules and server.*

### 💡 Real-World DevSecOps Application

- Basic Linux security auditing.
- SSH configuration validation.
- Firewall configuration checks.
- Security compliance preparation.
- Identifying insecure server configurations.

### ⚠️ Common Errors and Troubleshooting

| Error | Possible Solution |
|---|---|
| Permission denied | Check user privileges |
| Firewall command not found | Install or verify UFW |
| SSH configuration not found | Verify the SSH configuration path |
| Incorrect security status | Check the validation conditions |
| Subprocess command failure | Verify command syntax and permissions |

### ⭐ Benefits

- Learn basic server security auditing.
- Understand DevSecOps practices.
- Automate repetitive security checks.
- Improve Linux security awareness.

### ⚠️ Important Security Note

This project performs basic configuration checks. It is not a complete security audit or vulnerability scanner.

Always test configuration changes in a non-production environment before applying them to production servers.

### 📌 Project Status

**Planned / Upcoming Project**

</details>

---

## Project 5: CI/CD Automation Script

<details>
<summary><b>View Project Details</b></summary>

### 📌 Project Overview

The CI/CD Automation Script is a Python project that automates basic validation and reporting tasks.

CI/CD stands for Continuous Integration and Continuous Delivery / Deployment.

In real-world DevOps environments, developers frequently build, test, validate, and deploy applications using automated pipelines.

Python can be used to execute commands, validate project requirements, collect results, and generate reports.

### 🎯 Objectives

- Automate basic validation tasks.
- Execute system commands.
- Check command execution results.
- Handle failures.
- Generate automated reports.

### 🛠️ Python Concepts

- Functions
- Modules
- File handling
- Subprocess
- Exception handling

### 🔧 Tools Used

- Python 3
- Git
- GitHub
- Linux / Ubuntu
- VS Code
- CI/CD concepts

### ⚙️ How It Works

1. Start the automation script.
2. Execute predefined validation commands.
3. Capture command output.
4. Check whether each command succeeded.
5. Identify failed validation steps.
6. Generate an automated validation report.

### 📊 Example Validation Tasks

| Validation Task | Purpose |
|---|---|
| Python Version Check | Verify Python installation |
| Git Version Check | Verify Git availability |
| Project File Check | Verify required files |
| Dependency Check | Check required packages |
| Script Validation | Execute selected validation commands |
| Report Generation | Store validation results |

### 📊 Expected Output

```text
====================================
       CI/CD VALIDATION REPORT
====================================

Python Installation  : PASS
Git Installation     : PASS
Project Files        : PASS
Dependencies         : PASS
Script Validation    : PASS

------------------------------------
Final Status
------------------------------------

Total Checks : 5
Passed       : 5
Failed       : 0

Build Validation : SUCCESS

====================================
Automation Completed
====================================
```

*Note: Illustrative output. Actual checks depend on the implemented script.*

### 💡 Real-World DevOps Application

- CI/CD pipeline automation.
- Pre-deployment validation.
- Build verification.
- Automated testing support.
- Deployment preparation.
- Generating execution reports.

### ⚠️ Common Errors and Troubleshooting

| Error | Possible Solution |
|---|---|
| Command not found | Verify the required tool installation |
| Script execution failure | Check Python syntax and dependencies |
| Permission denied | Verify execution permissions |
| Incorrect validation result | Review the command exit status |
| Missing project files | Verify the project directory |

### ⭐ Benefits

- Understand automation workflows.
- Learn command execution using Python.
- Reduce repetitive validation tasks.
- Build a foundation for CI/CD integration.

### 📌 Project Status

**Planned / Upcoming Project**

</details>

---

# ☁️ 5. Upcoming Advanced DevOps / DevSecOps Projects

After completing the five beginner projects, the following advanced projects will extend the learning journey.

| No. | Project Name | Main Purpose | Domain |
|---|---|---|---|
| 6 | AWS EC2 Automation Using Boto3 | Automate EC2 instance operations | Cloud / DevOps |
| 7 | Linux User and Permission Auditing | Audit Linux users and permissions | DevSecOps |
| 8 | Automated Backup Script | Automate backup operations | DevOps |
| 9 | Docker Container Monitoring | Monitor Docker containers | DevOps |
| 10 | Kubernetes Pod Status Checker | Check Kubernetes pod health | DevOps |
| 11 | Security Vulnerability Report Analyzer | Analyze security scan reports | DevSecOps |
| 12 | Automated Server Health Monitoring and Email Alerts | Monitor servers and send alerts | DevOps |

### Future Learning Areas

- AWS SDK for Python (Boto3).
- Linux administration automation.
- Docker and container management.
- Kubernetes operations.
- Security scanning and reporting.
- Automated monitoring and alerting.
- Cloud infrastructure automation.

---

# 🧰 6. Installation and Setup Guide

Follow these steps to prepare your development environment.

## Step 1: Install Python

Download Python from:

https://www.python.org/downloads/

Verify installation:

```bash
python --version
```

Or:

```bash
python3 --version
```

## Step 2: Install Visual Studio Code

Download:

https://code.visualstudio.com/

Install the Python extension.

## Step 3: Clone This Repository

```bash
git clone https://github.com/sivakumargs/Python_Devops_Projects.git
```

Navigate to the repository:

```bash
cd Python_Devops_Projects
```

## Step 4: Create a Virtual Environment

```bash
python -m venv venv
```

Activate on Windows:

```powershell
venv\Scripts\activate
```

Activate on Linux:

```bash
source venv/bin/activate
```

## Step 5: Run a Python Project

Navigate to the relevant project directory and execute its Python script.

Example:

```bash
python server_status_checker.py
```

On Linux:

```bash
python3 server_status_checker.py
```

*Use the actual Python script filename available in the project directory.*

---

# 🐧 7. Running Projects on AWS EC2

These projects can also be executed on an AWS EC2 Linux instance.

### Step 1: Launch an EC2 Instance

1. Log in to AWS Management Console.
2. Open EC2.
3. Launch an Ubuntu instance.
4. Configure the key pair.
5. Configure the security group.
6. Launch the instance.

### Step 2: Connect Through SSH

Example:

```bash
ssh -i your-key.pem ubuntu@YOUR_EC2_PUBLIC_IP
```

### Step 3: Update Linux Packages

```bash
sudo apt update
sudo apt upgrade -y
```

### Step 4: Install Python

```bash
sudo apt install python3 python3-pip -y
```

Verify:

```bash
python3 --version
```

### Step 5: Clone the GitHub Repository

```bash
git clone https://github.com/sivakumargs/Python_Devops_Projects.git
```

### Step 6: Execute the Project

```bash
cd Python_Devops_Projects
```

Navigate into the required project directory and run:

```bash
python3 your_script.py
```

---

# 🐛 8. Common Python Errors and Troubleshooting Guide

Python beginners may encounter errors while developing automation scripts.

The following table explains some common issues and their solutions.

| Error | Reason | Solution |
|---|---|---|
| `SyntaxError` | Incorrect Python syntax | Check indentation and syntax |
| `NameError` | Undefined variable | Verify variable names |
| `TypeError` | Incorrect data type operation | Check variable types |
| `FileNotFoundError` | File does not exist | Verify the file path |
| `PermissionError` | Insufficient permissions | Check file and system permissions |
| `ModuleNotFoundError` | Required module is unavailable | Install or verify the module |
| `JSONDecodeError` | Invalid JSON format | Validate JSON syntax |
| `CalledProcessError` | External command returned a failure status | Check command output and exit code |
| `TimeoutExpired` | Command exceeded the timeout | Review the command and timeout setting |
| `ConnectionError` | Network or connection issue | Check connectivity and configuration |

## Important: Python Module Naming Conflict

Avoid naming your Python files after built-in Python modules.

For example:

**Incorrect filename:**

```text
subprocess.py
```

**Recommended filename:**

```text
server_status_checker.py
```

If you name your file `subprocess.py`, Python may import your local file instead of the built-in `subprocess` module.

This can cause errors such as:

```text
AttributeError: partially initialized module 'subprocess'
```

### Solution

1. Rename the file.
2. Remove the related `__pycache__` directory if necessary.
3. Run the Python script again.

---

# 📊 9. What Results Will You Get From These Projects?

Each project produces practical learning outcomes.

| Project | Expected Result | DevOps / DevSecOps Benefit |
|---|---|---|
| Server Status Checker | Server and service status | Basic server monitoring |
| Log Analyzer | Error and warning report | Application troubleshooting |
| Configuration Reader | Configuration report | Configuration management |
| Security Checklist Automation | Security checklist report | Server security auditing |
| CI/CD Automation Script | Validation report | Pipeline automation |
| AWS EC2 Automation | Automated EC2 operations | Cloud automation |
| Linux User Auditing | User and permission report | Access management |
| Automated Backup | Backup files and execution report | Data protection |
| Docker Monitoring | Container status report | Container monitoring |
| Kubernetes Checker | Pod status report | Cluster monitoring |
| Vulnerability Report Analyzer | Security findings report | Security analysis |
| Server Health Monitoring | Health reports and alerts | Infrastructure monitoring |

---

# 💼 10. Real-World Benefits of Learning These Projects

By completing this repository, you will gain practical experience in:

### DevOps Skills

- Automating repetitive tasks.
- Linux server administration.
- Server monitoring.
- Log analysis.
- Configuration management.
- Cloud infrastructure automation.
- Docker and Kubernetes monitoring.
- CI/CD workflow automation.

### DevSecOps Skills

- Basic security auditing.
- SSH configuration validation.
- Firewall status verification.
- Linux user permission auditing.
- Security report analysis.
- Security configuration awareness.

### Python Skills

- Writing reusable functions.
- Working with files and JSON.
- Executing system commands.
- Handling exceptions.
- Creating automation scripts.
- Generating reports.

### Career Benefits

These projects can help beginners:

- Build a practical GitHub portfolio.
- Prepare for entry-level DevOps interviews.
- Understand real-world automation scenarios.
- Demonstrate Python scripting knowledge.
- Build confidence in Linux and AWS environments.
- Prepare for more advanced cloud and DevSecOps projects.

---

# 📁 11. Repository Structure

The repository will gradually grow as new projects are added.

An example target structure:

```text
Python_Devops_Projects/
│
├── README.md
│
├── python-devops-server-status-checker/
│   ├── server_status_checker.py
│   └── README.md
│
├── python-devops-log-analyzer/
│   ├── log_analyzer.py
│   ├── sample.log
│   └── README.md
│
├── python-devops-configuration-reader/
│   ├── config_reader.py
│   ├── server_config.json
│   └── README.md
│
├── python-devsecops-security-checklist/
│   ├── security_checker.py
│   └── README.md
│
├── python-devops-cicd-automation/
│   ├── cicd_automation.py
│   └── README.md
│
└── future-projects/
```

*This is a suggested target structure, not a description of all currently existing repository files.*

---

# 🗺️ 12. Learning Roadmap

Follow this sequence to progress from Python beginner to practical DevOps automation.

| Phase | Learning Area | Projects |
|---|---|---|
| Phase 1 | Python Fundamentals | Variables, conditions, loops, functions |
| Phase 2 | Linux Automation | Server Status Checker |
| Phase 3 | File Handling | Log Analyzer |
| Phase 4 | Configuration Management | Configuration Reader |
| Phase 5 | Security Automation | Security Checklist |
| Phase 6 | CI/CD Automation | CI/CD Automation Script |
| Phase 7 | AWS Automation | EC2 Automation Using Boto3 |
| Phase 8 | Linux Security | User and Permission Auditing |
| Phase 9 | Backup Automation | Automated Backup Script |
| Phase 10 | Container Monitoring | Docker Monitoring |
| Phase 11 | Container Orchestration | Kubernetes Pod Checker |
| Phase 12 | Advanced DevSecOps | Vulnerability Report Analyzer |

---

# 🔐 13. Security Best Practices

When working with AWS EC2 and Linux servers, follow these practices:

1. Never upload AWS access keys to GitHub.
2. Never upload private SSH `.pem` key files.
3. Never store passwords directly in Python scripts.
4. Use environment variables for sensitive configuration.
5. Follow the principle of least privilege.
6. Avoid executing untrusted system commands.
7. Validate input before executing commands.
8. Avoid unnecessary root access.
9. Use secure SSH configurations.
10. Test automation scripts before using them in production.

Add sensitive files to `.gitignore`.

Example:

```gitignore
# Python
__pycache__/
*.py[cod]
venv/
.env

# AWS Credentials
*.pem
.aws/

# Logs
*.log

# IDE
.vscode/
```

---

# 📖 14. How to Contribute and Practice

This repository is primarily intended for continuous learning and practical experimentation.

Beginners can follow these steps:

1. Clone the repository.
2. Read the project documentation.
3. Understand the Python concepts used.
4. Review the project implementation.
5. Execute the Python script.
6. Observe the output.
7. Experiment with different inputs.
8. Identify and troubleshoot errors.
9. Improve the script.
10. Document new features and improvements.

---

# 📈 15. Project Progress Tracker

The following table tracks the learning roadmap.

| No. | Project | Status |
|---|---|---|
| 1 | Server Status Checker | 🟢 Initial implementation uploaded |
| 2 | Log Analyzer | 🟡 Planned |
| 3 | Configuration Reader | 🟡 Planned |
| 4 | Security Checklist Automation | 🟡 Planned |
| 5 | CI/CD Automation Script | 🟡 Planned |
| 6 | AWS EC2 Automation Using Boto3 | ⚪ Future |
| 7 | Linux User and Permission Auditing | ⚪ Future |
| 8 | Automated Backup Script | ⚪ Future |
| 9 | Docker Container Monitoring | ⚪ Future |
| 10 | Kubernetes Pod Status Checker | ⚪ Future |
| 11 | Security Vulnerability Report Analyzer | ⚪ Future |
| 12 | Automated Server Health Monitoring and Email Alerts | ⚪ Future |

**Status Legend:**

- 🟢 Initial implementation uploaded.
- 🟡 Planned / Upcoming.
- ⚪ Future learning project.

---

# 🎯 Final Goal

The ultimate goal of this repository is to transform Python fundamentals into practical DevOps and DevSecOps engineering skills.

By completing these projects step by step, beginners can understand how Python helps automate Linux administration, cloud infrastructure, monitoring, configuration management, security validation, and CI/CD workflows.

**Learn Python. Automate Tasks. Secure Infrastructure. Build DevOps Skills.**

---

## 👨‍💻 Repository Owner

**GitHub:** [@sivakumargs](https://github.com/sivakumargs)

**Repository:** [Python_Devops_Projects](https://github.com/sivakumargs/Python_Devops_Projects)

⭐ If you find this repository useful, consider giving it a star!

---

<p align="center">
  <b>Happy Learning! 🚀</b>
</p>
