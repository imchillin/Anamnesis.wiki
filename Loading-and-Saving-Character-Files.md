# Table of Contents
* [Loading a Character File](#loading-a-character-file)
    - [Advanced Loading Options](#advanced-loading-options)
    - [Loading NPC Appearances](#loading-npc-appearances) (coming soon)
    - [Loading Extended Appearance]() (coming soon)
* [Saving a Character File](#saving-a-character-file)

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

By default all character elements are selected, but specific aspects of a character can be loaded from a `.chara` file. 

![](https://cdn.discordapp.com/attachments/832783253018640414/895645411623206932/unknown.png)

To achieve this, simply click the `˅` button (1) beside the Load button. This will present you with an additional menu where you can pick and choose specific aspects of a character file to load:

* Appearance (2) - Everything in the Customize, Model, and Extended Appearance panels
* Equipment (3) - Everything in the Equipment panel
* Clothing (4) - Any item in the Head, Body, Hands, Leghs, and Feet slots
* Accessories (5) - Any item in the Ears, Neck, Wrists, Right Ring, and Left Ring slots
* Weapons (6) - Any item in the Main Hand and Off Hand slots

However, if a file contains no equipment data, such as FFXIV `.dat` or Concept Matrix `.cma` files, only the data that can be loaded will be loaded. In most cases this is simply appearance data.

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<sup>↑ _[back to top](#table-of-contents)</sup>_

## Loading NPC Appearances

🛠 **This section is currently being written and proofread before being added. Your patience is appreciated.**

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<sup>↑ _[back to top](#table-of-contents)</sup>_

## Loading Extended Appearance

🛠 **This section is currently being written and proofread before being added. Your patience is appreciated.**

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<sup>↑ _[back to top](#table-of-contents)</sup>_

## Saving a Character File

Character files made in Anamnesis will be saved in the `.chara` file format, containing all appearance and equipment data by default, and are easily saved by simply pressing the `Save` button to bring out the Save flyout:

![](https://cdn.discordapp.com/attachments/832783253018640414/895640825315352606/unknown.png)

Two predetermined folders are provided as sources:

* Anamnesis Character folder (1)
* Desktop (2)

Using Windows Explorer to manually navigate to a folder of your choice outside the predetermined folders is also possible by clicking the `...` button (3).

As with loading character files, you can refine how your files appear with the following options:

* Creating new folders within the tool (4)
* Flattening the folder hierarchy (5), which will show all files within all folders and hide the folders temporarily- this is a cosmetic change, and no actual changes to your folders will be made
* Changing the sorting mode (6) between 'By Name A-Z' and By Date 'Newest to Oldest'

From there, simply give your new file a name (7) and click the `🗸 Save` button (8). Note that all aspects of a character are saved at this point, including but not limited to race, tribe, equipment, etc.

Alternatively, you can bring up Windows Explorer to save your pose file by clicking on the `...` button.

> ❗️ **Note: Anamnesis <u>cannot</u> save files in the `.cma`, `.json`, or `.dat` formats for use in Concept Matrix or in-game. You <u>will not</u> be able to load `.chara` files in Concept Matrix.**

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<sup>↑ _[back to top](#table-of-contents)</sup>_