> **FlightCore can't install PartyUp.** FlightCore refuses every mod that contains a plugin (a `.dll`), and PartyUp needs one to talk to Steam. Install it one of the ways below. You can keep launching from FlightCore if you like.

## Option 1: the PartyUp Manager (easiest)
1. Download `PartyUp-Manager-0.2.1.exe` from [Manager 0.2.1](https://github.com/ZeroFoxtrotAlpha/PartyUp-TF2/releases/tag/manager-0.2.1).
2. Run it. On first run it installs what's missing: Northstar and PartyUp (newest build on your channel, Stable unless you change it). It offers to close Titanfall 2 first if it's open.
3. If Windows says *"Windows protected your PC"*, click **More info → Run anyway**. The manager isn't code-signed; its source is on the [`manager-stable`](https://github.com/ZeroFoxtrotAlpha/PartyUp-TF2/tree/manager-stable/installer) and [`manager-testing`](https://github.com/ZeroFoxtrotAlpha/PartyUp-TF2/tree/manager-testing/installer) branches.

What each page of the manager does is under [[PartyUp Manager]].

To get testing builds of the manager, set **Tools → Manager Updates** to **Testing**. Set it back to **Stable** to return to stable releases.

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
In the manager, **Versions → All Versions** has **Downgrade** next to every older release, and **Tools → Restore It** goes back to the version you had before the last install.

## Uninstall
Use **Tools → Uninstall PartyUp** in the manager, or delete the `zerofoxtrotalpha-PartyUp-*` folder from `R2Northstar\packages\`.
