It is good practice to ensure you have adhered to the following basic rules while using Anamnesis. Failure to do so will result in most of, if not all issues, crashes, etc. you may encounter.

* Make sure the folder you have extracted the program to is owned by an Administrator. 
* Make sure you have either turned off your Antivirus program, or at the very least made an exception for the Anamnesis executable in your Antivirus program and [Windows Firewall.](https://support.microsoft.com/en-us/windows/risks-of-allowing-apps-through-windows-defender-firewall-654559af-3f54-3dcf-349f-71ccd90bcc5c)
* Make sure you have launched Final Fantasy XIV and logged into a character before launching Anamnesis.

## Anamnesis cannot find the ffxiv_dx11.exe process
Anamnesis only supports the DX11 version of the game, as we believe Square Enix will be dropping support for the DX9 version as technology evolves. Please ensure you are running the DX11 version of the game before running Anamnesis.
If, for whatever reason, you cannot use the DX11 version of the game, then you will not be able to use Anamnesis. We apologise for this inconvenience.

## A 'Screenshot Failed' error appears when using Anamnesis in conjunction with a post-processing tool such as ReShade or GShade
This is due to a Windows Security feature, and usually only appears when the user is trying to take a screenshot when Anamnesis has window focus. To remedy this, try the following fixes in order until the issue is resolved:

* Click anywhere in the game window to ensure it has focus before pressing the `Print Screen` button
* Ensure GShade/ReShade has been [added to the Windows Firewall](https://support.microsoft.com/en-us/windows/risks-of-allowing-apps-through-windows-defender-firewall-654559af-3f54-3dcf-349f-71ccd90bcc5c)
* Check your keybinds in-game and in GShade/ReShade to ensure they aren't conflicting
* Roll back any recent Windows Updates

If none of these options resolve the issue, then you may not be able to use Anamnesis [until a workaround is found](https://github.com/imchillin/Anamnesis/issues/16). As such, please wait for an update on the Crystalline Means Discord. We apologise for this inconvenience.

**This is a feature of Windows Security, and _not_ a bug with either Anamnesis or your chosen post-processing injector. Questions about this in the Crystalline Means Discord will be ignored and/or deleted.**

An alternative to using your set Screenshot button is to utilise the Snipping Tool, which is a stock Windows tool, and is [covered in detail by Microsoft](https://support.microsoft.com/en-us/windows/use-snipping-tool-to-capture-screenshots-00246869-1843-655f-f220-97299b865f6b). 

# My issue isn't here!
If you have double, triple, and quadruple checked that your issue is not caused by failing to adhere to the above practices, then you have likely encountered a bug that has been missed during our extensive testing phases. Please join the [Crystalline Means Discord](https://discord.gg/EenZwsN), navigate to the `👾report-a-bug` channel, copy & paste the Report Post format found in the pins of the aforementioned channel, complete it as fully as possible, and ensure you have attached any related crash logs. **Anamnesis provides easy access to crash logs via the Settings menu,  so please use those instead of taking screenshots of an error message, as images of error messages will not give the developers enough information to work with.**

**Please be advised that the `👾report-a-bug` channel is NOT a general help channel, and requests for basic function help (including anything listed on this page) or incomplete/incorrectly filed bug reports will be deleted. While there are many people in the server who are ready and willing to be helpful to others, please understand that it is hard to help people who can't even help themselves first. The developers will not provide support in the event of simple user error, as it is not an effective use of their limited time to assist with issues that are extensively covered here.**