# PoE 3.28 (Mirage) — SSF HC Crafting Guide for the Target Gear Set

Per-item acquisition and crafting paths for the 11-item PoB target set (crit physical-spell
mines, armour/evasion hybrid). All modifier tiers, essence values, and bench crafts verified
against current 3.28 data (poewiki database / official patch notes), June 2026.

---

## Read this first — how the targets decode

Your screenshots are **PoB renders of perfect items**: with one exception every line is a
**max-rolled top-tier natural mod**. Life tiers were rebalanced upward in recent patches, so
values that look impossible are real (ring T1 life = 100–114, body T1 = 175–189, etc.).

| Decoding rule | What it means for you |
|---|---|
| Catalysts are baked into displayed numbers | Ring/amulet res and life values = T1 max × 1.20 quality. Apply 20% catalysts as the **last** step. |
| Some lines are merged displays | Helmet "+177 life" = T1 life (144) + hybrid armour/life (+33). The "+96 Armour" is the same hybrid's other half. |
| One line per item is a **bench craft** | Gloves "21% AR/EV + 14 life", body "8% Life / 8% Mana", wand/staff "15% / 23% Mine Throwing Speed", L-ring "17% increased Damage". |
| One mod is **impossible** | Staff "+3 to Level of all Spell Skill Gems" — caps at **+2** on staves. Build to +2 all spell / +3 phys spell instead. |
| Perfect rolls are mirror-tier | Treat "right mods at T1–T2, ~90% rolls" as the realistic SSF HC ceiling. Divines only polish what you've already hit. |
| Corruptions / eldritch implicits | All optional luxuries. In HC, never Vaal an item you can't replace. Eldritch ichors/embers (implicits) are **safe** to apply — corruption is not. |

### Cost / Effort legend (SSF terms)

- **Cost** = consumables burned: essences, lifeforce, alts/regals, divines (metamods = 2 div each), Hiveblood, gold.
  - `$` trivial · `$$` a few div + moderate mats · `$$$` heavy mats / multiple divines · `$$$$` league-long project
- **Effort** = farming + crafting time: `Low` (days) · `Med` (1–2 weeks of focused play) · `High` (multi-week grind) · `Extreme` (league project)

### Global prerequisites (do these before any crafting)

1. **Item levels:** ilvl **86** bases for body, shield, belt, boots (35% MS is i86). ilvl **85+** for helmet, gloves, amulet, rings (lightning T1 / evasion T1 need i84).
2. **Betrayal/Jun unveils** unlock four required bench crafts: `% increased Damage` (ring),
   `% Life / % Mana` (body), `% AR/EV + Life` (gloves), `Mine Throwing Speed` (weapons). Run Jun early; prioritize Research.
3. **Atlas:** spec Essences (anchor crafts) + Breach (Enthalpic base + Hiveblood) + Heist (Helical base) + Blight-in-Mirage (Cord Belt). Mirage zones can duplicate essence encounters.
4. **Genesis Tree (core, "fully grown"):** farm **Hiveblood** (Hives / Unstable Breaches / Hive Fortresses) + Lavish Wombgifts → birth **Foulborn Exalted/Regal/Augmentation Orbs** (they block low tiers — your "smart slams").
5. **Kingsmarch Recombinator (Isla, gold-fueled):** you pick which mods to attempt to merge. In SSF it consumes two real items — use it for **final assembly only**.
6. **Fossils:** mostly a trap for this set — Pristine = *No Defence mods*, Dense = *No Life mods*, and every armour piece needs both. Exceptions noted per item (Aetheric on weapons, Prismatic on jewellery).
7. **HC ordering:** Shield → Body → Boots → Helmet → Gloves → Belt → Weapons → Jewellery. Essence-anchored crafts stay wearable at every intermediate step.

---

## 1) R-Ring — Helical Ring
*Experimented base (3.23): 1 prefix / 4 suffixes, suffixes get 50% increased magnitudes in-game (PoB doesn't show this yet — your real ring reads higher).*

**Target mods:** T1 Life 100–114 (the only prefix) · suffixes: +13–16 all Attr · 15–16% all res · 46–48% Lightning (i84) · 31–35% Chaos — then 20% Prismatic Catalysts.

**Base acquisition:** Curio Displays in **Grand Heist** final rooms (lvl 81+ blueprints so ilvl ≥ 84). Stock 2–3 bases before crafting.

| Path | Cost | Effort | Steps |
|---|---|---|---|
| A. Harvest reforge loop | `$$` | Med | 1) Rare the base. 2) Spam **Reforge Lightning / Reforge Chaos** — with 4 suffix slots the hit-rate on res suffixes is unusually good. 3) When 3 suffixes are right, **bench-craft +% all Elemental Resistances** as the 4th if missing. 4) **Reforge keep suffixes** until T1 life. 5) Catalysts. |
| B. Recombinator assembly | `$$$` | High | 1) Make two Helicals with 2 desired T1 suffixes each (Path-A style). 2) Selective-recombine into one 4-suffix ring (keep Helical as result base). 3) Reforge-keep-suffixes for the life prefix. 4) Catalysts. |

**HC note:** even a 3-suffix version with bench all-res is a top-tier res ring — wear it mid-progression.

---

## 2) L-Ring — Enthalpic Ring
*3.27 Breach ring (Xoph/fire): "Cannot roll Modifiers of Non-Fire Damage Types" — the restriction prunes the mod pool and makes utility rolls **easier**. Flavour text is part of the base.*

**Target mods:** prefixes: T1 Evasion 151–170 (i84) · T1 Life 100–114 · *(3rd prefix = open or bench)* · suffixes: all Attr 13–16 · Int 51–55 · all res 15–16 → catalysts ×1.2. Sixth line **"17% increased Damage" = max bench craft (15–17)**.

**Base acquisition:** Breach bosses / wild Breach content (also pays your Hiveblood). Farm several.

| Path | Cost | Effort | Steps |
|---|---|---|---|
| A. Chaos/Harvest + bench | `$$` | Med | 1) Chaos spam or Reforge-Life/Defence on an i84+ base until Life + Evasion prefixes & 2 good suffixes. 2) Bench **% increased Damage**. 3) Prismatic Catalysts. |
| B. Recombine two halves | `$$$` | High | Donor 1: T1 Life + T1 Evasion. Donor 2: Int + all-Attr + all-res. Selective recombine, bench damage craft, catalysts. |

---

## 3) Amulet — Onyx (the most expensive jewellery piece)
**Target mods:** prefixes: **+1 all Skill Gems** ("Exalter's", natural, i75, very rare) · **+1 all Physical Skill Gems** ("Behemoth's", i75) · T1 Life 115–129 (→154 with catalyst) · suffixes: all Attr 33–35 (i85) · Crit Multi 35–38 · all res 17–18 (i85). Quality = **Fertile Catalyst** (Life/Mana ×1.2).

| Path | Cost | Effort | Steps |
|---|---|---|---|
| A. Scorn-anchor spam | `$$$` | High | 1) ilvl 85+ Onyx. 2) Spam **Deafening Essence of Scorn** (guarantees 35–41 multi — can beat natural T1). 3) Keep any result with one +1 gem prefix + life; Foulborn-Exalt the rest. 4) Catalysts. |
| B. Recombinator special | `$$$$` | Extreme | 1) Amulet A: alt-spam to bare "Exalter's +1 all gems". 2) Amulet B: "+1 phys gems + T1 life" via Scorn/alts. 3) Selective-recombine the prefixes together. 4) **Prefixes cannot be changed** (2 div) + **Reforge keep prefixes** loops for suffixes. 5) Catalysts. |
| C. Settle-for-90% | `$$` | Med | Drop the "+1 all gems" requirement: Scorn spam for "+1 phys + life + multi + res" is a fraction of the cost and ~most of the build value. Anoint as planned. |

**Fossil warning:** Fundamental (More Attribute) **blocks Critical mods** — don't use it here.

---

## 4) Belt — Cord Belt
*New 3.28 base: implicit "Can be Anointed" (oils → Soul of Steel). Drops **only** from Blight reward lanes that spawned Afarud monsters inside a Mirage. Needs ilvl 86.*

**Target mods:** prefixes: Armour 461–540 (i86) · Life 130–144 · Flask Life Recovery 35–40 · suffixes: Str 56–60 (i85) · Regen 96–128/s · Flask Duration 28–33.

| Path | Cost | Effort | Steps |
|---|---|---|---|
| A. Greed-anchor spam | `$$` | Med | 1) Take Blight wishes in Mirages until an i86 Cord Belt drops. 2) Spam **Deafening Essence of Greed** (guarantees 32–35% flask life recovery). 3) Keep 4-good-mod outcomes; bench Flask Duration if it's the gap; Foulborn-Exalt to finish. |
| B. Recombine halves | `$$$` | High | Prefix donor (Armour + Life) + suffix donor (Str / Regen / Duration) → selective recombine → reforge-keep to patch. Anoint last. |

**HC note:** a Stygian Vise with the same explicits is usually *better* in raw power (abyss jewel) — chase the Cord Belt only for the anoint implicit.

---

## 5) Boots — Wyvernscale (ilvl 86 mandatory — 35% MS)
**Target mods:** prefixes: Life 115–129 · AR/EV 92–100 · **35% MS (i86)** · suffixes: Fire 46–48 (i84) · Chaos 31–35 · Suppress 13–14 (i85).

| Path | Cost | Effort | Steps |
|---|---|---|---|
| A. Envy-anchor spam | `$$` | Med | 1) Base from 84+ maps or **"Wish for Swiftness"** stashes. 2) Spam **Deafening Essence of Envy** (locks 31–35 chaos res). 3) Keep MS + suppress hits; Foulborn-Exalt/bench the remainder (bench hybrid AR/EV+Life can stand in). |
| B. Recombine halves | `$$$` | High | Prefix boots (Life/AR-EV/MS) + suffix boots (Fire/Chaos/Suppress), each essence-made, then one selective merge. |
| C. Wish-gamble | `$` | Low–Med | Run "Wish for Swiftness" Mirages and bulk-identify. Realistic to find 4–5 of these mods dropped; bench the 6th. Best pure-budget option in SSF. |

---

## 6) Shield — Pinnacle Tower (craft this FIRST in HC)
**Target mods:** prefixes: Block 76–81 (i86) · Spell Block 14–15 · Life 145–159 · suffixes: **+2% all max res (i81)** · 51–60% reduced extra crit dmg taken · 8% phys DR (i86).

| Path | Cost | Effort | Steps |
|---|---|---|---|
| A. Loathing-anchor | `$$` | Med | 1) ilvl 86 base. 2) Spam **Deafening Essence of Loathing** (guarantees 70–75% block — one tier under your 81). 3) Keep any result with +2% max res or 2 desired suffixes; bench/Foulborn the rest. Wearable immediately. |
| B. Suffix-fish then lock | `$$$$` | Extreme | 1) Chaos/essence until the suffix triple (max res / crit reduction / phys DR) coexists. 2) **Reforge keep suffixes** loops for Block / Spell Block / T1 Life prefixes. 3) Divines. The true mirror-tier route. |

---

## 7) Gloves — Wyvernscale Gauntlets
**Target mods:** prefixes: Life 115–129 · AR/EV 92–100 · *(bench)* · suffixes: Str 51–55 (i82) · Cold 46–48 (i84) · Suppress 13–14 (i85). Sixth line = **bench "20–25% AR/EV + 10–14 Life"**.

| Path | Cost | Effort | Steps |
|---|---|---|---|
| A. Reforge-Cold loop | `$$` | Med | 1) Base from maps / "Wish for Mitts". 2) Harvest **Reforge Cold** (weights cold res) or Greed-essence spam. 3) When Str+Cold+Suppress / Life+AR-EV assemble (5 mods), bench the hybrid. |
| B. Recombine halves | `$$$` | High | Same pattern as boots; bench hybrid last (crafted mods don't transfer through recombination — always re-bench after). |

---

## 8) Staff — Imperial Staff
*Implicit +25% spell block is the current base implicit (fine). Quality line "no phys dmg / 1% AoE per 4% quality" = cheap **Harvest enchant**.*
*⚠ "+3 to Level of all Spell Skill Gems" does not exist — realistic target: **+2 all spell ("Magister's") + +3 all physical spell ("Tecton's", i77)**.*

**Target mods:** prefixes: Spell Dmg 150–164 ("Runic", i84) · +2 all spell · +3 phys spell · suffixes: Crit 35–38 · Multi 35–38 · *(bench)* Mine Throw 21–23.

| Path | Cost | Effort | Steps |
|---|---|---|---|
| A. Loathing-anchor | `$$$` | High | 1) ilvl 84+ base. 2) Spam **Deafening Loathing** (locks 35–38 crit). 3) Fish Runic/Magister's/Tecton's prefixes; Foulborn-Exalt open slots; require natural "of Destruction" multi. 4) Bench Mine Throw, Harvest-enchant AoE quality. |
| B. Alt + imprint + recombine | `$$$$` | Extreme | 1) Alt-spam donor A to Runic; donor B to Magister's+Tecton's (beast-**imprint** magic donors before regal attempts). 2) Selective-recombine prefixes. 3) **Prefixes cannot be changed** + Reforge-keep-prefixes for the two crit suffixes. 4) Bench + enchant as above. |
| C. Aetheric fossils | `$$` | Med | Delve route: Aetheric (More Caster) boosts spell-dmg *and* gem prefixes; accept that the attack-tagged crit suffix gets rarer and bench-craft multi if needed. Budget SSF compromise. |

---

## 9) Wand — Omen Wand (easiest weapon — do it before the staff)
*Implicit 31% spell dmg = max base roll. Quality crit line = Harvest enchant.*

**Target mods:** prefixes: Spell Dmg 100–109 ("Runic", i84) · +1 all spell (i55) · +1 phys spell (i2!) · suffixes: Crit 35–38 · Multi 35–38 · *(bench)* Mine Throw 13–15.

| Path | Cost | Effort | Steps |
|---|---|---|---|
| A. Loathing-anchor | `$$` | Med | ilvl 84+ Omen Wand → **Deafening Loathing** spam → keep +1/+1 or Runic+1 outcomes → Foulborn-Exalt → bench Mine Throw → Harvest enchant. |
| B. Alt/imprint/recombine | `$$$` | High | Alt to "+1 all spell", **imprint**, aug/regal for "+1 phys spell" (it's ilvl 2 — common); restore imprint on a brick. Merge a "Runic + Destruction" donor via recombinator. Bench + enchant. |

---

## 10) Helmet — Haunted Bascinet
*3.25 base, world drop 84+. Remember: "+177 Life" = T1 Life (130–144) + hybrid "Nautilus's" (+49–96 Armour / +29–33 Life) merged — the "+96 Armour" line is that same hybrid.*

**Target mods:** prefixes: Life 130–144 · Nautilus's hybrid · AR/EV 92–100 · suffixes: Int 56–60 (i85) · Chaos 31–35 · Suppress 13–14 (i85).

| Path | Cost | Effort | Steps |
|---|---|---|---|
| A. Envy-anchor + reforge | `$$` | Med | "Wish for Helms" / map drops for the base → **Deafening Envy** (locks chaos res) → reforge-keep loops for Int + Suppress → Foulborn-Exalt prefixes. |
| B. Recombine halves | `$$$` | High | Prefix donor (Life + Nautilus's + AR/EV) + suffix donor (Int/Chaos/Suppress) → one selective merge → divines. |

---

## 11) Quick reference — what anchors what

| Essence (Deafening) | Guarantees | Use on |
|---|---|---|
| Scorn | +35–41% Crit Multi | Amulet |
| Loathing | 35–38% inc Crit (weapons) / 70–75% Block (shield) | Wand, Staff, Shield |
| Envy | +31–35% Chaos Res (armour) | Boots, Body, Helmet |
| Greed | 32–35% Flask Life Recovery (belt); +life on armour (one tier under T1) | Belt; budget armour |

**Body armour (Conquest Lamellar)** wasn't given its own table above — it follows the Boots/Helmet pattern exactly: Envy-anchor (`$$`/Med) or recombine halves (`$$$`/High); all six mods natural max at ilvl 86 (Life 175–189 · AR/EV 101–110 · Suppress 20–22 · Chaos 31–35 · 8% phys DR), bench "8% Life/8% Mana" as the closer.

---

*Sources: poewiki modifier database (API), pathofexile.com 3.26/3.27/3.28 patch notes, Maxroll Mirage guide, u4n Wish list, Genesis Tree / Hiveblood guides. Mirage league pricing could not be verified from SSF-relevant sources; cost tiers are resource-relative, not numeric.*
