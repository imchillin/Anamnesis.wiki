With Anamnesis, you can now automatically change a wide variety of entities into extra Actors instead of having to bring extra players along. 

Please note that it is not possible to simply generate actors; an entity must already exist within the current world space in order to be used. The closest to 'creating' an actor for use is via summoning a pet or companion.

# Table of Contents
* [Using a Summoner Pet](#using-a-summoner-pet)
    - [Preparing Your Pet](#preparing-your-pet)
    - [Changing Your Pet](#changing-your-pet)
    - [Drawing Your Pet's Weapon](#drawing-your-pets-weapon)
* [Using a Housing NPC or Mannequins](#using-a-housing-npc-or-mannequins)
* [Using a Chocobo](#using-a-chocobo)
* [Using a Squadron Member](#using-a-squadron-member)
* [Limitations](#limitations)
    - [Minions](#minions)
    - [Outdoor Retainers](#outdoor-retainers)

## Using a Summoner Pet
Summoner pets are an easy and more readily available option when changing another entity into an editable Actor. However, it is usually better if a Carbuncle is used, as Primal-Egis changed into editable Actors tend to have incorrect scaling and will more often than not float, requiring Y-axis changes to put them on the ground correctly. The easiest way is to remove the Summoner/Scholar job stone, and using the Arcanist Carbuncles.

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<sup>↑ _[back to top](#table-of-contents)</sup>_

### Preparing Your Pet

To change your Summoner pet egi into a Carbuncle, you can use a combination of the following in-game chat commands (as found on [the Lodestone](https://eu.finalfantasyxiv.com/lodestone/playguide/db/text_command/8230653789c/)). Please note you will need to have done the quest [An Egi by Any Other Name](https://ffxiv.gamerescape.com/wiki/An_Egi_by_Any_Other_Name): 

`/egiglamour "egi name" "glamour"`

<table><tr><th>Valid Egi Names</th><th>Valid Glamours</th></tr><tr><td>Garuda-Egi</td><td>Emerald Carbuncle</td></tr><tr><td>Titan-Egi</td><td>Topaz Carbuncle</td></tr><tr><td>Ifrit-Egi</td><td>Ruby Carbuncle</td></tr></table>

>**Example:**  
> `/egiglamour "Garuda-Egi" "Ruby Carbuncle"`  
This will glamour your Garuda-Egi as a Ruby Carbuncle. Not specifying the glamour (in this example, Ruby Carbuncle), the Egi glamour will be reset.

Generally speaking, if you have unlocked Arcanist for the sole purpose of using a Carbuncle, you will only need to get to level 4 to unlock the first Summon ability, which will be Emerald Carbuncle by default, and therefore will need no further modification. All three Carbuncle varieties will work.

At this stage it is advised that you do not use a Scholar pet for the same reason as using a Primal-egi.

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<sup>↑ _[back to top](#table-of-contents)</sup>_

### Changing your pet

To change your pet into an editable Actor, simply select them as a new Actor by pressing the (+) button in the top-left of the tool. From here, you can [load an appearance onto them directly](https://github.com/imchillin/Anamnesis/wiki/Loading-and-Saving-Character-Files) as if they were a player.

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<sup>↑ _[back to top](#table-of-contents)</sup>_

### Drawing Your Pet's Weapon

<strike>Summoner Pets are unique in that they are able to equip and draw weapons, albeit with a few extra steps than a regular player entity.</strike>

<strike>This can be achieved by targeting a source that can be attacked (including training dummies), using Sic on your pet, then immediately using Heel to prevent them from landing a hit. This will force them to draw their weapon and return to you, allowing them to be posed with their weapon out.</strike>

Due to changes brought about in Patch 6.0, old methods of drawing Carbuncle weapons will no longer work as Sic is no longer a useable skill. Instead, please see [**Asgard's Animation FAQ**](https://github.com/imchillin/Anamnesis/wiki/Animation-FAQ) for an alternative method, which can be used on all actors.

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<sup>↑ _[back to top](#table-of-contents)</sup>_

## Using a Housing NPC or Mannequins

As with Carbuncles, simply select the target housing NPC or mannequin as a new Actor by pressing the (+) button in the top-left of the tool and [load an appearance](https://github.com/imchillin/Anamnesis/wiki/Loading-and-Saving-Character-Files) onto them.

Outdoor retainers are handled differently; you can read more about them [here](#outdoor-retainers).

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<sup>↑ _[back to top](#table-of-contents)</sup>_

## Using a Chocobo

Chocobos can be used in much the same was as Carbuncles, but with a few extra quirks. They will need to have their scale reset to 1 on each axis, which can be done on any of the posing tabs. From here, as with other stand-ins, you can [load an appearance](https://github.com/imchillin/Anamnesis/wiki/Loading-and-Saving-Character-Files) onto them directly.

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<sup>↑ _[back to top](#table-of-contents)</sup>_

## Using a Squadron Member

Squadron members are flagged as Players by default, so they are ready to be edited and posed as needed.

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<sup>↑ _[back to top](#table-of-contents)</sup>_

## Limitations

### Minions
Minion entities cannot be turned into editable NPCs at this time, and attempts to change them as such may result in unwanted effects including but not limited to Anamnesis not working, or the Final Fantasy XIV process crashing. 

This does not apply in the case of using prop mods loaded onto minions. This is covered further in the [[Using Props]] page.

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<sup>↑ _[back to top](#table-of-contents)</sup>_

### Outdoor Retainers
Outdoor Retainer selection occasionally gets lost when entering GPose due to how the game copies entities when going into GPose. To mitigate this, you will need to unpin them, and then repin them as you would a regular retainer. They will retain any appearances loaded onto them.

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<sup>↑ _[back to top](#table-of-contents)</sup>_