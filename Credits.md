PartyUp and the PartyUp Manager are designed, built and maintained by **David Vernon** ([ZeroFoxtrotAlpha](https://github.com/ZeroFoxtrotAlpha)). Development is AI-assisted, given the size of the project.

PartyUp is [open source](https://github.com/ZeroFoxtrotAlpha/PartyUp-TF2), under the [MIT License](https://github.com/ZeroFoxtrotAlpha/PartyUp-TF2/blob/main/LICENSE).

## The code
| Part | Lines | Characters |
|---|---:|---:|
| PartyUp Manager | 8,562 | 388,049 |
| Game scripts | 8,211 | 266,586 |
| Menu layouts | 6,804 | 127,080 |
| Plugin and Steam helper | 6,588 | 269,420 |
| **Total** | **30,165** | **1,051,135** |

Counted in version 1.7.0, with blank lines and comments. Without blank lines it's 27,876. Two scripts aren't counted, because they take the place of files from Northstar and the game. Documentation, fonts and lock files aren't either.

The PartyUp Manager, the plugin and the Steam helper are written in Rust, and the game scripts in Squirrel. How it fits together is under [[Building from Source]].

## Built with
- [Northstar](https://northstar.tf/), which makes all of this possible. PartyUp's lobby menu is a changed copy of Northstar's (MIT).
- [rrplug](https://crates.io/crates/rrplug) for the plugin, Valve's Steamworks for Steam, and the [Opus](https://opus-codec.org) codec for voice chat.
- [Barlow](https://github.com/jpt/barlow) and [Chakra Petch](https://github.com/cadsondemak/Chakra-Petch) (SIL Open Font License), and [Lucide](https://lucide.dev) icons (ISC).

Not affiliated with Respawn, EA, Valve or the Northstar team.
