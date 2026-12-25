Everything cross-compiles from Linux with Rust and mingw-w64:

```
rustup target add x86_64-pc-windows-gnu
# Ubuntu/WSL: sudo apt install mingw-w64
```

## How it fits together
Connecting to Steam inside Titanfall 2's own process freezes the menus, so Steam runs in a separate helper:

```
Squirrel scripts (menus, chat)  <->  PartyUp.dll (Northstar plugin)  <->  PartyUpSteam.exe  <->  Steam
```

- **`PartyUp.dll`** is loaded by Northstar, starts the helper and exposes `PartyUp_*` functions to the scripts.
- **`PartyUpSteam.exe`** holds the Steam connection. A party is a friends-only Steam lobby. It also carries private-match traffic over the Steam relay.
- **`steam_api64.dll`** is Valve's Steamworks runtime.

| Folder | What's in it |
|---|---|
| [`plugin/`](https://github.com/ZeroFoxtrotAlpha/PartyUp-TF2/tree/main/plugin) | Plugin and helper (Rust, [rrplug](https://crates.io/crates/rrplug)) |
| [`package/`](https://github.com/ZeroFoxtrotAlpha/PartyUp-TF2/tree/main/package) | The mod package: manifest, changelog, Squirrel scripts and menus |
| [`installer/`](https://github.com/ZeroFoxtrotAlpha/PartyUp-TF2/tree/main/installer) | The PartyUp Manager (Rust, eframe), released separately |

## Build the mod
1. `cargo build --release --target x86_64-pc-windows-gnu` in `plugin/`.
2. Copy `PartyUp.dll` to `package/plugins/` and `PartyUpSteam.exe` to `package/bin/`.
3. Put `steam_api64.dll` (Steamworks SDK, `redistributable_bin/win64`) in `package/bin/`.
4. Zip the *contents* of `package/`, so `manifest.json` is at the top of the zip.

## Build the manager
`cargo build --release --target x86_64-pc-windows-gnu` in `installer/`, then rename the exe to `PartyUp-Manager-<version>.exe`.

## Releasing
1. Raise the version in `package/manifest.json`, `mod.json`, `partyup_commands.nut` and `plugin/Cargo.toml`.
2. Add a `CHANGELOG.md` entry.
3. Release to a test channel first (labs, alpha or beta), and to stable only once it's been played. Create the GitHub release on the matching branch and attach `PartyUp-<tag>.zip` (see [[Release Channels]]).
