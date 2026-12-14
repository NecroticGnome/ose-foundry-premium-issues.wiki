This is the changelog for the [Premium Game module](https://foundryvtt.com/packages/ose-advancedfantasytome) for Old-School Essentials on Foundry VTT.

# v26.12.14
- Fixed the Svirfneblin Defensive Bonus requirement.
- Sling +1 is now Blunt rather than Two-handed.

# v26.11.23
- Added the advanced hit dice values to classes for the Advanced Hit Dice optional rule. Requires v3.5.0 of the OSE system.

# v26.11.22
- Improved the Monster Importer. It now shows a warning for relevant fields, handles more PDF copy-paste artefacts, and previews the largest Hit Dice variant.

# v26.11.10
- Added the missing Ranger ability Giant Slayer, with built in Active Effects (disabled by default).

# v26.11.05
Requires v3.1.0 or later of the OSE game system.
- Updated to the 2026 editions of the Player's and Referee's Books, including the PDFs.
  - Updated the stat blocks of over 60 monsters to match the 2026 Referee's Book.
  - Added the Smoke Spirit, with artwork by Chris Huth.
  - Pirates and Buccaneers now come in leather and chain mail versions.
- Corrected Assassin XP at levels 12-14.
- Monsters with multiple treasure lists now list all of them (new feature from the system).
- Monster treasure now links to the treasure tables, including monsters with multiple treasure types.
- Improved the Monster Importer:
  - Supports multiple treasure lists.
  - Stat blocks with several Hit Dice (e.g. Ankheg, Air Elemental) import one actor per variant.
  - Supports fixed hit points (e.g. `HD 1hp`).
- Druid and Illusionist spell lists auto-register with the system.
- Fixed several minor typos.
- Fixed description styling.

# v26.08.02
- When using OSR Character Builder, use the Premium Game abilities as they are more feature complete.
  - Thank you SeanScoil for the [report](https://github.com/NecroticGnome/ose-foundry-premium-issues/issues/20).

# v26.05.24
- Compendium packs which were missing in v26.05.22 are back and showing correctly again.

# v26.05.22
- Apply v14 patch to v13 to fix race condition which would sometimes prevent the canvas from rendering.
- Removed accidental inline styling from descriptions which conflicted with v14 default styling, often making the text "invisible".

# v26.05.16
- Fixed several content issues:
  - Journal references:
    - Halfling - Removed reference to Phase Elf details.
    - Magic-User - Removed reference to Illusionist.
  - Spells:
    - Cleric - Cause Fear - Range
    - Cleric - Cause Light Wounds - Description
    - Cleric - Light - Description
    - Cleric - Quest - Duration
    - Druid - Heat Metal - Description
    - Druid - Obscuring Mist - Range
    - Illusionist - Impersonation - Range
    - Illusionist - Vision - Duration and Range
    - Magic-User - Hold Portal - Duration
    - Magic-User - Charm Monster - Description
  - Huge thank you to ChenQTYF for the [report](https://github.com/NecroticGnome/ose-foundry-premium-issues/issues/18).

# v26.05.12
- Fixed deprecated calls in v14 when utilising Class Data as part of the Character Builder.
  - Thank you RabidOwlbear for the [report](https://github.com/NecroticGnome/ose-foundry-core/issues/149).

# v26.01.03
- Drow and Half-Drow now have the correct formula for Detect Secret Doors.
  - Thank you apewall for the [report](https://github.com/NecroticGnome/ose-foundry-premium-issues/issues/14).

# v25.12.16
Minor fixes were made to the following monsters:
- Invisible Stalker
  - Now correctly has 1,200 XP (previously was 1).
- Tornado
  - Added missing "Harm Flying Creatures" ability.

# v25.11.25
This release is a repacked release of v25.11.24 as that version was missing files.
- Added monster artwork by Juan Ochoa for the Serpentine Owl (from the Figurines of Wondrous Power), and the Tornado. Replaced the artwork for the Air Elemental.
  - All actors in the premium module now have artwork.

# v25.11.24
This release is replaced by v25.11.25.
- Added monster artwork by Juan Ochoa for the Serpentine Owl (from the Figurines of Wondrous Power), and the Tornado. Replaced the artwork for the Air Elemental.
  - All actors in the premium module now have artwork.

# v25.11.17
- Added monster artwork by Jerry Boucher, and Juan Ochoa.
  - All actors in the premium module now have artwork, other than the Serpentine Owl (from the Figurines of Wondrous Power), and the Tornado.
- Adjusted class progression and ability tables styles to make them easier to read.
- Thank you Rytgar for several quality of life updates and corrections to the content.

# v25.11.02
- Improved Statblock Importer.
  - Maintain text input (caret) position when typing within the text field.

# v25.10.13
- Split the "Control" potion into individual potions (Animal, Dragon, Giant, Human, Plant, Undead).
- Fixed several broken links/references within Journals and Abilities.
- Added a Monster Statblock Importer.
  - This allows you to copy/paste a Monster Statblock from your PDF and create an appropriate Actor.
  - Enabled in Settings (disabled by default).
  - It intentionally does not handle every case, but should save you significant time. Double check the output and adjust manually as required.
<img height="480" alt="ose-monster-importer-dragon-turtle" src="https://github.com/user-attachments/assets/6c352f0e-890c-4d6a-b46b-e01a448ed8bc" />

# v25.09.29
- Added more monster artwork by Frank Scacalossi (https://youseethis.blog/tokens/) for the following monsters:
  - Bear, Grizzly
  - Brigand (2 variants)
  - Bugbear
  - Centipede, Giant
  - Cyclops
  - Griffon
  - Noble (2 variants)
  - Normal Human (3 variants)
  - Pirate (2 variants)
  - Revenant
  - Wight

# v25.09.21

- Added default item slots to adventuring gear to better support Carcass Crawler Issue Two - Item Based Encumbrance.
- Fixed equipment reference link for Thieves Tools within the Character Classes journal entry.
- Added monster artwork by Frank Scacalossi (https://youseethis.blog/tokens/) for the following monsters, bringing the total number to over 200:
  - Beetle, Tiger
  - Black Pudding
  - Board
  - Buccaneer (2 variants)
  - Caecilia
  - Camel
  - Cave Locust
  - Chimera
  - Cockatrice
  - Dryad (3 variants)
  - Fish, Giant Bass
  - Giant, Hill
  - Giant, Stone
  - Gnoll (2 variants)
  - Golem, Bronze
  - Golem, Clay
  - Golem, Flesh
  - Golem, Wood
  - Green Slime
  - Grey Ooze
  - Hag, Sea
  - Hippogriff
  - Invisible Stalker
  - Leech, Giant
  - Lizard, Chameleon
  - Lizard, Draco
  - Lizard, Gecko
  - Lizard, Tuatara
  - Lycanthrope, Werebear
  - Lycanthrope, Wereboar
  - Lycanthrope, Weretiger
  - Lycanthrope, Werewolf
  - Merchant (2 variants)
  - Neanderthal
  - Neanderthal Leader
  - Nixie
  - Rat, Giant
  - Rat, Normal
  - Shrew, Giant
  - Veteran (2 variants)

# v25.09.06

- Fixed extra entry in the Monster subtable (Issue [#2](https://github.com/NecroticGnome/ose-foundry-premium-issues/issues/2)).
- Fixed Half-Elf ability Infravision - Darkness link (Issue [#3](https://github.com/NecroticGnome/ose-foundry-premium-issues/issues/3)).

# v25.08.03

- Fixed heading alignment and double entry in player's tome (Issue [#1](https://github.com/NecroticGnome/ose-foundry-premium-issues/issues/1)).
- Added pdf links in table of contents entries.

# v25.07.30

- Improved wording to help explain where the PDFs are located.

# v25.07.25

- Added artwork and tokens for over 150 monsters.
- Added a copy of the Player's Tome and Referee's Tome PDFs to the module.
- Styling updated to journals to improve legibility.

# v25.07.11

- Fixed table styling within the rules compendiums.
  - Thank you dpezet for the report.

# v25.07.09

- Fixed encounter macros for v13.

# v25.07.03

- Updated to v13 support.
  - Future versions will support the current and previous version of Foundry VTT (e.g. v14 and v13).
- Fixed a lot of monsters.
- Fixed the first load dialog.