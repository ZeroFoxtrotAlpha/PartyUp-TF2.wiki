## Inviting friends
**Invite Friends** (in the lobby's Networks menu or on the Party page) opens your Steam friends list:
- Type in the **search box** to find someone.
- Order: playing Titanfall 2, online, in another game, away, offline. Use **Previous / Next** for more pages.
- Click a friend to send a Steam invite. If you're not in a party yet, one is created.

Your friend accepts from the Steam notification, from your name in their Steam friends list, or with `/p accept` in game. Recent players are marked in the list.

## Inviting your last party
- **Recent: On** in Invite Friends shows only people you've partied with recently, including recent players who aren't Steam friends.
- **Invite All Recent** (in Invite Friends, or **People and Recent...** on the Party page) invites everyone from your last party at once. `/p inviterecent` does the same from chat.
- **People and Recent...** also has **Invite to Party** next to each recent player.

**Private Party** (a setting) makes the party invite-only. When it's off, friends of members can join without an invite.

## Following the leader
The leader is whoever created the party, or whoever it was handed to with `/p lead <name>`. Whenever the leader joins a server, members join it too:
- On public servers, members wait a few seconds for the leader to finish joining, so both sign-ins don't collide.
- Members in the middle of a match get a warning first (8 seconds by default; set it with **Follow Warning** or `/p delay <0-30>`).
- PartyUp follows the exact server, and falls back to the server name when it can't tell two servers apart.
- If the server needs mods you don't have, PartyUp lists them instead of failing silently. In [[1.7|New in Labs]], **Sync and Join** gets them for you.
- `/p stay` stops following; `/p follow` turns it back on and retries.

Following pauses when you leave the leader's server yourself, after 3 failed joins, and right after the leader changes. If the leader moves again while you're joining, you follow them to the new server.

## Party chat
- **Lobby:** the chat box at the bottom is party chat. Its header shows the party and who's ready, for example `#Party (2/8) ALL READY`.
- **In a match:** type `/p your message` in normal chat. Only your party sees it.

## Drops and rejoining
- **Dropped** (connection lost, a script error, a server crash): PartyUp puts you back on the leader's server.
- **Kicked, banned, or the server is full:** you aren't pulled back. Press **Rejoin** when you're ready.
- **You left on purpose:** you aren't pulled back, and you're un-readied. Ready up or press **Rejoin** to go back.
- **The match closed** (the server shut down): you follow the leader to their next server.
- **After a crash or restart,** PartyUp never joins a party or server on its own. Use **Rejoin Last Party** (`/p rejoin`) and **Rejoin** (`/p back`).
