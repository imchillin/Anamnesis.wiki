This is a set of guidelines and updates for anyone wishing to contribute to the project. This will be updated as new features are implemented, or if any overhauls are done to existing systems.

Information on this page may or may not be of use to end users.

# Table of Contents
* [NPC Appearances](#npc-appearances)

## NPC Appearances

We've implemented a new NPC appearance system, so there are some changes from the old '[Monster List](https://docs.google.com/spreadsheets/d/1Z46RPHl0eLsK0gpWhuymefEbe6D15mtx4wbgf0NXSIo/edit#gid=666947796)' system.
1. NPC's are now split based on the game data: Battle NPC, Event NPC, Resident NPC, Mounts, Companions (Minions).
2. We now load all NPC appearances straight from the game, so no more changing equipment to get monsters to appear correctly.
3. NPC names are also loaded directly from the game where available (e.g. Resident NPCs, Mounts, and Companions)
4. NPC names are loaded from the [NpcNames.json document](https://github.com/imchillin/Anamnesis/blob/master/Anamnesis/Data/NpcNames.json) when they are not available in game data (e.g. Event NPCs, Battle NPCs).

### For editing the NpcNames document
The NpcNames document is a JSON list of NPC IDs to names, with some special formatting:
 - NpcId: The NPC is is in the format `[NpcType]:[RowKey]`, so `B:20` is Battle NPC #20, `E:72` is `Event NPC #72`

![](https://cdn.discordapp.com/attachments/766188258908045323/906420612002631730/npc_names.jpg)

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<sup>↑ _[back to top](#table-of-contents)</sup>_
