## Foreword

First up, if you are running into issues with this, please come into Discord and let me know! I'll try to help out where I can to make sure this mod is running as it should do.

This isn't an exhaustive list, it's just some things which have come up through people asking questions!

## SP doesn't always load my save data?
The most common issue for this is that you have something overwriting your player data _after_ SP has restored it. Stuff such as `onPlayerRespawn.sqf` or Eden Respawn modules will overwrite your character when it deploys, and can cause issues.

You may be able to avoid this by using the following setting, which should prevent the respawn system overwriting player data:

IN `Description.EXT` add
`respawnOnStart = -1;`
