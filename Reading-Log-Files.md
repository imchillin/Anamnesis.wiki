# Table of Contents
* [Disclaimer](#disclaimer)
* [Basic Troubleshooting Information](#basic-troubleshooting-information)
* [What to do with the rest of the log](#what-to-do-with-the-rest-of-the-log)

## Disclaimer
Log files are primarily a tool for the developers to debug the tool when issues appear, and are not created with users in mind. As such, while you may be able to disseminate certain pieces of information for troubleshooting purposes, log files are highly unlikely to tell you exactly what issue you're having unless you are familiar with how Anamnesis itself runs.

The information that can be extracted and used while [troubleshooting](https://github.com/imchillin/Anamnesis/wiki/Troubleshooting) is detailed below.

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<sup>↑ _[back to top](#table-of-contents)</sup>_

## Basic Troubleshooting Information
![](https://cdn.discordapp.com/attachments/832783253018640414/898863123564486666/unknown.png)
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<sup>This image is provided as an example only, and not a reflection of the correct and/or most up to date version/configuration.</sup>

Your log file can be easily accessed from within the tool, or manually via Windows Explorer.

1. OS - The Operating System and version.
   - [Anamnesis will only work on Windows 10 or newer](https://github.com/imchillin/Anamnesis/wiki/Basic-Setup/_edit#prerequisites).
2. Framework - The version of the [**.NET Desktop Framework**](https://dotnet.microsoft.com/download/dotnet/thank-you/runtime-desktop-5.0.9-windows-x64-installer) that is being used.
   - [Anamnesis is built on and requires the .NET Desktop Framework 5.0.9 or newer](https://github.com/imchillin/Anamnesis/wiki/Basic-Setup/_edit#prerequisites).
3. OS Architecture - Is the operating system in use 64bit capable?
   - [Anamnesis will not run on x86 (32bit) architecture](https://github.com/imchillin/Anamnesis/wiki/Basic-Setup/_edit#prerequisites).
4. Process Architecture - Is the CPU 64bit capable?
   - In order to run a 64bit application like Anamnesis, you need both a 64bit CPU *and* OS.
5. Anamnesis Version - The current version of Anamnesis you have installed
   - Most issues are caused by people running an out of date version of the tool. It is unwise to run old versions of the tool, unless a newer built is particularly unstable. If the tool has not automatically offered an update, you can manually update by [downloading the latest version](https://github.com/imchillin/Anamnesis/releases/tag/v2021-10-09-beta), and doing a fresh install.
6. Check Working Directory - The location Anamnesis is running from
   - Part of a process to ensure Anamnesis knows where it is. This is useful in the event that your [antivirus program is interfering](https://github.com/imchillin/Anamnesis/wiki/Basic-Setup#whitelisting-the-tool) with the tool's operation.

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<sup>↑ _[back to top](#table-of-contents)</sup>_

## What to do with the rest of the log
Any information in a log file outside of the items outlined above are, again, written for developers for debugging purposes. If you are experiencing an issue and you have used the information provided within your log file in conjunction with the [Troubleshooting guide](https://github.com/imchillin/Anamnesis/wiki/Troubleshooting) but are unable to solve the issue, then please follow the instructions provided in the Troubleshooting guide to [report your issue here on Github](https://github.com/imchillin/Anamnesis/wiki/Troubleshooting#my-issue-isnt-here).

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<sup>↑ _[back to top](#table-of-contents)</sup>_