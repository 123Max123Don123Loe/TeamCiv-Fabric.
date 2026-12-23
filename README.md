# Teams and Civilizations (Fabric 1.21.11)

## Build the jar
Easiest: create a GitHub repository, upload everything in this folder (including `.github`),
open the Actions tab, wait for "build", and download `mod-jar`.

On your PC: install Java 21 and Gradle 9.2.1, then run `gradle build`. The jar is in `build/libs`.
Use the jar without "-sources" in its name.

## Install
Put the jar and Fabric API in the server's `mods` folder. Players don't need to install it
on a multiplayer server. For singleplayer, put both in your own `mods` folder.

## Commands
/team create|rename <name>, disband, invite <player>, join, accept, deny, leave, kick <member>,
transfer|promote|demote <member>, permission add|remove <permission>, info, list, prefix <text>,
pvp, ally add|remove <team>, enemy add|remove <team>, sethome, home, delhome,
setwarp|warp|delwarp <name>, echest

/team civ create <name>, invite <player>, join <name>, leave, kick <member>, disband, info, list, chat <message>

/tc <message>, /ac <message>, /invites enable|disable
/teamadmin (/ta): reload, about, disband <team>, join <player> <team>, echest <team>

## Civilization rules
- The team needs 5 players, and only its owner can create the civ and owns it.
- The 5-player team stays. Extra players join the civ only, with no limit, by invite.
- One civ per player. Transferring team ownership transfers the civ too.

Settings are in `teamciv-config.json` in the world folder.
