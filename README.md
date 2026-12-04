# Windows-PowerShell-Automation-Guide

# Disclaimer

This guide has been tested on the following operating systems:
- Windows 10 Pro (64-bit)
- Windows 11 Pro
- Windows Server 2025

Task Scheduler is available on older Windows operating systems, but has not been tested on the following:

Desktop:
- Windows 2000
- Windows XP
- Windows Vista
- Windows 7
- Windows 8.1

Server:
- Windows Server 2003
- Windows Server 2008
- Windows Server 2012
- Windows Server 2016
- Windows Server 2019
- Windows Server 2022

Following this guide on untested operating systems is at your own risk.

Any <kbd>.PS1</kbd> file you choose to run through Task Scheduler use at your own risk

Review scripts and understand what they do before automating them.


A guide to help users automate PowerShell scripts using Windows Task Scheduler

# How to open Task Schedular

### Method 1: Windows Run

Press -> Windows key + R

A pop up windows appears and you insert the command below: 


```
taskschd.msc
```


### Method 2: CLI 

Open either PowerShell or Command Promote and type:

```
taskschd.msc
```

### Method 3: GUI

Press -> Windows key

Search for:
```
Task Scheduler
```

# Your first automation

When Task Schedular opens you will see this menu on the right-hand side.

![TS](./TS-RightSideMenu.png)

Press -> Create Task

A popup windows should appear

# Links

Microsoft - https://learn.microsoft.com/en-us/windows/win32/taskschd/task-scheduler-start-page

Video - https://www.youtube.com/watch?v=GOkAy2RqRQk
