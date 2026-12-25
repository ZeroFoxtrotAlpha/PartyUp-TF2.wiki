The party leader can host a private match for the party over **native Steam P2P** (the Steam relay). Nobody needs port forwarding or router settings, nobody sees anyone's IP, and only party members can get in.

## Hosting
1. Everyone in the party installs the same PartyUp version.
2. Members press **Ready Up** on the Party page (or `/p ready`).
3. The leader presses **Private Match** in the lobby, **Host Private Match** on the Party page, or types `/p host`.
4. Members are pulled into the match automatically.

**Host Private Match** also opens a private match you're already in to your party.

**Stop Hosting** (or `/p host stop`) ends it for the party. You stay in the match. Hosting also turns off by itself when your private match closes or you go to a public server.

## In the private match lobby
The chat box is party chat, and **Party** and **Invite Friends** are at the bottom. Party chat also shows on the map, mode and settings screens. **Switch Teams** is there too, and on the Party page.

![Private match lobby](https://raw.githubusercontent.com/ZeroFoxtrotAlpha/PartyUp-TF2/main/docs/images/1.7/private-lobby.jpg)

Only the leader can press **Start Match** or stop the countdown.

## Ready up
Until every member is ready, the leader's **Server Browser** and **Private Match** buttons are greyed out. Clicking one shows who isn't ready. The lobby's **Party** button shows **Party (2/3 Ready)** or **Party (All Ready)**. Ready resets each time the leader takes the party to a server.

Members who are AFK don't hold up the party. They join when they're back.

Only the leader can start a private match or open the server browser. Members' buttons are locked.

## Your loadouts come with you
Members join the host's PC without Northstar's sign-in, which would normally start them on level 1 loadouts. PartyUp remembers your pilot and Titan loadouts from your own lobby and sends them to the host. If something can't be used (for example, another mod's item the host doesn't have), PartyUp tells you which item and why.

Open your own lobby once before joining, so PartyUp has seen your loadouts. Party chat shows the progress.

**Known problem in 1.7.0:** members' loadouts can go back to the defaults when the match starts. The fix is planned for 1.7.1.

Changes you make to your loadouts in a private match are kept. They're saved to your own when you're back in your lobby.

## The leader's mods
The match runs with the leader's mods. If you don't have some of them, you can get them with **Sync and Join**, or join without them.

**Capture the Flag** works on maps without flags, like many custom maps: the hosting PC puts each team's flag where that team starts.

## Rejoining
- **Members:** if you're not in the leader's match, the Party page shows **Rejoin the Leader's Match**.
- **Leader:** for 15 minutes after leaving a match, the Party page shows **Rejoin Last Match**, and the party follows you back. If it was your own private match, which closes when you leave, it says **Host Last Match Again** and starts a new one.
- Whoever was in that match comes straight back. Anyone who joined the party since then has to ready up first.
- `/p back` does the same from chat.

## If a join fails
- **Party → Help and Tools → Network Check** (`/p netcheck`) checks that you're online and the Steam relay is available.
- **Party → Help and Tools → Diagnostics** (`/p diag`) shows what PartyUp sees. Include it in your bug report.
