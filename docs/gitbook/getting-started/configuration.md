---
description: "Find the YAML files and choose world, infection, combat, clan, and language settings."
---

# Configuration

## Files

Files are generated in `plugins/BeastWereWolfs/` after startup.

| File | Settings |
| --- | --- |
| `config.yml` | Worlds, moon, infection, maturity, transformation, combat, tracking, clans, language, and storage |
| `items.yml` | Definitions, recipes, ring effects and charges, and native ring positions |
| `ItemLanguage.yml` | Item display names and lore |
| `Lang/<locale>.yml` | Chat messages, commands, moon phases, and Field Book text |

Edit YAML with spaces and preserve the original key casing. Use `/bww reload` for gameplay configuration. A rejected reload preserves the previous settings. Storage type and connection changes require a server restart. [Storage and Migration](../storage-and-migration.md)

## Choose where the curse applies

`Gameplay.DisabledWorlds` disables gameplay in the named worlds. `Moon.DisabledWorlds` excludes worlds from the lunar cycle. Default lunar effects apply in normal worlds. `Moon.FullMoonOnly` defaults to `true`, `Moon.RequireSky` to `true`, and `Moon.FirstNightDelay` to `true`.

```yaml
Gameplay:
  DisabledWorlds:
    - spawn_world
Moon:
  FullMoonOnly: true
  RequireSky: true
  FirstNightDelay: true
```

Update these keys in the existing sections. Moon phases use world time. Use `Moon.PhaseRolloverTick` to change when the phase advances, with `0` for dawn and `18000` for midnight. `Moon.DuskSound` and `Moon.DawnSound` accept sound keys. Empty values leave the notices text-only.

## Tune progression and balance

- `Infection` sets bite and intention chances, nighttime rules, clan inheritance, potion restrictions, and Wolfsbane effects.
- `Maturity` sets the level requirements for infection intent, scent tracking, and manual shifting.
- `Transformation` sets the manual cooldown and duration, plus armor, tool, and gear relocation policies.
- `Combat` sets damage, defense, diet, kill healing, and optional wolf and alpha health bonuses.
- `Clans.Enabled` and `Clans.AlphaEnabled` control clans and leadership separately.
- `Gameplay.AutoCureDays` defaults to `0`. Set a positive number to cure offline accounts after that many days without activity. `AutoCureAlphaOnly` restricts the sweep to alphas.
- `Economy.ShopsEnabled` defaults to `false`. Set `Economy.ShopPrice` for the general sign-shop price and `Economy.ShopPrices.<DefinitionKey>` to override a single item. A price of zero makes that item free.

## Change server text

Set `Language` to `en-US`, `de-DE`, or `fr-FR`. German and French fall back to English for any missing message. Edit item names and descriptions separately in `ItemLanguage.yml`. Keep tokens such as `{Charges}` in any lore line that needs a live value.
