---
description: "Understand the roles of BeastRPGArmory, BeastVampires, Vault, placeholders, and protection plugins."
---

# Integrations

## Beast ecosystem

**BeastLib** is required. Install its normal server runtime. [BeastLib downloads](https://modrinth.com/plugin/beastlib)

**BeastRPGArmory** owns the custom slots when installed. Its two ring slots accept genuine werewolf rings that pass the player's eligibility check. The standalone fallback uses the designated native inventory positions and offhand. [Rings and Gear](gameplay/rings-and-gear.md)

## Playing with BeastVampires

BeastVampires is optional. When both plugins are installed, wait for them to report ready before testing the combined gameplay.

| Interaction | What happens |
| --- | --- |
| Werewolf infection and wolf form | Established vampires cannot contract lycanthropy or shift into wolf form. Players in vampire Transition are also blocked by default. This Transition rule is controlled by `Infection.DisallowVampireTransition` in BeastWereWolfs. |
| Vampire Transition and turning | A player carrying the werewolf curse, including an infection before their first shift, cannot begin or complete vampire Transition or turn directly into a vampire. |
| Blood Trail Compass | Human hunters can track eligible vampires in the same world. Vampire tracking defaults to nighttime. |
| Warding Salt | An active ward blocks vampires from entering the marked space. Owners and authorized operators can remove it to restore passage. |

If a transformation is refused just after joining, wait for both profiles to load and try again. [Hunting and ward instructions](gameplay/hunting-and-wards.md) · [BeastVampires guide to playing with BeastWereWolfs](https://github.com/MrAxeTv/BeastVampires/blob/main/docs/gitbook/gameplay/beastwerewolfs.md)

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
