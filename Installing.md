> **FlightCore can't install PartyUp.** FlightCore refuses every mod that contains a plugin (a `.dll`), and PartyUp needs one to talk to Steam. Install it one of the ways below, then keep launching from FlightCore as usual.

## Option 1: the PartyUp Manager (easiest)
1. Download `PartyUp-Manager-<version>.exe` from the [newest manager release](https://github.com/ZeroFoxtrotAlpha/PartyUp-TF2/releases/tag/manager-0.1.0).
2. Run it. If PartyUp isn't installed, it installs the newest build on your channel (Stable unless you change it), and offers to close Titanfall 2 first.
3. If Windows says *"Windows protected your PC"*, click **More info → Run anyway**. The manager isn't code-signed; its source is on the [`manager-stable`](https://github.com/ZeroFoxtrotAlpha/PartyUp-TF2/tree/manager-stable/installer) branch.

The manager's tabs:
- **Home:** your Titanfall 2 folder, installed version, channel, **Install / Update / Repair**, **Launch Northstar**
- **Versions:** the newest build on every channel, with what's new
- **Tools:** PartyUp and log folders, install from a zip, restore the previous version, change the folder, manager update track, uninstall
- **Labs & bug reports:** make a bug report zip and leave Labs

Every install keeps a backup of the version you had and puts it back if anything fails.

## Option 2: r2modman or Thunderstore Mod Manager
Pick **Northstar**, search for **PartyUp**, and install.

## Option 3: by hand
1. Download `PartyUp-<version>.zip` from [Releases](https://github.com/ZeroFoxtrotAlpha/PartyUp-TF2/releases/latest).
2. Extract it into `Titanfall2\R2Northstar\packages\zerofoxtrotalpha-PartyUp-<version>\`
3. `manifest.json` must sit directly inside that folder. Delete any older `zerofoxtrotalpha-PartyUp-*` folder.

## Updating
Use **Update** in the manager, or repeat the by-hand steps with the new zip. Everyone in a party should run the same version; PartyUp warns when versions differ.

## Uninstall
Use **Tools → Uninstall PartyUp** in the manager, or delete the `zerofoxtrotalpha-PartyUp-*` folder from `R2Northstar\packages\`.
