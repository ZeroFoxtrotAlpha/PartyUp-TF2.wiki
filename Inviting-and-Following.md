## Inviting friends
**Invite Friends** (in the lobby's Networks menu or on the Party page) opens your Steam friends list:
- Type in the **search box** to find someone.
- Order: playing Titanfall 2, online, in another game, away, offline. Use **Previous / Next** for more pages.
- Click a friend to send a Steam invite. If you're not in a party yet, one is created.

Your friend accepts from the Steam notification, from your name in their Steam friends list, or with `/p accept` in game. Recent players are marked in the list.

**Private Party** (a setting) makes the party invite-only. When it's off, friends of members can join without an invite.

## Following the leader
The leader is whoever created the party, or whoever it was handed to with `/p lead <name>`. Whenever the leader joins a server, members join it too:
- Members in the middle of a match get a warning first (8 seconds by default; set it with **Follow Warning** or `/p delay <0-30>`).
- PartyUp follows the exact server, and falls back to the server name when it can't tell two servers apart.
- If the server needs mods you don't have, PartyUp lists them instead of failing silently.
- `/p stay` stops following; `/p follow` turns it back on and retries.

Following pauses when you leave the leader's server yourself, after 3 failed joins, and right after the leader changes.

## Party chat
- **Lobby:** the chat box at the bottom is party chat. Its header shows the party and who's ready, for example `#Party (2/8) ALL READY`.
- **In a match:** type `/p your message` in normal chat. Only your party sees it.

## Auto-rejoin
After a crash or restart, PartyUp puts you back in the party you were in (within 15 minutes). Turn it off with the **Auto-Rejoin** setting.
