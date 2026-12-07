---
description: "Understand the roles of BeastRPGArmory, BeastVampires, Vault, placeholders, and protection plugins."
---

# Integrations

## Beast ecosystem

**BeastLib** is required. Install its normal server runtime. [BeastLib downloads](https://modrinth.com/plugin/beastlib)

**BeastRPGArmory** owns the custom slots when installed. Its two ring slots accept genuine werewolf rings that pass the player's eligibility check. The standalone fallback uses the designated native inventory positions and offhand. [Rings and Gear](gameplay/rings-and-gear.md)

**BeastVampires** provides vampire status for the Blood Trail Compass and Salt wards. The integration guards conflicts between vampire and werewolf progression. Wait for both plugins to report ready before testing it. [BeastVampires](https://github.com/MrAxeTv/BeastVampires)

## Optional server features

| Plugin | Use |
| --- | --- |
| Vault and an economy provider | Bounty contributions, payouts and paid shops |
| WorldGuard | Optional region checks, enabled separately under `Protection` |
| GriefPrevention | Optional claim checks, enabled separately under `Protection` |
| PvPManager | Optional combat checks, enabled separately under `Protection` |
| PlaceholderAPI | Registers `%beastwerewolfs_…%` placeholders |
| SkinsRestorer | Optional lookup for configured clan or alpha skins on Paper |

The checkpoints for Vault, land protection, and skin providers depend on your server's plugin versions and configuration. Test these integrations on a test server before enabling the policies in production. Skin swaps are opt-in under `Presentation.Skins.Enabled` and require Paper's profile support.

PlaceholderAPI fields include `state`, `clan`, `maturity`, `werewolf`, `infected`, `wolf_form`, `alpha`, `hunter_kills`, and `bounty_cents`. Use the full form, for example `%beastwerewolfs_maturity%`.
