User attachment
i have created ec2 instance, and run in terminal using ssh and key, now i want to install python in that server and i want write and execute python basic programs, and want to run small mini project in that server
Project 1: Python Server Status Checker – DevOps / DevSecOps Hands-on Project
can u giude me step by step, further i have so many mini project to run and execute in python related devops and devsecops, automation coding

Absolutely! Let's build your Python for DevOps / DevSecOps practical learning environment directly on your AWS EC2 instance.

Since you have already:

Created an AWS EC2 instance.

Connected to the instance using SSH and your .pem key.

Accessed the Linux terminal.

You are ready to start learning Python practically on a real Linux server.

My recommendation is to use the same EC2 instance for all your upcoming Python mini-projects. This way, you will gradually build a practical DevOps/DevSecOps automation portfolio.

1. Our learning roadmap
We will follow this sequence, starting with Python fundamentals and progressing towards automation projects.

Python for DevOps / DevSecOps
Phase 1 – Environment setup

Install Python, pip, create project directories and configure VS Code or terminal editing.

Phase 2 – Python fundamentals

Variables, data types, conditions, loops, lists, dictionaries, functions, strings and exception handling.

Phase 3 – Linux automation

File handling, directory operations, subprocess, OS module and server monitoring.

Phase 4 – DevOps mini-projects

Server status checker, log analyzer, configuration reader and CI/CD automation.

Phase 5 – DevSecOps mini-projects

SSH security checker, firewall checker, security checklist automation and vulnerability report processing.

Phase 6 – Advanced automation

AWS automation using Boto3, Docker automation, API integration and CI/CD pipeline automation.

2. Step 1 – Identify your EC2 Linux operating system
First, connect to your EC2 instance using SSH as you normally do.

Run these commands:

whoami

pwd

cat /etc/os-release

uname -a

The most important command is:

cat /etc/os-release

It identifies whether your EC2 instance is running:

Ubuntu

Amazon Linux 2023

Amazon Linux 2

Debian

Another Linux distribution

Why is this important? Python installation commands differ depending on your Linux distribution.

3. Step 2 – Install Python on EC2
Use the installation commands matching your operating system.

Option A: Ubuntu
sudo apt update

sudo apt upgrade -y

sudo apt install python3 python3-pip python3-venv git nano -y

Option B: Amazon Linux 2023
sudo dnf update -y

sudo dnf install python3 python3-pip git nano -y

Option C: Amazon Linux 2
sudo yum update -y

sudo yum install python3 git nano -y

If pip or venv is unavailable on your distribution, we can install the appropriate package separately.

Verify Python installation
Execute:

python3 --version

pip3 --version

which python3

Expected output will look similar to:

Python 3.x.x
pip xx.x
/usr/bin/python3
Your exact version may differ.

Run your first Python program
Create a file:

nano hello.py

Write this Python code:

print("Hello World!")

print("Welcome to Python for DevOps")

print("My first Python program on AWS EC2")

Save the file:

Press CTRL + O

Press Enter

Press CTRL + X

Execute:

python3 hello.py

Expected output:

Hello World!
Welcome to Python for DevOps
My first Python program on AWS EC2
First milestone You have installed Python and executed your first Python program on your EC2 server.

4. Step 3 – Create your Python DevOps project structure
Instead of putting all your Python files in one directory, let's maintain a professional project structure.

Execute:

mkdir -p ~/python-devops-labs
cd ~/python-devops-labs

Create project directories:

mkdir project-01-server-status-checker
mkdir project-02-log-analyzer
mkdir project-03-configuration-reader
mkdir project-04-security-checklist
mkdir project-05-cicd-automation

Your directory structure will look like this:

python-devops-labs/
│
├── project-01-server-status-checker/
│
├── project-02-log-analyzer/
│
├── project-03-configuration-reader/
│
├── project-04-security-checklist/
│
└── project-05-cicd-automation/
For each project, we will eventually maintain:

README.md – Project explanation.

main.py – Main Python program.

requirements.txt – External Python dependencies, if needed.

logs/ – Application logs, if required.

output/ – Generated reports.

5. Step 4 – Project 1: Python Server Status Checker
Hands-on project 01
Useful CLI tools - blog.masoko.net
Project objective:

Create a Python automation script that checks the health of your EC2 Linux server and displays its current status.

This is a beginner-friendly DevOps automation project.

What will our Python program check?
Check

Purpose

Hostname

Identify the server

Operating system

Identify Linux distribution

Python version

Verify Python runtime

CPU load

Check server load

Memory

Check RAM usage

Disk

Check disk utilization

Uptime

Check how long server is running

SSH service

Check SSH service status

Step 4.1 – Enter your project directory
cd ~/python-devops-labs/project-01-server-status-checker

Step 4.2 – Create a virtual environment
Virtual environments help isolate Python dependencies between projects.

python3 -m venv venv

Activate it:

source venv/bin/activate

Your terminal should now show something similar to:

(venv) ec2-user@ip-xxx:~/python-devops-labs/...
For Ubuntu, your username may be ubuntu.

Verify:

python --version

Step 4.3 – Create the Python program
nano main.py

Copy this complete code:


import os
import platform
import shutil
import socket
import subprocess
import sys


def get_server_information():
    print("\n========== SERVER INFORMATION ==========")

    print("Hostname:", socket.gethostname())
    print("Operating System:", platform.system())
    print("OS Version:", platform.release())
    print("Python Version:", sys.version.split()[0])


def check_cpu():
    print("\n========== CPU STATUS ==========")

    if hasattr(os, "getloadavg"):
        load = os.getloadavg()
        print("1-minute CPU load average:", load[0])
        print("5-minute CPU load average:", load[1])
        print("15-minute CPU load average:", load[2])


def check_memory():
    print("\n========== MEMORY STATUS ==========")

    try:
        memory = {}

        with open("/proc/meminfo", "r") as file:
            for line in file:
                key, value = line.split(":", 1)
                memory[key] = int(value.strip().split()[0])

        total = memory["MemTotal"]
        available = memory["MemAvailable"]
        used = total - available

        print("Total RAM:", round(total / 1024, 2), "MB")
        print("Used RAM:", round(used / 1024, 2), "MB")
        print("Free/Available RAM:", round(available / 1024, 2), "MB")

    except (OSError, KeyError, ValueError) as error:
        print("Memory check failed:", error)


def check_disk():
    print("\n========== DISK STATUS ==========")

    disk = shutil.disk_usage("/")

    total = disk.total
    used = disk.used
    free = disk.free

    usage = (used / total) * 100

    print("Total Disk:", round(total / (1024 ** 3), 2), "GB")
    print("Used Disk:", round(used / (1024 ** 3), 2), "GB")
    print("Free Disk:", round(free / (1024 ** 3), 2), "GB")
    print("Disk Usage:", round(usage, 2), "%")


def check_uptime():
    print("\n========== SERVER UPTIME ==========")

    try:
        with open("/proc/uptime", "r") as file:
            uptime_seconds = float(file.read().split()[0])

        hours = int(uptime_seconds // 3600)
        days = hours // 24
        hours = hours % 24

        print("Server Uptime:", days, "days,", hours, "hours")

    except (OSError, ValueError) as error:
        print("Uptime check failed:", error)


def check_ssh_service():
    print("\n========== SSH SERVICE STATUS ==========")

    services = ["sshd", "ssh"]

    for service in services:
        result = subprocess.run(
            ["systemctl", "is-active", service],
            capture_output=True,
            text=True
        )

        if result.returncode == 0:
            print("SSH Service:", service, "- ACTIVE")
            return

    print("SSH service was not detected as active.")


def main():
    print("\n======================================")
    print("       EC2 SERVER STATUS CHECKER")
    print("======================================")

    get_server_information()
    check_cpu()
    check_memory()
    check_disk()
    check_uptime()
    check_ssh_service()

    print("\n========== CHECK COMPLETED ==========")


if __name__ == "__main__":
    main()

Save the file using CTRL + O, Enter, and CTRL + X.

Step 4.4 – Execute your project
Make sure your virtual environment is activated.

python main.py

Step 4.5 – Understand the expected output
Your actual numbers will depend on your EC2 instance.

Example:

======================================
       EC2 SERVER STATUS CHECKER
======================================

========== SERVER INFORMATION ==========
Hostname: ip-172-31-xx-xx
Operating System: Linux
OS Version: 6.x.x
Python Version: 3.x.x

========== CPU STATUS ==========
1-minute CPU load average: 0.05
5-minute CPU load average: 0.03
15-minute CPU load average: 0.01

========== MEMORY STATUS ==========
Total RAM: 960 MB
Used RAM: 350 MB
Free/Available RAM: 610 MB

========== DISK STATUS ==========
Total Disk: 8.0 GB
Used Disk: 2.5 GB
Free Disk: 5.5 GB
Disk Usage: 31.25 %

========== SERVER UPTIME ==========
Server Uptime: 2 days, 4 hours

========== SSH SERVICE STATUS ==========
SSH Service: sshd - ACTIVE

========== CHECK COMPLETED ==========
These are illustrative values, not your EC2 server's actual results.

Important: CPU load average is not CPU utilization percentage. We will improve this project later to calculate actual CPU utilization.

Also, systemctl checks whether the service is active; it does not test SSH connectivity from another machine.

6. Step 5 – Understand the Python concepts used
Let's connect this project with the Python fundamentals you are learning.

Python concept

Where we used it

Variables

total, used, free

Functions

check_disk(), check_cpu()

Conditions

if result.returncode == 0

Loops

for service in services

Lists

services = ["sshd", "ssh"]

Dictionaries

memory = {}

File handling

Reading /proc/meminfo

Exception handling

try and except

Modules

os, platform, socket

Subprocess

Executing Linux systemctl

This is why practical projects are important: you learn multiple Python concepts together instead of studying them separately.

7. Step 6 – Troubleshooting common issues
Problem

Solution

python: command not found

Use python3 or activate your virtual environment

No module named venv

Install the appropriate venv package

Permission denied

Check file permissions and directory ownership

systemctl: command not found

Check whether your Linux environment uses systemd

No such file or directory

Verify your current directory using pwd

Script not executing

Run python main.py

Useful commands:

pwd
ls -la
python --version

When you finish working:

deactivate

This exits your virtual environment. It does not uninstall Python.

8. Our upcoming DevOps / DevSecOps Python projects
The following four projects match the projects in your uploaded reference image.

Logging in Python: A Comparison of the Top 6 Libraries | Better Stack Community
Project 2: Log Analyzer

Read Linux log files and identify errors and warnings.

Python: Strings, loops, file handling.

Output: Error and warning reports.

DevOps use: Application troubleshooting.

Online Editing - Rocket MV BASIC
Project 3: Configuration Reader

Read server configurations from JSON files.

Python: Dictionaries, JSON, modules.

Output: Server configuration report.

DevOps use: Configuration management.

Security Trybe (@SecurityTrybe) on X
Project 4: Security Checklist Automation

Check SSH settings, firewall status and security configurations.

Python: Functions, conditions, subprocess, exception handling.

Output: Security checklist report.

DevSecOps use: Server security auditing.

אוטומציה עסקית ופיתוח תוכנה | AI, SaaS, CRM | UIDB ישראל | חברת DevOps ישראל | AWS, CI/CD ותשתיות ענן | UIDB
Project 5: CI/CD Automation Script

Automate basic validation and reporting tasks.

Python: Functions, modules, file handling, subprocess.

Output: Automated validation report.

DevOps use: CI/CD pipeline automation.

Later, we can extend these with:

AWS EC2 automation using Boto3.

Linux user and permission auditing.

Automated backup script.

Docker container monitoring.

Kubernetes pod status checker.

Security vulnerability report analyzer.

Automated server health monitoring and email alerts.

9. Recommended daily learning approach
For every project, follow this cycle:

Understand the project requirement.

Learn the Python concepts needed.

Write the program yourself.

Execute it on EC2.

Understand the output.

Troubleshoot errors.

Improve the program.

Document it in GitHub.

Eventually, you will have a GitHub repository containing practical Python automation projects that you can use as part of your DevOps/DevSecOps learning portfolio.

10. Let's start with your actual EC2 environment
Before proceeding, I need to confirm your Linux distribution so that I can give you the exact commands rather than making assumptions.

Run these two commands in your EC2 terminal:

cat /etc/os-release

python3 --version

1. What operating system does your EC2 instance show?


Ubuntu

Amazon Linux 2023

Amazon Linux 2

Debian

Other / Not sure
2. Is Python already installed?


Yes, Python is installed

No, Python is not installed

I haven't checked yet
Paste your terminal output (optional):

Paste cat /etc/os-release and python3 --version output here...

Our immediate target: Get Python installed, execute basic programs, and successfully complete Project 1 on your EC2 instance. Then we will move to Project 2 without skipping the fundamentals. 🚀

If you want, I can:

Guide me step-by-step to install Python on my EC2
Help me create and run the Project 1 Python server status checker
Troubleshoot Python installation and project execution issues on EC2

Python DevOps roadmap
Want a quick quiz on this Python setup guide?



