# Privilege Escalation — Linux Security Labs

## 1. Overview

This section documents practical Linux privilege-escalation exercises completed through pwn.college.

The focus is on understanding how users, processes, file permissions, and executable configurations affect access to protected system resources.

Privilege escalation occurs when a user or process obtains permissions beyond those originally intended or assigned to it.

These exercises explore how misconfigurations, insecure program behaviour, and weaknesses in privilege management can create opportunities for unauthorized access to elevated privileges.

## 2. Learning Objectives

The objective of this section is to develop practical skills in identifying, investigating, understanding, and documenting Linux privilege-escalation vulnerabilities.

Key learning objectives include:

- Understanding Linux users, groups, UIDs, and GIDs.
- Understanding real and effective user identities.
- Investigating file ownership and permission configurations.
- Identifying and analyzing SetUID and SetGID executables.
- Understanding how privileged programs interact with the filesystem.
- Examining the security implications of misconfigured system utilities.
- Identifying insecure privilege boundaries.
- Understanding the principle of least privilege and appropriate remediation.

## 3. Areas of Investigation

This section is organized by privilege-escalation technique.

### SetUID (SUID)

Investigating executables that run with the effective user identity of their file owner.

The exercises focus on identifying SetUID programs, examining their functionality, and understanding how insecure features can expose privileged resources.

### Other Linux Privilege-Escalation Techniques

Additional areas will be documented as they are explored, potentially including:

- SetGID (SGID) permissions.
- Sudo configuration weaknesses.
- Linux capabilities.
- Insecure PATH and environment configurations.
- Misconfigured scheduled tasks and services.
- Insecure file and directory permissions.

## 4. Investigation Methodology

Each challenge follows a structured investigation process:

1. **Environment reconnaissance:** Identify the current user, groups, and available challenge resources.
2. **Permission enumeration:** Examine ownership, file permissions, and special permission bits.
3. **Program identification:** Identify relevant executables and investigate symbolic links where applicable.
4. **Functionality analysis:** Examine program documentation, available options, and supported operations.
5. **Vulnerability identification:** Determine whether program behaviour creates an insecure privilege boundary.
6. **Controlled testing:** Validate findings within the authorized challenge environment.
7. **Impact assessment:** Explain what the discovered weakness makes possible.
8. **Documentation:** Record commands, observations, evidence, root causes, and recommended remediation.

## 5. Repository Organization

Challenges are organized into individual technique directories, with a separate folder for each completed lab.

Current structure:

```text
privilege-escalation/
│
├── README.md
│
└── suid/
    │
    ├── README.md
    │
    └── ab/
        ├── README.md
        │
        └── screenshots/
```

Each individual challenge contains its own technical documentation and supporting screenshots.

The documentation records the reconnaissance process, commands executed, observations made, vulnerability analysis, security impact, and remediation recommendations.

## 6. Tools and Technologies

Tools used across these investigations may include:

- Parrot OS / Linux
- Linux command-line utilities
- Apache Benchmark (ab)
- Netcat
- Python
- Git and GitHub
- pwn.college challenge environments

## 7. Security and Authorization

All practical testing documented in this section is conducted within authorized educational environments, including pwn.college.

The purpose is to understand Linux security weaknesses, demonstrate their potential impact in controlled environments, and learn appropriate defensive measures.

## 8. Learning Approach

The emphasis is not simply on executing commands or obtaining challenge flags.

Each exercise aims to explain:

- Why a particular command is used.
- What information it reveals.
- How the discovered behaviour relates to Linux security.
- What makes the configuration vulnerable.
- How the issue can be prevented.

The goal is to develop practical Linux security investigation and privilege-escalation analysis skills.
