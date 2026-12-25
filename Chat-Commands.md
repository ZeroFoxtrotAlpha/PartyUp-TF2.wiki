Type these in game chat. Every command also works in the console as `party <command>`, for example `party ready`.

| Command | What it does |
|---|---|
| `/p <message>` | Party chat |
| `/p help` | List every command |
| `/p accept` / `/p leave` | Join the party you were invited to / leave |
| `/p stay` / `/p follow` | Stop / start following the leader (`/p follow` also retries) |
| `/p sync` | Get the mods the leader's match needs, then join |
| `/p find [map or mode]` / `/p servers` | Leader: join the busiest server with room for the party / list them all |
| `/p ready` / `/p unready` | Mark yourself ready / take it back |
| `/p host` / `/p host stop` | Leader: host a private match over Steam P2P / stop |
| `/p switch` | Switch teams in a private match lobby |
| `/p back` | Rejoin the match (members: the leader's; leader: your last one, and the party follows) |
| `/p rejoin` | Rejoin your last party (PartyUp never rejoins by itself) |
| `/p invite` | Open Invite Friends |
| `/p inviterecent` | Invite everyone from your last party (also `/p invitelast`) |
| `/p q <1-8>` | Quick chat: Ready!, Need help!, Titan ready., On my way., Regroup!, ... |
| `/p voice` | Open Voice Chat. `/p voice off/push/always/mute` changes the mode |
| `/p letin` | Let in whoever asked to join from Discord |
| `/p jam <link>` | Share a Spotify Jam link |
| `/p lead <name>` | Leader: hand leadership to another member |
| `/p kick <name>` | Leader: remove someone |
| `/p name <name>` | Leader: name the party |
| `/p mute <name>` / `/p unmute <name>` | Hide someone's party chat (saved) |
| `/p block <name>` / `/p unblock <name>` | No invites or party chat from someone (saved) |
| `/p fav <name>` / `/p unfav <name>` | Favorites (saved) |
| `/p dnd on/off/favorites` | Do Not Disturb |
| `/p private on/off` | Invite-only party |
| `/p delay <0-30>` | Warning seconds before following the leader out of a match |
| `/p sounds on/off` | Sounds for party chat and notices |
| `/p compact on/off` | Keep party notices out of chat |
| `/p streamer on/off` | Hide friends' names on screen |
| `/p colorblind on/off` | Colorblind-friendly party colors |
| `/p settings` | Open Party Settings |
| `/p manager` | Open the PartyUp Manager |
| `/p netcheck` | Check that you're online and the Steam relay works |
| `/p diag` | Diagnostics for bug reports |
| `/p update` | Check GitHub for a newer PartyUp |
| `/p keys` | Open the Key Bindings page |

## Key bindings
The game's own **Mouse/Keyboard Bindings** page has a **PartyUp** section at the bottom: the Party page, quick chat, party chat, push to talk, mute, ping, ready up and rejoin. The keys also work in the lobby and in menus.

![Key Bindings](https://raw.githubusercontent.com/ZeroFoxtrotAlpha/PartyUp-TF2/main/docs/images/1.7/key-bindings.jpg)

Any other party command can go on a key from the console (`~`), for example:

```
bind F7 "party q 1"
bind F8 "party menu"
```
