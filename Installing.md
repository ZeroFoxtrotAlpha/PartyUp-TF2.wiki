> **FlightCore can't install PartyUp.** FlightCore refuses every mod that contains a plugin (a `.dll`), and PartyUp needs one to talk to Steam. Install it one of the ways below. You can keep launching from FlightCore if you like.

## Option 1: the PartyUp Manager (easiest)
1. Download `PartyUp-Manager-0.3.0.exe` from [Manager 0.3.0](https://github.com/ZeroFoxtrotAlpha/PartyUp-TF2/releases/tag/manager-0.3.0).
2. Run it and click **Install Everything**. It installs what's missing: Northstar and PartyUp.
3. If Windows says *"Windows protected your PC"*, click **More info → Run anyway**. The manager isn't code-signed; its source is in [`installer/`](https://github.com/ZeroFoxtrotAlpha/PartyUp-TF2/tree/main/installer).

What each page of the manager does is under [[PartyUp Manager]].

Every install keeps a backup of the PartyUp version you had and puts it back if anything fails.

## Option 2: r2modman or Thunderstore Mod Manager
Pick **Northstar**, search for **PartyUp**, and install. Thunderstore only has stable releases. After each update, PartyUp isn't listed there until a moderator approves it, so use the PartyUp Manager in the meantime.

## Option 3: by hand
1. Download `PartyUp-<version>.zip` from [Releases](https://github.com/ZeroFoxtrotAlpha/PartyUp-TF2/releases/latest).
2. Extract it into `Titanfall2\R2Northstar\packages\zerofoxtrotalpha-PartyUp-<version>\`
3. `manifest.json` must sit directly inside that folder. Delete any older `zerofoxtrotalpha-PartyUp-*` folder.

## Updating
Use **Update Everything** on the manager's Home, or repeat the by-hand steps with the new zip. Everyone in a party should run the same version; PartyUp warns when versions differ.

An older manager updates itself to 0.3.0 from Home.

## Going back to an older version
In the manager, **Versions** has **Downgrade** next to every older release, and **Tools → Go Back to the Backup** returns to the version you had before the last install.

## Uninstall
Use **Tools → Uninstall PartyUp** in the manager, or delete the `zerofoxtrotalpha-PartyUp-*` folder from `R2Northstar\packages\`. If you picked **PartyUp Only** under Discord Status, pick another choice before you delete the folder by hand, to get Northstar's own status back. The manager does that for you.
