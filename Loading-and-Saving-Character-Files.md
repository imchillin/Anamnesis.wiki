# Table of Contents
* [Loading a Character File](#loading-a-character-file)
    - [Advanced Loading Options](#advanced-loading-options)
* [Saving a Pose File](#saving-a-character-file)
    - [Advanced Saving Options](#advanced-saving-options)

## Loading a Character File

As with regular character editing, loading character (`.chara`) files must be done outside of GPose, with the exception of Extended Appearance, which can be loaded prior to posing. Anamnesis has full backwards compatibility with Concept Matrix `.cma` and `.json` files, as well as stock `.dat` files generated when saving character appearances in-game.

To load a character file, ensure you've selected the correct actor in the list on the left, then click the `Load` button to bring out the Load flyout: 

![](https://cdn.discordapp.com/attachments/832783253018640414/895632953185562624/unknown.png)

The left column of this flyout contains your file sources, which are predetermined folders containing specific types of files:

* Anamnesis Character folder (1), which contains `.chara` files
* Final Fantasy XIV folder (2), which contains `.dat` files 
* Concept Matrix Saves folder (3), which contains `.cma` or `.json` files 
* Desktop (4), for those who like to save files to the Desktop before sorting them into folders

You can hover over any of these buttons to check what the current path is if need be. Additionally, you can use the regular Windows Explorer browser to manually navigate to a file you have saved outside these predetermined folders by clicking the `...` button (5).

Once you have selected your source folder, simply browse the files in the right column, which lists the folders and files within those source folders. You can further refine how files appear in this list with the following options:

* Creating new folders within the tool (6)
* Flattening the folder hierarchy (7), which will show all files within all folders and hide the folders temporarily- this is a cosmetic change, and no actual changes to your folders will be made
* Changing the sorting mode (8) between 'By Name A-Z' and By Date 'Newest to Oldest'

Once you have selected the desired appearance file, simply click the `🗸 Load` button (9).

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<sup>↑ _[back to top](#table-of-contents)</sup>_

## Advanced Loading Options

<strike>By default, all character elements are selected, but can be checked on or off as needed. For example, if you just want to load the appearance from a `.chara` file but ignore the equipment checkbox and its child checkboxes. Any combination of these can be used. However, if a file contains no equipment data, such as .dat files, they will be simply be ignored.</strike>

🛠 **This section is currently pending a rewrite due to fundamental changes within the tool. Your patience is appreciated.**

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<sup>↑ _[back to top](#table-of-contents)</sup>_

## Saving a Character File

Character files made in Anamnesis will be saved in the `.chara` file format, containing all appearance and equipment data by default, and are easily saved by simply pressing the `Save` button to bring out the Save flyout, giving your file a name, and clicking the `🗸 Save` button.

Alternatively, you can bring up Windows Explorer to save your pose file by clicking on the `...` button.

> ❗️ **Note: Anamnesis <u>cannot</u> save files in the `.cma`, `.json`, or `.dat` formats for use in Concept Matrix or in-game. You <u>will not</u> be able to load `.chara` files in Concept Matrix.**

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<sup>↑ _[back to top](#table-of-contents)</sup>_

## Advanced Saving Options

<strike>Much like with loading a character file, you have the freedom to select which elements of your character you would like to save.</strike>

<strike>To save only specific elements of a character (for example, just the appearance), simply check the relevant boxes as needed, then clicking `🗸 Save`.</strike>

<strike>Again, by default, all pose elements are selected, but can be checked on or off as needed.</strike>

🛠 **This section is currently pending a rewrite due to fundamental changes within the tool. Your patience is appreciated.**

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<sup>↑ _[back to top](#table-of-contents)</sup>_