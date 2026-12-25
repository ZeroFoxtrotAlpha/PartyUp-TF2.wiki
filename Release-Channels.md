PartyUp ships on four channels. Pick yours in the PartyUp Manager under **Versions → PartyUp Channel**. Beta, Alpha and Labs show up there while they have a test build that's newer than stable.

| Channel | Branch | What it is | Where it's released | Now |
|---|---|---|---|---|
| **Stable** | [`main`](https://github.com/ZeroFoxtrotAlpha/PartyUp-TF2/tree/main) | For everyone | GitHub "Latest" release and Thunderstore | [1.7.0](https://github.com/ZeroFoxtrotAlpha/PartyUp-TF2/releases/tag/1.7.0) |
| **Beta** | [`beta`](https://github.com/ZeroFoxtrotAlpha/PartyUp-TF2/tree/beta) | Should work, may have bugs | GitHub pre-release | Same as stable |
| **Alpha** | [`alpha`](https://github.com/ZeroFoxtrotAlpha/PartyUp-TF2/tree/alpha) | Newer features, lightly tested | GitHub pre-release | Same as stable |
| **Labs** | [`labs`](https://github.com/ZeroFoxtrotAlpha/PartyUp-TF2/tree/labs) | Experiments and invited playtests; may not work at all | GitHub pre-release, never Thunderstore | Same as stable |

Work moves upward: labs → alpha → beta → main. After a stable release, every branch is brought up to it, and a channel without a newer test build gives you the stable version.

On Thunderstore, PartyUp isn't listed between an update and a moderator's approval of it. The PartyUp Manager has new versions right away.

1.7 is the version that's maintained from here: fixes and small additions.

## Tags
- Stable: `1.7.0`. Pre-releases: `1.7.1-beta.1`, `1.7.1-alpha.1`, `1.7.1-labs.1`.
- Every release attaches `PartyUp-<tag>.zip`.

## The PartyUp Manager
The manager has its own releases, tagged `manager-<version>`:

| Track | Branch | Now |
|---|---|---|
| **Stable** | [`manager-stable`](https://github.com/ZeroFoxtrotAlpha/PartyUp-TF2/tree/manager-stable) | [Manager 0.3.0](https://github.com/ZeroFoxtrotAlpha/PartyUp-TF2/releases/tag/manager-0.3.0) |
| **Testing** | [`manager-testing`](https://github.com/ZeroFoxtrotAlpha/PartyUp-TF2/tree/manager-testing) | Same as stable |

Switch tracks with **Tools → Manager Updates**. See [[PartyUp Manager]].

Full details: [docs/branches.md](https://github.com/ZeroFoxtrotAlpha/PartyUp-TF2/blob/main/docs/branches.md).
