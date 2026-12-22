# LinuxFundamentals

A hands-on Linux learning repository covering the fundamentals of the Linux operating system, command-line workflows, basic system administration, and local web server configuration.

The goal of this project is to build a solid, practical Linux foundation for backend development and future DevOps work — not simply to memorize commands, but to understand how a Linux system works and how to interact with it confidently.

![Linux](https://img.shields.io/badge/Linux-Fundamentals-FCC624?logo=linux&logoColor=black)
![Ubuntu](https://img.shields.io/badge/Ubuntu-Linux-E95420?logo=ubuntu&logoColor=white)
![Bash](https://img.shields.io/badge/Bash-Shell-4EAA25?logo=gnubash&logoColor=white)
![Markdown](https://img.shields.io/badge/Markdown-Documentation-000000?logo=markdown&logoColor=white)
![Status](https://img.shields.io/badge/Status-Learning%20in%20progress-blue)

## Course overview

The learning path is organized into 11 lessons. Each lesson combines theory, command-line examples, and practical work. The following table outlines the planned scope; later lessons may be expanded as the course progresses.

| # | Lesson | What we will learn |
| --- | --- | --- |
| 01 | Linux Installation | Set up a Linux environment with VirtualBox, understand basic virtual hardware settings, and install Ubuntu. |
| 02 | OS Fundamentals & Basic Commands | Navigate the filesystem, create, copy, move and remove files and directories, edit text files, find files, and use terminal help and history. |
| 03 | Sudo, Groups & Permissions | Understand elevated privileges, users, groups, ownership, numeric and symbolic permissions, and access to files and directories. |
| 04 | APT & Grep | Install, update and remove software packages, search for packages, filter text and log files, and combine commands using pipes and redirection. |
| 05 | AWK & Text Processing | Process structured text, work with records and fields, extract useful information, and combine AWK with tools such as Grep. |
| 06 | Practical Mini Project | Apply previously learned commands and administration concepts in an integrated practical exercise. |
| 07 | Processes | Inspect running processes, understand process IDs, monitor activity, and learn the basics of process management. |
| 08 | Web Server Installation | Install and configure a local web server, understand its basic operation, and serve web content from a Linux environment. |
| 09 | Linux Filesystem | Explore the Linux directory hierarchy, understand the purpose of important system directories, and develop a clearer mental model of the filesystem. |
| 10 | Environment Variables & Shell | Understand the role of the shell, environment variables, command execution, and basic shell configuration. |
| 11 | Local Domain & Server | Connect local domain configuration with web server settings and make a locally hosted application accessible through a development domain. |

## Learning objectives

By the end of this course, the aim is to be able to:

- Work confidently in a Linux terminal without relying on a graphical file manager.
- Organize files and directories using absolute and relative paths.
- Manage basic user and group access, ownership, and permissions.
- Install and maintain software packages using APT.
- Search, filter, and process text using command-line tools.
- Inspect running processes and understand basic resource usage.
- Understand the Linux filesystem, shell, and environment variables.
- Set up a local web server and configure a local development domain.
- Apply Linux fundamentals to real backend development tasks.
- Diagnose common problems and verify the results of system changes.

## Repository organization

The repository is organized by lesson. Each lesson has its own directory containing Markdown notes and, where relevant, supplementary material and screenshots.

The documentation includes:

- **Lesson notes** — explanations, command syntax, options, and examples.
- **Additional notes** — selected commands and concepts that complement the original lessons.
- **Screenshots** — results from personal terminal sessions and Linux exercises.
- **Practical challenges** — cumulative exercises that connect earlier and newly learned concepts.
- **Corrections and takeaways** — mistakes encountered during practice, their causes, and the solutions.

The README is written in English, while the detailed learning notes are primarily written in Serbian. Linux commands and technical terminology are preserved in their original form.

## Practical learning approach

Learning Linux means spending time in the terminal. The exercises in this repository are designed to go beyond isolated commands and simulate realistic development and administration tasks.

Examples include creating a PHP project structure, setting up a shared development workspace, assigning group-based permissions, inspecting application logs, and troubleshooting access errors.

```bash
# Find PHP files within the current directory and its subdirectories
find . -type f -name "*.php"

# Display matching log lines with their line numbers
grep -n "ERROR" app.log

# Inspect permissions, ownership and group ownership
stat -c "%a %A %U %G %n" index.php
```

These examples assume that the relevant files exist in the working directory.

Practical challenges are cumulative: each new challenge reinforces earlier material while introducing newly learned concepts. The emphasis is on understanding, troubleshooting, and verification rather than memorizing every command or option.

## Learning environment

| Tool | Purpose |
| --- | --- |
| Linux / Ubuntu | Primary Linux learning environment |
| Oracle VirtualBox | Virtual machines and isolated practice |
| Bash | Terminal commands and shell workflows |
| APT | Package management |
| Visual Studio Code | Markdown documentation and code editing |
| Git & GitHub | Version control and learning documentation |
| PHP | Practical examples connecting Linux with backend development |

## What's next?

`LinuxFundamentals` is the first stage of a longer learning path towards backend development and DevOps.

```text
LinuxFundamentals
    |
    +--> Docker Fundamentals (separate bonus material)
    |
    +--> LinuxMastery
            |
            +--> Linux Administration Essentials
            +--> Linux System Administration
            +--> Advanced Linux Administration
            +--> Practical Server Project
                     |
                     +--> Further DevOps studies
```

`LinuxMastery` is planned as a separate follow-up project. It will begin with a recap of the fundamentals, address remaining knowledge gaps, and continue with Bash scripting, networking, SSH, systemd, logs, troubleshooting, security, storage, backup, monitoring, and other Linux administration topics.

The Docker bonus course and advanced Linux administration are outside the scope of this repository's 11 core lessons. Completing every advanced administration topic is not a prerequisite for starting DevOps.

## About this project

This is a personal learning repository based on a mentor-led Linux course, independent practice, supplementary research, and additional exercises. It documents my own learning process and is not an official course distribution or certification program.

The repository is a work in progress and will evolve as new lessons and practical challenges are completed.
