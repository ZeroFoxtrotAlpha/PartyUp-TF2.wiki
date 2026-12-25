Since 1.6.0, the party leader can host a private match for the party over **native Steam P2P** (the Steam relay). Nobody needs port forwarding or router settings, nobody sees anyone's IP, and only party members can get in.

## Hosting
1. Everyone in the party installs the same PartyUp version.
2. Members press **I'm Ready** on the Party page (or `/p ready`).
3. The leader presses **Private Match** in the lobby, **Host Private Match** on the Party page, or types `/p host`.
4. Members are pulled into the match automatically.

**Stop Hosting** (or `/p host stop`) turns the relay off and puts your server settings back. Hosting also turns off by itself when your private match closes or you go to a public server.

## Ready up
Until every member is ready, the leader's **Server Browser** and **Private Match** buttons are greyed out. Clicking one shows who isn't ready. The lobby's **Party** button shows **Party (2/3 Ready)** or **Party (All Ready)**. Ready resets each time the leader takes the party to a server.

Only the leader can start: members' **Private Match** and **Server Browser** buttons say **The party leader starts**.

## Your loadouts come with you
Relay members join the host's server without Northstar's sign-in, which would normally start them on default level-1 loadouts. PartyUp remembers your pilot and titan loadouts while you're in your own lobby, and sends them to the host's server when you join and after every map change. Your gear works with progression on. If something can't be used (for example, another mod's item the host doesn't have), PartyUp tells you which item and why.

Open your own lobby once before joining, so PartyUp has seen your loadouts. In the private lobby, party chat shows progress (**Sending your loadouts to the host...**, then **Your loadouts are ready for this match**), and your loadout menus update a moment later.

## Rejoining
- **Members:** if you're not in the leader's match, the Party page shows **>> Rejoin <leader>'s Match <<**.
- **Leader:** for 15 minutes after leaving a match, the Party page shows **>> Rejoin <server> <<**, and the party follows you back. If it was your own private match (which closes when the host leaves), the button says **host it again** and starts a new one; that needs everyone ready.
- Members who were in your last hosted match don't need to ready up again for **Rejoin**.
- `/p back` does the same from chat.

## Chat in a private match
In the private match lobby, the chat box is the match's own chat. Party chat is `/p <message>`.

## Known issues in 1.6.1
**In the private match lobby** (the ready room before the match starts), fixed in [[1.7 Labs|New in Labs]]:
- Party chat doesn't work.
- The Party page won't open, so you can't invite anyone from there. Invite everyone before the leader starts the private match.
- Picking a team does nothing.

**After a mode without teams** (Free for All, Gun Game, Sticks and Stones), opening the **Scoreboard** tab on the post-game screen drops you to the main menu, and as host it ends the match for everyone. It's a Northstar bug; skip that tab after those modes. Fixed in 1.7.0-labs.5.

**Capture the Flag on a map without flags,** like many custom maps, can end the match for everyone at the first kill. Fixed in 1.7.0-labs.5, on the PC that hosts.

## If a join fails
- **Party → More → Check My Network** (`/p netcheck`) checks that you're online and the Steam relay is available.
- **Party → More → Diagnostics** (`/p diag`) shows relay packet counts. Include them in your bug report.
