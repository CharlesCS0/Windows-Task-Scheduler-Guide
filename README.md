# Windows Task Scheduler Guide

# Disclaimer

This guide has been tested on the following operating systems:
- Windows 10 Pro (64-bit)
- Windows 11 Pro
- Windows Server 2025
- Windows Server 2028 Preview

Task Scheduler is available on older Windows operating systems, but has not been tested on the following:

Desktop:
- Windows 2000
- Windows XP
- Windows Vista
- Windows 7
- Windows 8
- Windows 8.1

Server:
- Windows Server 2003
- Windows Server 2008
- Windows Server 2012
- Windows Server 2016
- Windows Server 2019
- Windows Server 2022

Following this guide on untested operating systems is at your own risk.
Any file you choose to run through Task Scheduler use at your own risk.
Review scripts and understand what they do before automating them.

It is recommended to backup your current operating systems at this link -> [Windows-Backup](https://github.com/CharlesCS0/Windows-Backup)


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

### Task Schedar 

Task Scheduler can use these file types:
- Batch <kbd>.BAT</kbd>
- Command Script <kbd>.CMD</kbd>
- PowerShell <kbd>.PS1</kbd>
- Python <kbd>.PY</kbd>
- VBScript <kbd>.VBS</kbd>


**Note: There is a <kbd>.PS1</kbd> you can download that outputs the text "Hello World" for testing purpose if you wish to use it.**

When Task Schedular opens you will see this menu on the right-hand side.

![TS-R](./TS-RightSideMenu.png)

Press -> Create Task

### Create Task - General Tab 

A popup windows should appear called "Create Task", with many blank fields. </br>
This guide will use the <kbd>.PS1</kbd> file as an example.

Name:
```
Test
```

Location:
```
\
```

Description:
```
Test - that outputs the word "Hello World".
```

**Note: When the author was creating this guide, they did not change the "Configure for" dropdown, whilst using this on the tested operating systems.**

### Create Task - Triggers Tab

The tiggers tab allows you to set when the task will happen and you can chose many factors such as: Time/Date, Status (One time, Daily, Weekly, Monthly) and more. </br>
You can use the image below as reference

![TS-T](./TS-Times.png)

## Create Task - Actions Tab

The actions tab

Setting this as the following:

Action:

Start a program

Program/script: 
```
powershell.exe
```

Add arguments:
```
-NoProfile -ExecutionPolicy Bypass -File "C:\path\to\your\folder\Test.ps1"
```

Start in:
```
C:\path\to\your\folder\Test.ps1
```

# Verification 

To check if you script will run. Stay on the Task Schedar application.
On the left hand side you should see "Task Schedar", click on it.
A section called "Active Tasks" be on the bottom and located what you named the task.
If you followed this guide one to one it should be called:
```
Test
```

To test it is working you can click the task and on the right hand side press "Run"


# How to delete this test

Double click the task you made.

On the right-hand side there should be a menu and press "Delete"

A pop up should appear and selected "Yes"

# Links

Microsoft - https://learn.microsoft.com/en-us/windows/win32/taskschd/task-scheduler-start-page

Microsoft - https://learn.microsoft.com/en-us/windows/win32/taskschd/task-triggers

Microsoft - https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/schtasks-create

Esri - https://www.esri.com/arcgis-blog/products/arcgis-pro/analytics/schedule-a-python-script-or-model-to-run-at-a-prescribed-time-2019-update

Video (8:24) - https://www.youtube.com/watch?v=GOkAy2RqRQk
