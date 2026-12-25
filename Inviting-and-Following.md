## Inviting friends
- **Invite Friends** in the lobby menu, or in the private match lobby, opens Steam's own friend picker over the game.
- **Invite Friends** on the Party page has the full list. Whoever is in Titanfall 2 and people you've played with lately are at the top. Type in the search box to find someone, and click them to invite them.

If you're not in a party yet, one is created. Your friend accepts from Steam, from the invite that comes up in the lobby, or with `/p accept`.

## Inviting your last party
- **Invite Your Last Party** is at the bottom of Invite Friends, and under **Recent Players** on the Party page. `/p inviterecent` does the same from chat.
- **Show: Recent Players** in Invite Friends lists only people you've played with, including those who aren't Steam friends.

**Private Party** in Party Settings makes the party invite-only. When it's off, your Steam friends can join you from Steam.

## Joining from Discord
While you're in a party, friends who have the game open with PartyUp can ask to join from your Discord status. You get a notice, and **Let (name) In** on the Party page (or `/p letin`).

## Following the leader
The leader is whoever created the party, or whoever it was handed to with **Make Party Leader** or `/p lead <name>`. Whenever the leader joins a server, members join it too:
- On public servers, members wait a few seconds for the leader to finish joining, so both sign-ins don't collide.
- Members in the middle of a match get a countdown first (8 seconds by default; set it with **Follow Countdown** or `/p delay <0-30>`).
- If the server is full, members wait and join as slots open.
- PartyUp follows the exact server, and falls back to the server name when it can't tell two servers apart.
- `/p stay` stops following; `/p follow` turns it back on and retries.

Following pauses when you leave the leader's server yourself, after 3 failed joins, and right after the leader changes. If the leader moves again while you're joining, you follow them to the new server.

## Finding a server together
**Find a Server** on the Party page joins the busiest one with room for the whole party. **Browse Servers** lists them all, and shows who in your party would need mods. `/p find <map or mode>` looks for something in particular.

![Servers](https://raw.githubusercontent.com/ZeroFoxtrotAlpha/PartyUp-TF2/main/docs/images/1.7/servers.jpg)

## Servers with mods
If a server needs mods you don't have, **Sync and Join** gets them from Thunderstore, turns them on and joins. It asks first. The game doesn't restart, and you stay in the party. The others see who's missing what. A mod with a plugin still needs a restart.

## Party chat
- **Lobby:** the chat box at the bottom is party chat, in the private match lobby too.
- **In a match:** type `/p your message` in normal chat, or use the **Party Chat** key. Only your party sees it.
- **Quick Chat** sends one of eight lines, from the Party page or its own key.

## Drops and rejoining
- **Dropped** (connection lost, a script error, a server crash): PartyUp puts you back on the leader's server.
- **Kicked or banned:** you aren't pulled back. Press **Rejoin the Leader's Match** when you're ready.
- **You left on purpose:** you aren't pulled back, and you're un-readied. Ready up or press **Rejoin the Leader's Match** to go back.
- **The match closed** (the server shut down): you follow the leader to their next server.
- **After a crash or restart,** PartyUp never joins a party or server on its own. Use **Rejoin Last Party** (`/p rejoin`) and **Rejoin the Leader's Match** (`/p back`).
