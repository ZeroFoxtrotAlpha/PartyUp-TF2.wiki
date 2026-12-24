> **FlightCore can't install PartyUp.** FlightCore refuses every mod that contains a plugin (a `.dll`), and PartyUp needs one to talk to Steam. Install it one of the ways below. You can keep launching from FlightCore if you like.

## Option 1: the PartyUp Manager (easiest)
1. Download `PartyUp-Manager-<version>.exe`: the stable [Manager 0.1.0](https://github.com/ZeroFoxtrotAlpha/PartyUp-TF2/releases/tag/manager-0.1.0), or the testing [Manager 0.2.0 Testing 7](https://github.com/ZeroFoxtrotAlpha/PartyUp-TF2/releases/tag/manager-0.2.0-testing.7) described below.
2. Run it. On first run it installs what's missing: Northstar and PartyUp (newest build on your channel, Stable unless you change it). It offers to close Titanfall 2 first if it's open.
3. If Windows says *"Windows protected your PC"*, click **More info → Run anyway**. The manager isn't code-signed; its source is on the [`manager-stable`](https://github.com/ZeroFoxtrotAlpha/PartyUp-TF2/tree/manager-stable/installer) and [`manager-testing`](https://github.com/ZeroFoxtrotAlpha/PartyUp-TF2/tree/manager-testing/installer) branches.

### Manager 0.2.0 (testing)
- **Home** is a checklist of what PartyUp needs: **Steam**, **EA App**, **Titanfall 2**, **Northstar**, **PartyUp** and the **PartyUp Manager**, each marked OK, Missing or Update.
  - **Install Everything / Update Everything** installs or updates Northstar and PartyUp in one click, and updates the manager last (it restarts itself).
  - **Play** starts Steam and the EA app if they're closed, then Titanfall 2 with Northstar.
  - The manager doesn't install Steam, the EA app or the game. If Titanfall 2 isn't found, **Install in Steam** opens its Steam page.
- **Versions:** your **PartyUp Channel** (Stable, Beta, Alpha, Labs), the newest build on each channel, and **All Versions**, to install any release, older ones included.
- **Mods:** the mods installed in your Titanfall 2 folder and in each r2modman or Thunderstore Mod Manager profile, with version and on/off. Profiles can install PartyUp, **Launch** and open their folder.
- **Network:** **Check My Network**: can this PC host and join private matches.
- **Tools:**
  - **Folders:** choose the Titanfall 2 folder, and point the manager to `steam.exe` or `EADesktop.exe` if it can't find them.
  - **Northstar:** install, update or repair it on its own.
  - Plus the PartyUp and log folders, **Install from a Zip File**, restore the previous version, **Manager Updates** (Stable or Testing) and uninstall.
- **Labs & Bug Reports:** make a bug report zip, and leave Labs.

The manager updates itself, and removes older copies of itself from its folder when it starts (newer and channel-named copies are kept).

Planned for the manager ([roadmap](https://github.com/ZeroFoxtrotAlpha/PartyUp-TF2/blob/main/ROADMAP.md#partyup-manager)):
- **Player counts:** Northstar players online and servers up, on Home.
- **Servers tab:** populated servers (players, map, mode, ping) that you can start the game and join. Each shows the mods it needs, and once the Mods tab can install mods from Thunderstore, joining installs or updates the ones you're missing first.
- **Mod manager:** browse, install, update, turn on or off and remove Thunderstore mods.

To try it from the stable manager, set **Tools → Manager updates** to **Testing**. To go back, set it to **Stable**: Home then offers the stable manager.

### Manager 0.1.0 (stable)
**Home** has your folder, version, channel, **Install / Update / Repair** and **Launch Northstar**. **Versions** shows the newest build on each channel. **Tools** and **Labs & bug reports** are as above, without Folders and Northstar.

Every install keeps a backup of the PartyUp version you had and puts it back if anything fails.

## Option 2: r2modman or Thunderstore Mod Manager
Pick **Northstar**, search for **PartyUp**, and install. Thunderstore only has stable releases, and each update waits for a moderator's approval.

## Option 3: by hand
1. Download `PartyUp-<version>.zip` from [Releases](https://github.com/ZeroFoxtrotAlpha/PartyUp-TF2/releases/latest).
2. Extract it into `Titanfall2\R2Northstar\packages\zerofoxtrotalpha-PartyUp-<version>\`
3. `manifest.json` must sit directly inside that folder. Delete any older `zerofoxtrotalpha-PartyUp-*` folder.

## Updating
Use **Update Everything** (or **Update**) in the manager, or repeat the by-hand steps with the new zip. Everyone in a party should run the same version; PartyUp warns when versions differ.

## Going back to an older version
In Manager 0.2.0, **Versions → All Versions** has **Downgrade** next to every older release. In either manager, **Tools → Restore It** goes back to the version you had before the last install.

## Uninstall
Use **Tools → Uninstall PartyUp** in the manager, or delete the `zerofoxtrotalpha-PartyUp-*` folder from `R2Northstar\packages\`.
