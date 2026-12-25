| Problem | Fix |
|---|---|
| FlightCore: *"Plugin detected and install denied"* | Expected: FlightCore blocks every plugin mod. Use the manager, r2modman, or install by hand (see [[Installing]]). |
| Something from an older version: *"the Steam relay didn't open"*, party chat missing in the private match lobby, the Scoreboard tab closing the menus, or Capture the Flag ending at the first kill | Fixed in 1.7.0. Everyone in the party should update. |
| The game shows a script error and its menus don't load | One of your mods is broken or doesn't fit another one. The PartyUp Manager names it on Home, and lets you go back or switch it off. |
| Bullets don't hit someone in a private match | A mod that changes pilot models on the hosting PC can do that. Turn off its skin and model mods and try again. |
| Members can't follow because of mods | Pick **Sync and Join** on the Party page (`/p sync`). A mod that isn't on Thunderstore has to be installed by hand, and a mod with a plugin needs a game restart. |
| Members don't follow the leader | Press **Rejoin the Leader's Match**, or type `/p follow`: it turns following on and tries again. |
| *"Authentication Failed"* when following the leader | If a server is in the middle of a map change, PartyUp tries again by itself after a few seconds. |
| The leader's Server Browser is greyed out | Someone isn't ready. Click it to see who. See [[Private Matches]]. Members' buttons are locked: only the leader starts. |
| A private match join times out | Run `/p netcheck` on both PCs, then send `/p diag` from both with your bug report. |
| Wrong or default loadouts in a private match | Open your own lobby once, so PartyUp sees your loadouts, then rejoin. PartyUp names any item it couldn't apply. If they go back to the defaults when the match starts, that's a known problem in 1.7.0. The fix is planned for 1.7.1. |
| **Connect with Password** shows no box to type in | A known problem in 1.7.0: the box is hidden, but it should still take what you type. Type the password and press Enter, or join from the manager's **Servers** page, which asks for it. The fix is planned for 1.7.1. |
| The party can't hear you | Open **Voice Chat** on the Party page. Check the mode and the microphone, and use **Test Microphone**. Push to Talk needs a key: **Party Push to Talk** in Key Bindings. |
| Northstar's Discord status is gone | **PartyUp Only** under **Discord Status** in Party Settings turns it off. Pick another choice and restart the game. |
| Party page says Steam isn't available | Start Steam and sign in, or use **Play** in the PartyUp Manager, which starts Steam for you. You must own Titanfall 2 on Steam. |
| The manager says Steam or the EA app is missing, but it's installed | Point the manager to it: **Tools → Folders → Choose** for `steam.exe` or `EADesktop.exe`. |
| The manager can't install Northstar | If Titanfall 2 is in Program Files (common for EA app installs), Windows may block the write. Close the manager and run it as administrator (right-click → Run as administrator). |
| Your antivirus removes `PartyUpSteam.exe` | It's a new unsigned program. Allow it, or build it yourself (see [[Building from Source]]). |
| Shift+Tab doesn't open the Steam overlay | Steam only adds its overlay to games it starts itself. In Steam, open Titanfall 2 → Properties, set the launch option to `-northstar`, and press Play in Steam. Take it out again to play on the official servers. The manager's **Play** button is planned to do this in 1.8.0. |
| A script error mentions `partyup` | Open an [issue](https://github.com/ZeroFoxtrotAlpha/PartyUp-TF2/issues) with your newest log from `R2Northstar\logs\`. |

## Reporting a bug
1. In the manager, **Labs & Bug Reports → Make a Bug Report**, or type `/p diag` in game.
2. [Open an issue](https://github.com/ZeroFoxtrotAlpha/PartyUp-TF2/issues) with what happened, your PartyUp version, and the report or log.

## Limits
- Teams are chosen by the server, so a client-side mod can't put party members on the same team.
- **Sync and Join** can only get mods that are on Thunderstore. Mods with a plugin need a game restart.
- Markers and pings only show between party members on the same team.
- Up to 8 people per party.
