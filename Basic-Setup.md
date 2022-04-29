# Table of Contents
* [Prerequisites](#prerequisites)
* [Downloading](#downloading)
* [Installation](#installation)
* [Running Anamnesis](#running-anamnesis)
    - [Running as Administrator](#running-as-administrator)
    - [Whitelisting the Tool](#whitelisting-the-tool)
    - [First Time Set-up](#first-time-setup)

## Prerequisites

Anamnesis is built using .NET 5.0.16. As such, you will need to install the [x64 (64 bit) 5.0.16 (or greater) Desktop Runtime](https://dotnet.microsoft.com/download/dotnet/thank-you/runtime-desktop-5.0.16-windows-x64-installer). **A link to this is included in the release archive**, but can be downloaded from Microsoft's website directly:

![](https://cdn.discordapp.com/attachments/832783253018640414/891464078512492544/unknown.png)

Anamnesis will only run on 64-bit Windows 10 or newer. There are no plans to support older versions of Windows, or other operating systems (such as MacOS or Linux) by the development team at this time- this includes emulated versions of Windows on other operating systems, such as WINE. Given the project is open source, however, the opportunity for those who use these systems exists to add support as needed, and the development team actively encourages people taking this on board.

The tool is written to fully support the Global client of the game (JP/NA/EU/OC), with rudimentary support for the Chinese (CN) and Korean (KR) clients.

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<sup>↑ _[back to top](#table-of-contents)</sup>_

## Downloading
The latest release of Anamnesis can always be found on the [Releases page](https://github.com/imchillin/Anamnesis/releases). On occasion, the release may be titled `release.zip`; this is still a valid build, and is an unfortunate error with Github Actions.

Please ensure you are always using the latest version of Anamnesis. The tool will look for updates on launch and provide a prompt to update if a newer version is available on Github.

> ❗️ **Note:** Make sure you **don't** grab the Source Code archive, as this is intended for developers only.

![](https://cdn.discordapp.com/attachments/748603327373377676/850317503631720488/unknown.png)

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<sup>↑ _[back to top](#table-of-contents)</sup>_

## Installation
Installing Anamnesis is as simple as downloading the tool from the [Releases page](https://github.com/imchillin/Anamnesis/releases), extracting it to your location of choice, logging into the game, and running the tool.

> ❗️ **Note:** Make sure you've extracted **everything** from the archive, **including the folders**. These contain loose files including localisation (translations) that are necessary for the tool to run!

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<sup>↑ _[back to top](#table-of-contents)</sup>_

## Running Anamnesis
Anamnesis must be run as an Administrator to interact with the game, and also must be added to your Antivirus and Firewall program's whitelist. There are many Antivirus tools available, so a selection of the most popular ones have been listed below, along with links to their respective documentation.

### Running as Administrator
Depending on your UAC settings, you will be asked to run the tool as an Administrator whenever you run it. You can circumvent this by having the tool run as an Administrator permanently by following these steps:

1. Right-click on Anamnesis.exe and select `Properties` in the menu.
2. Go to the `Compatibility` tab.
3. Check the `Run this program as an administrator` box.
4. Click `Apply`.
5. Click `OK`.  
![Running as Administrator](https://cdn.discordapp.com/attachments/713302794718937109/814814040210800661/administrator.png)

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<sup>↑ _[back to top](#table-of-contents)</sup>_

### Whitelisting the Tool
Many Antivirus programs take issue with any program that modifies the memory of another program, which is necessary for Anamnesis to do in order to interact with the game. If you do not see your Antivirus program listed here, please speak to us on [Discord](https://discord.gg/KvGJCCnG8t).

* [Avast](https://support.avast.com/en-ww/article/Antivirus-scan-exclusions)
* [AVG](https://support.avg.com/SupportArticleView?l=en&urlname=AVG-Antivirus-scan-exclusions)
* [BitDefender](https://www.bitdefender.com/consumer/support/answer/8886/)
* [ESET NOD32](https://help.eset.com/eav/14/en-US/?idh_exclude.html)
* [Kaspersky](https://www.kaspersky.com/blog/kaspersky-add-exclusion/14765/)
* [McAfee](https://service.mcafee.com/webcenter/portal/cp/home/articleview?articleId=TS102056)
* [Norton Security](https://support.norton.com/sp/en/au/home/current/solutions/v3672136)
* [Windows Defender](https://support.microsoft.com/en-us/windows/add-an-exclusion-to-windows-security-811816c0-4dfd-af4a-47e4-c301afe13b26)

> ❗️ **Note:** Windows Defender has shown to have _very few_ issues with Anamnesis, and it, along with practising good browsing and downloading habits, is recommended by the developers.

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<sup>↑ _[back to top](#table-of-contents)</sup>_

### First Time Setup
When you first launch the tool, the [Settings panel](https://github.com/imchillin/Anamnesis/wiki/An-Explanation-of-the-Tool%27s-Settings) will be opened automatically, and you will be asked to select your language of choice. This is also a good opportunity to familiarise yourself with the Settings panel, and also change settings to your liking, such as the window theme and colour, and your default directories.

> ❗️ **Note:** Currently, the only languages supported include English, French, German, Spanish, Korean, and Chinese. Please be aware, however, that Korean and Chinese localisation is included for the International client only, as full support for the Korean and Chinese clients has not yet been implemented- some functionality exists, but given the developers do not have access to these clients, they cannot confirm full compatibility at this time.

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<sup>↑ _[back to top](#table-of-contents)</sup>_