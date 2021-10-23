# Table of Contents
* [Gear Being Carried Across Loading Screens](#gear-being-carried-across-loading-screens)
* [Delimiting the Camera Outside of GPose](#delimiting-the-camera-outside-of-gpose)
* [Voices](#voices)
* [Reload Process](#reload-process)
* [Animations](#animations)
* [World Space Translation](#world-space-translation)
* [Exporting character data as `.dat` for use in game](#exporting-character-data-as-dat-for-use-in-game)

Below is a list of commonly requested features or changes the developers can’t or won’t include in Anamnesis, or features that are planned for the future but not actively being worked on at this time.

Whilst the developers are not prepared to work on anything on this page (unless otherwise stated below), they do advise that this is an open-source project, and that people are invited to contribute features of their own, as no reasonable pull request will be rejected.

Please note: Anamnesis is not Concept Matrix, and Concept Matrix is not Anamnesis. The two tools are, at a fundamental level, too different to copy over solutions. Additionally, Anamnesis is primarily developed by two people; the developers have limited free time, and are making this tool for free in that free time.

## Gear Being Carried Across Loading Screens
**Won't do** - The developers have no plans for this feature as it doesn’t really fall within the scope of a ‘screenshot tool’. Additionally, doing anything that survives loading screens is dangerous since memory gets weird while loading. Again, just because it was theoretically possible in one tool does not automatically mean it will be possible in another. 

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<sup>↑ _[back to top](#table-of-contents)</sup>_

## Delimiting the Camera Outside of GPose
**Won't do** - This is a hard no, as the developers will not make tools that can be used to exploit the game, and delimited cameras have been used for Field of View/Zoom hacks in PvP and other content. The developers will not facilitate unfair gameplay advantages.

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<sup>↑ _[back to top](#table-of-contents)</sup>_

## Voices
**Won't do** - Anamnesis is designed as a screenshot-taking tool. Voices and audio are not critical to this.

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<sup>↑ _[back to top](#table-of-contents)</sup>_

## Reload Process
**Won't do** - This feature is only useful in a couple of incredibly niche cases, and more often than not completely breaks. 

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<sup>↑ _[back to top](#table-of-contents)</sup>_

## Animations
**Open to contributions** - The way that Anamnesis hooks into the game is purposely as non-invasive as possible. The level of injection required to manipulate animations far exceeds what the developers are comfortable with doing, and as such animations would be better handled using tools that hook into the game on that level already. [Dalamud](https://github.com/goatcorp/Dalamud) (the backbone of XIV Launcher) fits the bill in this instance. LeonBlade has already said he plans to look into it and, given his experience with writing plugins for Dalamud already (BDtH), the developers defer to his expertise on the matter. A plugin in this vein would best be used in conjunction with Anamnesis, as opposed to being a component of it.

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<sup>↑ _[back to top](#table-of-contents)</sup>_

## World Space Translation
**Won't do** - This feature is only useful in a couple of incredibly niche cases.

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<sup>↑ _[back to top](#table-of-contents)</sup>_

## Exporting character data as `.dat` for use in game

**Won't do** - While this is technically possible, it both falls outside the scope of the tool, and presents a potential for abuse, which the developers are not prepared to facilitate. Should this be revisited in future, it would be given an incredibly low priority.

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<sup>↑ _[back to top](#table-of-contents)</sup>_