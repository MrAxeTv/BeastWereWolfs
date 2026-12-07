---
description: "Back up profiles and clan data, configure storage, and preview a legacy import."
---

# Storage and Migration

## Backups and storage

SQLite is the default. Stop the server cleanly, then back up the complete `plugins/BeastWereWolfs/` folder. This preserves `profiles.db`, user configuration, and any archive inputs you have staged. Keep a copy of the exact plugin version used with that backup.

MySQL is configurable under `Storage.Type` and `Storage.MySQL`. Test the connection and your restore procedure before changing production storage. The current build's persistent gameplay and restart verification used SQLite. A storage type change requires a restart and an explicit data transfer plan.

## Import old profiles

1. Back up the legacy data and the destination data.
2. Copy the archive into `plugins/BeastWereWolfs/import/` on the test server.
3. Run `/bww import preview`. Review unmapped identities, legacy clan mappings, and reported alpha candidates in the console.
4. Keep affected players offline during the application. When you accept the preview, run `/bww import apply`.
5. Recheck a sample of players' state, maturity, and clan membership before opening the server.

| Archive input | Expected relative path |
| --- | --- |
| Original Werewolf player records | `werewolves.yml` |
| Original hunter or clan data | `hunters.yml` or `clans.yml` |
| Successor individual player or clan files | `players/` or `clans/` |

The importer preserves existing profiles and can restore one reviewed legacy alpha assignment to an unoccupied clan when leadership is enabled. Old lore-only items require separate handling. A player with an unresolved identity is reported for review.
