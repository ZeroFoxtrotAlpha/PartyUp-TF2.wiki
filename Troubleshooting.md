| Problem | Fix |
|---|---|
| FlightCore: *"Plugin detected and install denied"* | Expected: FlightCore blocks every plugin mod. Use the manager, r2modman, or install by hand (see [[Installing]]). |
| Following the leader to a public server fails with *"the Steam relay didn't open"* | The leader's private match hosting was still on. Fixed in [1.6.2-beta.1](https://github.com/ZeroFoxtrotAlpha/PartyUp-TF2/releases/tag/1.6.2-beta.1). On 1.6.1, the leader types `/p host stop` (or **Stop Hosting** on the Party page), then members press **Rejoin**. |
| *"Authentication Failed"* when following the leader | Fixed in 1.6.1 for the common case. If a server is mid map change, PartyUp retries on its own after a few seconds. |
| In the private match lobby, party chat doesn't work, the Party page won't open, or picking a team does nothing | Known in 1.6.1, fixed in 1.7 Labs. For now, invite everyone before the leader starts the private match. |
| Opening the Scoreboard tab after a match drops you to the main menu | A Northstar scoreboard bug after free-for-all modes (Gun Game, Sticks and Stones) in a private match. As host, it also ends the match for everyone. Skip the Scoreboard tab after those modes. Fixed in 1.7.0-labs.5. |
| Capture the Flag ends for everyone at the first kill | The map has no flags, like many custom maps. Play it on one of the game's own maps. Fixed in 1.7.0-labs.5, on the PC that hosts. |
| The game shows a script error and its menus don't load | One of your mods is broken or doesn't fit another one. Manager 0.3.0 (testing) names it on Home and lets you go back or switch it off. |
| Members can't follow to a server with a very long name (*"it isn't in the server list"*) | Fixed in 1.7.0-labs.4. On older versions, members join it from the server browser. |
| Northstar's Discord status is gone (1.7 Labs) | **PartyUp Only** under **Discord Status** in Party Settings turns it off. Pick another choice and restart the game. |
| Party page says Steam isn't available | Start Steam and sign in before launching Titanfall 2, or use **Play** in the PartyUp Manager, which starts Steam for you. You must own Titanfall 2 on Steam. |
| The manager says Steam or the EA app is missing, but it's installed | Point the manager to it: **Tools → Folders → Choose...** for `steam.exe` or `EADesktop.exe`. |
| The manager can't install Northstar | If Titanfall 2 is in Program Files (common for EA app installs), Windows may block the write. Close the manager and run it as administrator (right-click → Run as administrator). |
| Your antivirus removes `PartyUpSteam.exe` | It's a new unsigned program. Allow it, or build it yourself (see [[Building from Source]]). |
| Members don't follow the leader | If PartyUp says you're missing mods, install them, then press **Rejoin** or type `/p follow`. Otherwise just `/p follow`: it turns following on and retries. |
| The leader's Server Browser is greyed out | Someone isn't ready. Click it to see who, or check the party bar. See [[Private Matches]]. Members' buttons are locked: only the leader starts. |
| A private match join times out | Run `/p netcheck` on both PCs, then send `/p diag` from both with your bug report. |
| Wrong or default loadouts in a private match | Open your own lobby once (so PartyUp sees your loadouts), then rejoin. PartyUp names any item it couldn't apply. |
| Shift+Tab doesn't open the Steam overlay | Steam only adds its overlay to games it starts itself. Use PartyUp's Invite Friends instead. (Still open on the roadmap.) |
| A script error mentions `partyup` | Open an [issue](https://github.com/ZeroFoxtrotAlpha/PartyUp-TF2/issues) with your newest log from `R2Northstar\logs\`. |

## Reporting a bug
1. In the manager, **Labs & Bug Reports → Make a Bug Report**, or type `/p diag` in game.
2. [Open an issue](https://github.com/ZeroFoxtrotAlpha/PartyUp-TF2/issues) with what happened, your PartyUp version, and the report or log.

## Limits
- Teams are chosen by the server, so a client-side mod can't put party members on the same team.
- If the leader's server needs mods a member doesn't have, joining fails until they install them. In 1.7, **Sync and Join** does that. Mods with a plugin still need a game restart.
- Up to 8 people per party.
