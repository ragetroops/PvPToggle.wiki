Welcome to the PvPToggle wiki!

| Command | Permission | Comment |
| --- | --- | --- |
| /pvp | *none* | Toggles pvp like clicking on the swords. |
/tpvp `<player>` | pvp.switch | Toggles `<player>`'s pvp. |
/fpvp `<player>` |  pvp.force | Toggles `<player>`'s pvp between `forced` and `normal`. |
||| Will be disabled on reconnect. |
/fpvp `[*\|all]` | pvp.force | Enables forced pvp global. |
||| Can not be disabled via reconnecting. |
/fpvp `[*off\|alloff]` |  pvp.force | Disables forced pvp global. |
| /team `<color>` | *none* | Changes teamcolor like clicking on the colored shields. |
| /tteam `<player>` `<color>` | pvp.teamswitch | Changes `<player>`'s team to `<color>`. |
| /fteam `<player>` | pvp.teamforce | Toggles if `<player>` can change his team. |
||| Will be disabled on reconnect. |
| /fteam `[*\|all]` | pvp.teamforce | Noone can change team. |
||| Can not be disabled via reconnecting. |
||| If ssc is not enabled connecting players will always be white. |
| /fteam `[*off\|alloff]` |  pvp.force | Teams can be changed again. |

| Config Option | Comment |
| --- | --- |
| ForcePvPOnBloodMoon | Forces all player's PvP to be enabled during blood moons. |
|| Can not be disabled via reconnecting. |
| antiPvPRegions | Regions where PvP is turned off for all players. |
| autoForceTeams | Server is in `/fteam *` mode by default. |
| saveTeamsToDB | If ssc is enabled everyone gets his team from last disconnect. |
|| This adds a new table to the database, so playerdata is not altered in any way. |

