# Ottoman Eyalet Expansion

EU4 1.37.x mod (requires Domination) that adds a decision-driven overseas Core Eyalet channel for the Ottomans (TUR) and Rum (RUM).

## Declaration

**This mod does not cover Anatolia or the Balkans; all other global Regions are handled by the Area lookup table or the fallback rules.** Anatolia and the Balkans are Region-level exclusions and take precedence over any Area mapping (C1, C15).

## Scope

- Applies to TUR and RUM only.
- Acts on provinces that are both owned and cored by ROOT.
- Does not overwrite `missions/`, vanilla eyalet event files, or `common/subject_types/`.
- Produces Core Eyalets (`core_eyalet`) and keeps all vanilla Core Eyalet behaviour: they cannot be called into offensive wars, can be diplomatically annexed, have a 10-year integration cooldown and 75% integration cost.

## Files

```
descriptor.mod
decisions/ottoman_overseas_eyalet_decisions.txt
common/event_modifiers/ottoman_overseas_eyalet_modifiers.txt
common/scripted_triggers/ottoman_eyalet_mapping_triggers.txt
common/on_actions/ottoman_overseas_eyalet_on_actions.txt  (supports the 12-month peace clock)
docs/eyalet_area_tag_map.csv
localisation/ottoman_overseas_eyalet_l_english.yml
localisation/ottoman_overseas_eyalet_l_simp_chinese.yml
README.md
```

`docs/eyalet_area_tag_map.csv` is the single authoritative Area-TAG table. `common/scripted_triggers/ottoman_eyalet_mapping_triggers.txt` is generated from the same data and is one-to-one with every CSV row that has a target tag (C13); rows with no target are listed as level-4 comments.

## Installation

Copy the project folder into `Europa Universalis IV/mod/` and enable it in the launcher. The bundled `descriptor.mod` uses `path = "mod/OttomanEyaletExpansion"`; either rename the folder to `OttomanEyaletExpansion` or change the `path` value to match your folder name.

## Chinese double-byte patch compatibility (EU4DLL)

The Simplified Chinese localisation is written as `l_simp_chinese` in UTF-8 with BOM, which is the format required by the game and by the EU4DLL double-byte patch. The generator writes the BOM directly, so regenerating the files does not break the encoding.

- Install EU4DLL into the game root directory, not into this mod folder, and follow its own installation instructions.
- Select Simplified Chinese in the launcher, or set `language="l_simp_chinese"` in `Documents/Paradox Interactive/Europa Universalis IV/settings.txt`.
- Keep `localisation/ottoman_overseas_eyalet_l_simp_chinese.yml` unchanged; do not re-save it as ANSI/GBK and do not run it through legacy single-byte conversion tools.
- The Chinese text uses only GB2312-encodable characters and avoids the `§` colour-code prefix in localisation values, so it renders correctly under the double-byte patch.
- The decision wraps the large target-resolution trigger in `custom_trigger_tooltip`, so the tooltip does not expand into hundreds of Area branches; this avoids the known EU4DLL long-tooltip crash risk.
- The English localisation remains available for users who do not run the double-byte patch.

## Regional strategy (section 3.5.1)

| Region | Strategy | Main / split tags | Notes |
|---|---|---|---|
| Mashriq | Single TAG | SYR | Not split by Area |
| Egypt | Single TAG | EGY | Not split by Area |
| Maghreb | Area split | TUN / ALG / MOR / FZA† | See section 3.5.2-A |
| Persia | Single TAG | PER | Not split by Area |
| Khorasan | Single TAG | KHO | Not split by Area |
| Arabia | Area split | HED / YEM / OMA / NAJ† | See section 3.5.2-B |
| Caucasia | Area split | SRV / GEO / ARM | See section 3.5.2-C |
| Crimea | Single TAG | CRI | Not split by Area |
| Pontic Steppe | Area split | AST / GOL | See section 3.5.2-D |
| Russia | Single TAG | RUS | Not split by Area |
| Poland | Single TAG | POL | Not split by Area |
| Baltic | Area split | LIV / PRU / TEU† | See section 3.5.2-E |
| Scandinavia | Area split | SWE / DAN / NOR | See section 3.5.2-F |
| Germany | Area split | HAB / BAV / SAX / BRA / BOH / other Area vanilla core TAGs | See section 3.5.2-G; full table in the CSV |
| France | Single TAG | FRA | Not split by Area |
| Iberia | Area split | CAS / ARA / POR / GRA / NAV† | See section 3.5.2-H |
| Italy | Area split | NAP / PAP / VEN / MIL / TUS / SAV / SIC | See section 3.5.2-I |
| British Isles | Area split | ENG / SCO / IRE | See section 3.5.2-J |
| Carpathia | Single TAG | HUN | Not split by Area |
| Ruthenia | Single TAG | RUT | If RUT is not releasable, fall back to POL or RUS |
| Horn of Africa | Area split | ADE / MAK | Red Sea African coast -> ADE; upper Nile -> MAK |
| East Africa | Single TAG | SWA | If SWA is not releasable, use the Area vanilla core TAG |
| West Africa / Niger / Sahel / Guinea | Area split | MAL / SON / HAU / BEN / other Area vanilla core TAGs | Full table in the CSV |
| Central Africa / South Africa | Area split | KON / LUN / ZIM / other Area vanilla core TAGs | Full table in the CSV |
| Central Asia | Area split | BUK / CHG / KAZ | Bukhara -> BUK; Chagatai -> CHG; Kazakh -> KAZ |
| Tartary | Area split | NOG / KZN / other Area vanilla core TAGs | Nogai -> NOG; Kazan -> KZN |
| Mongolia | Single TAG | MNG | Not split by Area |
| Manchuria | Single TAG | MCH | If MCH cannot be formed, use the Area vanilla core TAG |
| Siberia | Single TAG | SIB | If SIB is not releasable, use the Area vanilla core TAG |
| India (all Regions) | Area / Region split | DLH / BNG / BAH / VIJ / GUJ / MLW† / other Area vanilla core TAGs | Full table in the CSV |
| China (all Regions) | Area split | MNG / other Area vanilla core TAGs | Default Ming MNG; when Ri Bu Luo is also loaded, this mod resolves vanilla TAGs and does not overwrite its missions or events |
| Japan | Single TAG | JAP | If JAP is not releasable, use the Area daimyo TAG |
| Korea | Single TAG | KOR | Not split by Area |
| Indochina | Area split | DAI / CHA / SIA | Dai Viet -> DAI; Champa -> CHA; Siam -> SIA |
| Malaya | Area split | MLC† / other Area vanilla core TAGs | Malacca -> MLC†; verify against the target version |
| East Indies | Area split | MAJ / other Area vanilla core TAGs | Majapahit -> MAJ |
| North America (all Regions) | Area split | IRO / CHE / CRE / AZT / MAY / other Area native TAGs | Full table in the CSV |
| South America (all Regions) | Area split | INC / MUI / GUA† / other Area native TAGs | Full table in the CSV |
| Oceania / Australia | Area split | the Area vanilla core TAG; otherwise fallback | Areas without a vanilla TAG use section 3.5.4 |

Note: EU4 1.37 has no single `germany`, `west_africa`, `tartary`, `india` or `china` Region key. The mod uses the actual 1.37 Region keys (`north_germany` + `south_germany`, `british_isles` (displayed as Britain), `niger` + `guinea` + `sahel`, `central_asia` + `russia`, the five India Regions and the three China Regions). The CSV records the actual key in the `region` column and explains the normalisation in `notes`.

## Fallback rules (section 3.5.4)

The effect applies the following four-level fallback order strictly and does not skip a level:

1. **Area table**: the CSV Area row (`target_tag`, then `fallback_tag`); for Areas with no CSV row, the section 3.5.3 single-TAG Region table or a section 3.5.2 "remaining Area" rule. This step is resolved **before** culture.
2. **Province culture TAG**: `oe_province_culture_target_tag` maps a culture to a releasable TAG.
3. **Region level-3 chain**: `oe_province_region_default_tag` scans only the same Region. The chain is a curated priority list approximating "highest development releasable TAG", because EU4 script cannot dynamically resolve a TAG at runtime.
4. **No trigger**: if every step fails, the province is not eligible and the decision `allow` is false.

The Najd-group Areas are a special case: an existing NAJ Core Eyalet of ROOT takes priority over HED; otherwise HED is created (section 3.5.2-B, `oe_tag_root_core_eyalet_NAJ`).

A tag is usable when it does not exist, or when it already exists as a ROOT Core Eyalet. If the tag exists but is not a ROOT Core Eyalet, the province is skipped (section 3.5.5). A single Area never maps to more than one primary TAG (C14).

A mapped Area whose target tag is blocked is skipped and does **not** fall through to the culture or Region fallbacks (T14). A section 3.5.3 / remaining-Area Region whose primary tag is blocked is skipped in the same way. The culture and Region levels apply only to Areas and Regions that have no table mapping at all.

T1/T2 are implemented by requiring at least one non-home core province in `potential`, so the decision is hidden when only Anatolian or Balkan cores are owned. T4 remains visible but is rejected by the development cap in `allow` (development <= 100).

## Reference: Ri Bu Luo overseas vassals (section 3.4)

The zoning logic borrows from the "overseas vassal" model of the Ri Bu Luo (Ming) mod:

- **Adopted (C1-C5)**: a hard home/non-home boundary; whole-Area enfranchisement; removal of home cores; a manpower-oriented national modifier; no separate independence event chain.
- **Not ported**: the Ming subject-type definitions (this mod does not touch `common/subject_types/`), the Ri Bu Luo independence event chain (C5), and any Mandate of Heaven coupling.
- Stability is partly decoupled: the mod does not add direct stability penalties for overseas turmoil; vanilla Core Eyalet liberty desire handles the risk.

## Technical notes and version assumptions

- **Subject creation**: the effect uses `create_subject = { subject = TAG subject_type = core_eyalet }` (EU4 1.35+ syntax). If a target version lacks this effect, the documented alternative is to release the tag and apply `change_subject_type = core_eyalet`; see R1. The subsequent `cede_province` step assigns the Area provinces.
- **Subject capital**: when the target tag is newly created, its capital is moved to the selected province with the vanilla `move_capital_effect` scripted effect after the cession; an existing ROOT Core Eyalet keeps its capital and only receives the province (section 3.5.5).
- **Decision tooltip**: EU4 decision tooltips cannot enumerate province names dynamically. The decision description and the `oe_expand_core_eyalet_*_tt` keys describe the rule and the skip/no-target cases; the `oe_eyalet_target_<TAG>` keys provide the target names used by the tooltips.
- **Whole-Area transfer**: `every_owned_province` is limited by `area = <area>` and by the home-Region exclusions, so the transfer cannot exceed one Area (C2) and a Balkan province in the same Area is never transferred (T5b).
- **Peace clock**: `had_country_flag = { flag = oe_peace_since days = 360 }` implements the 12-month condition; the supporting on_actions file sets the flag on startup and on peace, and clears it on war declaration.
- **Development cap**: `NOT = { development = 101 }` means development <= 100.
- **Area keys**: rows follow the `_area` suffix convention of 1.37 `map/area.txt`. Alias rows (Papal/Lazio, Florence/Tuscany, Milan/Lombardy, Madura/Madu, the Arabia/Iberia/British Isles province-level names from the source table, and Prussia) are included where the requirements used province-level or older names; the game ignores a key that does not exist in its map.
- **Tartary**: 1.37 has no `tartary` Region key; NOG is represented through `nogai_area` (central_asia) and KZN through `kazan_area` (russia).
- **China and Ri Bu Luo coexistence**: Chinese Regions resolve to vanilla tags (default MNG). This mod never overwrites Ri Bu Luo missions or events (R12).
- **Level-1 approximation**: for Areas that are neither in the CSV nor in a region-table Region, EU4 script has no generic "Area vanilla core TAG" lookup. The culture and Region level-3 fallbacks therefore start at level 2/3. All area-split Regions required by C13 are fully expanded in the CSV, so this affects only Areas outside the mapping.
- **Areas that currently do not trigger**: Oceania/Australia Areas with no vanilla releasable TAG fall through to level 4 and do not trigger (R11). See the CSV notes.

### Areas that currently do not trigger (R11)

The following Areas have no vanilla releasable TAG in the mapping and therefore reach level 4 (no trigger): australia/brisbane_area, australia/capricornia_area, australia/illawara_area, australia/new_south_wales_area, australia/perth_area, australia/pilbara_area, australia/princeland_area, australia/queensland_area, australia/tasmania_area, australia/top_end_area, australia/victoria_area, oceania/fiji_area, oceania/hawaii_area, oceania/maori_area, oceania/melanesia_area, oceania/micronesia_area, oceania/polynesia_area.

## Acceptance test cases (section 8)

| Case | Scenario | Expected result |
|---|---|---|
| T1 | Only Anatolian core provinces | Decision is not visible (potential fails) |
| T2 | Only Balkan core provinces | Decision is not visible (potential fails) |
| T3 | Mashriq core province, dev 80 | Clickable; released as SYR; ROOT core removed (C3) |
| T4 | Persia core province, dev 120 | allow is false (development cap) |
| T5 | Target Area has 2 more ROOT core provinces, all overseas | All 3 provinces transferred; no Area exceeded (C2) |
| T5b | Target Area has 1 Balkan province and 2 overseas provinces | Only the 2 overseas provinces are transferred (C2) |
| T6 | Try to call the Core Eyalet into an offensive war within 10 years | Cannot be called in (vanilla behaviour) |
| T7 | Inspect missions/ and events/ | No vanilla file is overwritten; any temporary event uses the oe_expand_ prefix only |
| T8 | Rum satisfies the conditions | Decision is visible and clickable |
| T9 | Inspect common/subject_types/ | No file added or modified (C6) |
| T10 | Compare ROOT cores before/after | Transferred provinces lose the ROOT core; home provinces are unaffected (C3) |
| T11 | Syria Area province, SYR does not exist | Released as SYR with its capital in the Area |
| T12 | Persia province, PER already exists as a ROOT Core Eyalet | No second PER; province transferred to the existing PER (C8) |
| T13 | One Tunisia Area and one Algiers Area province | TUN and ALG respectively (C12) |
| T14 | Crimea province, CRI exists but is not a ROOT subject | Province is skipped; tooltip explains the occupied target |
| T15 | Inspect released tags in the effect | Every tag comes from section 3.5.1/3.5.2 or the fallback rules (C7) |
| T16 | Russia Region province, RUS does not exist | Released as RUS |
| T17 | Austria Area province | Released as HAB, not a generic German tag |
| T18 | Iroquois Area province | Released as IRO |
| T19 | Oceania Area with no vanilla TAG | Fallback chain; if all fail, allow is false and the tooltip says no target is available |
| T20 | Inspect scripted triggers against section 3.5.1 | No Region in the table lacks a branch (C10) |
| T21 | Tunisia and Algiers provinces | TUN and ALG, proving the Area decides the TAG (C12) |
| T22 | Inspect docs/eyalet_area_tag_map.csv | Maghreb, Arabia, Caucasia, Baltic, Scandinavia, Germany, Iberia, Italy and British Isles are expanded Area by Area (C13) |
| T23 | Austria Area province | Released as HAB |
| T24 | Oceania Area with no vanilla TAG | Four-level fallback; if all fail, allow is false |
| T25 | Compare CSV and scripted triggers | Every CSV row has a branch and there is no Area-TAG hardcode that the CSV lacks (C13) |
| T26 | Anatolia or Balkans Area province even if listed in the CSV | Does not trigger; Region-level exclusion wins (C15) |
