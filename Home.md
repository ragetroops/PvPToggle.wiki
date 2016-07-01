Welcome to the PvPToggle wiki!

| Command | Permission | Comment |
| --- | --- | --- |
| /pvp | *none* | Toggles pvp like clicking on the swords. |
/tpvp `<player>` | pvp.switch | Toggles `<player>`'s pvp. |
/fpvp `<player>` |  pvp.force | Toggles `<player>`'s pvp between `forced` and `normal`. |
||| Will be disabled on reconnect. |
/fpvp `[*|all]` | pvp.force | Enables forced pvp global. |
||| Can not be disabled via reconnecting. |
/fpvp `[*off|alloff]` |  pvp.force | Disables forced pvp global. |
| /team `<color>` | *none* | Changes teamcolor like clicking on the colored shields. |
| /tteam `<player>` `<color>` | pvp.teamswitch | Changes `<player>`'s team to `<color>`. |
| /fteam `<player>` | pvp.teamforce | Toggles if `<player>` can change his team. |
||| Will be disabled on reconnect. |
| /fteam `[*|all]` | pvp.teamforce | Noone can change team. |
||| Can not be disabled via reconnecting. |
||| If ssc is not enabled connecting players will always be white. |
| /fteam `[*off|alloff]` |  pvp.force | Teams can be changed again. |


| Config Option | Value | Comment |
| --- | --- | --- |
| ForcePvPOnBloodMoon | `true|false` | Forces all player's PvP to be enabled during blood moons. |
||| Can not be disabled via reconnecting. |
| EnableGemMechanics | `true|false` | Forces PvP if a player carries a Large Gem and disables all anti pvp regions |
||| Also Gems can't be trashed. |
| announceGemPickup | `true|false` | Announces who took, dropped or hides a Gem in his piggybank and safe.
| antiPvPRegions | `["region1", "region2", "regionX"]` | Regions where PvP is turned off for all players. |
| autoForceTeams | `true|false` | Server is in `/fteam *` mode by default. |
| autoForcePvP | `true|false` | Server is in `/fpvp *` mode by default. |