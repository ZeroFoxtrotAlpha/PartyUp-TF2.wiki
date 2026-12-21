| Problem | Fix |
|---|---|
| FlightCore: *"Plugin detected and install denied"* | Expected: FlightCore blocks every plugin mod. Use the manager, r2modman, or install by hand (see [[Installing]]). |
| Party page says Steam isn't available | Start Steam and sign in before launching Titanfall 2. You must own Titanfall 2 on Steam. |
| Your antivirus removes `PartyUpSteam.exe` | It's a new unsigned program. Allow it, or build it yourself (see [[Building from Source]]). |
| Members don't follow the leader | If PartyUp says you're missing mods, install them, then type `/p follow`. Otherwise just `/p follow`: it turns following on and retries. |
| The leader's Server Browser is greyed out | Someone isn't ready. Click it to see who, or check the party bar. See [[Private Matches]]. |
| A private match join times out | Run `/p netcheck` on both PCs, then send `/p diag` from both with your bug report. |
| Wrong or default loadouts in a private match | Open your own lobby once (so PartyUp sees your loadouts), then rejoin. PartyUp names any item it couldn't apply. |
| Shift+Tab doesn't open the Steam overlay | Steam only adds its overlay to games it starts itself. Use PartyUp's Invite Friends instead. (Fix planned for 1.8.) |
| A script error mentions `partyup` | Open an [issue](https://github.com/ZeroFoxtrotAlpha/PartyUp-TF2/issues) with your newest log from `R2Northstar\logs\`. |

## Reporting a bug
1. In the manager, **Labs & bug reports → Make a bug report**, or type `/p diag` in game.
2. [Open an issue](https://github.com/ZeroFoxtrotAlpha/PartyUp-TF2/issues) with what happened, your PartyUp version, and the report or log.

## Limits
- Teams are chosen by the server, so a client-side mod can't put party members on the same team.
- If the leader's server needs mods a member doesn't have, joining fails until they install them.
- Up to 8 people per party.
