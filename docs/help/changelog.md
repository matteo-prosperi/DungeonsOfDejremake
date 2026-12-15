# Changelog

All notable changes to **Dungeons of Dej'remake** are recorded here.

The format is based on [Keep a Changelog](https://keepachangelog.com/), and this
project uses git-height–based versioning (clean `0.1.x` releases on `main`).

[Back to Help index](index.md)

## [0.1.135] — 2026-12-15

### Changed
- Every Settings switch has an explanation directly beneath it. The Library
  Knowledge explanation stays above **Enable charm prompts**, and the charm
  switch and its explanation are hidden together when Library Knowledge is off.
- **Touch Mode** defaults to **Auto** on all devices for new players.
  **Movement** still defaults to **Absolute**. Saved choices are unchanged.

### Fixed
- Ethereal Portal, Teleport, and Displacement now reveal the landing cell's
  walls immediately and apply the same cell-entry effects as walking.
  Casting Ethereal Portal from a quick-action slot also checks for encounters
  at the destination.

## [0.1.133] — 2026-12-11

### Added
- A **Quick Actions** tab in the character panel shows and lets you edit all ten
  quick-action slots. The picker groups spells and items under section headers
  and shows their icons both in the picker and in the slots.
- Prepare an attack, tank stance, defense, or offensive quick action before
  entering combat. The HUD marks the prepared action, which repeats in the next
  fight while it remains usable or until you choose a different action.
- Spell details now show character-specific damage, healing, protection, and
  kill or charm subdual rolls. Identified spell items show the corresponding
  preview at the item's cast level.
- **Enable charm prompts** in Gameplay Settings is off by default and appears
  when the Library Knowledge spell filter is enabled. Characters who know a
  recruitment spell then get their own HUD switch beside the level label. A
  prompt can offer a charm that will capture at least one fully known monster.
  Accepting against a peaceful group starts combat and casts the charm once;
  skipping leaves the group peaceful.

## [0.1.128] — 2026-12-10

### Added
- **Recharge** in the General Store for partially used or empty rechargeable
  equipment, including equipped items. The displayed cost is the after-sale
  buyback price minus the full sell price, with no party expenses, split or
  payments to allies. The item and its equipment slot are preserved.
- Defeating the complete Asmodeus encounter now shows the missing victory
  epilogue and records the participating characters in the dungeon message log,
  with appropriate solo and party wording.

### Fixed
- Asmodeus loot now uses its dedicated treasure-pile image instead of an
  ordinary chest.
- Magic-resistant monster companions now take no damage from monster spells.
- Player and hired-ally melee streaks now follow the original rule: only a
  kill allows another swing. A miss or non-lethal hit ends that actor's streak;
  charmed-monster attack rules are unchanged.
- Spending the last charge of rechargeable equipment, such as a Cap of Death
  or Ring of Death, no longer destroys or unequips it. Consumable items are
  still used up normally.

## [0.1.126] — 2026-12-08

### Added
- **Seer boosts monster and item chances** is on by default. Turn it off to
  use the original game's Seer prices and get information without changing
  encounter or drop chances. Existing predictions pause until it is on again.
- **Teleport map picker** is on by default. Turn it off to use the relative
  coordinate prompt for Teleport and Displacement, including casts from items
  and allies.

### Changed
- **Don't restore drained stats in town** now also applies to the Constitution
  loss roll on resurrection. If the roll triggers, you lose one point down to
  your race's minimum instead of being charged for a Tome of Endurance.
  Ordinary town resurrection still succeeds automatically.
- Refreshed the README screenshots and updated the player guides for hired
  allies, co-op, combat, and Settings.

### Fixed
- Double-tapping or double-clicking the Teleport or Displacement map now only
  selects a tile. Use **Cast** to confirm the destination.

## [0.1.121] — 2026-12-07

### Fixed
- Selection popups, such as the Town ally selector and the Spells menu, no
  longer shrink to two visible rows when the list is long. They now use the
  available screen height, then scroll, and resize if the window changes.

## [0.1.118] — 2026-12-04

A consistent Ironbound interface, Field Journal details, handwritten headings,
improved Library maps and more usable touch scrolling.

### Added
- **Ironbound Dungeon** styling across shared panels, buttons, dialogs and
  controls, with restrained iron/brass frames and individually framed Town
  buildings.
- Per-level Library maps of past monster encounters, and explored-map previews
  for monster locations found by the Seer.

### Changed
- **Field Journal** formatting across Character tabs, Guild details, Tavern
  allies and item/companion details in the Store, Bank, Confinement and co-op
  Exchange. Identification, values, semantic colors and action controls are
  preserved.
- Handwritten screen, section, identity and dialog headings, building captions
  and selected narrative accents. Buttons, tabs, dense lists and numeric/status
  text keep their standard font. Town and Char-tab player names are larger.
- Tavern names sit beside their portraits; guild/level summaries appear below
  them, followed by sex, race and alignment.
- Touch/Mobile scrollbars widen to 48px only when content exceeds three visible
  pages on that axis. Short details and horizontal Tavern content keep compact
  scrollbars; brown reading surfaces use matching scrollbar colors.
- Cold Store entry preloads resources through coordinated scene loading.
  Service panes use consistent frames and smaller unnecessary margins.
- Journal tables, field rows and handwritten details render faster, with reusable
  markup parsing and no repeated scrollbar-tree scans. Large-world checkpoints
  reuse encoded buffers, byte decoding and parsing; staged files are still reread
  and hash-verified without changing saved data, validation or recovery.

### Fixed
- Tavern scrollbars no longer overlap card content. Store, Bank and Confinement
  scrollbars sit flush with their pane edges.
- Larger headings no longer clip the final attribute rows or status numbers.
  Spell-picker SP counters remain standard-font text, and level-up confirmation
  buttons remain onscreen when a quest is assigned.
- Touch dungeon columns retain full-size encounter portraits and chest clearance
  with the larger character headings.
- Native dialog headings use the intended readable size. The inline Town
  character selector dismisses correctly on an immediate outside click.
- Item discovery locations survive sales and identification; legacy town
  discovery records display safely.
- Paid curse separation fully identifies the detached item and updates Library
  knowledge, preserving the correct zero sale value of inherently cursed items.

## [0.1.107] — 2026-12-01

Sequential combat presentation, optional Fast Combat, and restored monster
attack opportunities when entering hostile rooms.

### Added
- **Fast combat** in Settings, off by default. It removes presentation pauses
  and plays at most one sound per character with their companions, and per
  monster group, each round. Combat rules and the one-second tick are unchanged.

### Changed
- Normal combat displays individual weapon swings and monster-group results
  with 250 ms before and after each. Humans and hired allies use equal pacing;
  each character's companions act after their owner, before the next character.
- Ordinary combat rounds retain the timer's cadence instead of adding a fresh
  one-second wait after every round. Busy timer callbacks do not overlap rounds.

### Fixed
- Entering a hostile room runs the original per-group DEX-based monster attack
  check before further movement. Rapidly switching rooms can no longer
  continually defer all monster attacks by resetting the combat timer.
- Touch, keyboard and controller movement stays queued through the final
  attack pause and replays in order after the current round. Entering another
  hostile room pauses remaining queued movement for its arrival check.
- Co-op arrivals join an existing shared fight without resetting live party
  state, queued actions, companion HP or XP tracking. Stationary partners and
  forced followers do not receive duplicate arrival checks.
- Paralyzed characters retain the defense bonus from a committed Defend action.

### Known limitations
- Some conditional spell, companion-special and monster-special presentation
  pauses remain batched rather than individually paced.

## [0.1.105] — 2026-11-30

Moved expensive cloud-save preparation off the gameplay thread to reduce
intermittent movement hitches after entering the dungeon. Android performance
verification of this change is pending.

### Changed
- Cloud save reads, JSON processing, validation, hashing, compression, upload
  payload preparation and revision-state writes now run on workers. Network
  transfers use threaded requests.
- Local checkpoint capture avoids a redundant copy of shared world state.
  Live-state snapshots and synchronization decisions remain on the main thread;
  downloaded-save installation remains a main-menu-only operation.
- Cloud publication waits for local checkpoints without blocking gameplay.
  Checkpoint coalescing, conflict checks, transactional saves and pause/quit
  durability are preserved; local saving does not wait for cloud uploads.

### Fixed
- Cloud capture, save installation and transaction recovery share the local
  writer's I/O lock, preventing overlapping recovery or partial save reads.
- A failed pending checkpoint reports a cloud-sync error instead of leaving
  synchronization waiting indefinitely.

## [0.1.103] — 2026-11-29

Bounded dungeon log work to avoid movement refresh costs growing with the
length of a play session. Android verification of the reported intermittent
movement delays is pending.

### Changed
- Normal play retains only the newest 30 raw events needed by the dungeon log.
  Every event still reaches live listeners; tests and explicitly enabled
  diagnostic file logging retain the full history.

### Fixed
- Dungeon log refreshes copy only the displayed event window instead of
  deep-copying the entire session history before discarding older entries.
  Display clipping, message grouping and combat formatting are unchanged.

## [0.1.102] — 2026-11-29

More responsive ally exploration and town screens, paid cursed guild changes,
and fixes for restored equipment and saved-room chest targeting.

### Changed
- Generated ally snapshots no longer repeatedly copy the shared dungeon map
  and encounters. Unchanged town ally maintenance avoids repeated equipment
  scans while preserving healing and progression updates.
- Store transaction validation avoids unused full-world copies; actual save
  checkpoints still capture the complete current world. Town HP and Hall of
  Fame calculations do less repeated lookup work without changing their rules.
- The Store reuses matching item rows and refreshes their current prices,
  inventory indices and usability. Bank item images and Tavern spell images
  load only as they become visible, retaining row sizes, identification
  disclosure, touch scrolling and gamepad navigation.
- Re-Acquaint and new-guild joins permit cursed equipment by charging the bank
  the Store's uncurse price for every equipped cursed item. Insufficient funds
  or mandatory-removal storage capacity block the change before payment.
  Payment permits removal but does not clear the item's curse.
- Outgoing guild loadouts remember cursed normal equipment. Saved and current
  cursed choices are marked **CURSED** and start unchecked in the restore
  chooser, including saved items already worn. The guild-switch payment also
  covers removing eligible cursed gear in the immediately following restore.

### Fixed
- Accepted loadout restoration banks displaced normal equipment, including
  items automatically unequipped by the guild switch, whenever bank space is
  available. Inventory remains the fallback when bank space is unavailable;
  detached miscellaneous attachments stay in inventory.
- All unequipped inventory items appear in the Store, including crests and
  other unsellable items. Items that cannot be sold remain protected.
- Hotbar chest spells target the current room's restored chest even when
  transient chest references are missing or unrelated, or an old combat view
  has already finished. This fixes matching cases where a visible abandoned
  chest reported no chest when casting Charm of Opening.

## [0.1.98] — 2026-11-27

Full-price Store returns, Seer boosts for every paid consultation, and faithful
expiration of surviving dungeon encounters.

### Added
- Items bought from the General Store can be **Returned** for the exact purchase
  price before leaving the store, without party sharing or sale expenses, while
  the purchased item remains unchanged.
- Purchased consumables that merge into an existing stack retain receipts for
  their purchased units. Older units keep ordinary sale rules; returns use the
  actual prices paid and expire when leaving the store.

### Changed
- Every accepted Seer monster/item consultation activates its prediction boost,
  even when the advice is only a floor hint, fails completely, or finds no
  location/carrier. Advice RNG and fees are unchanged, and no extra confirmation
  is shown.

### Fixed
- Surviving monsters no longer remain in unattended rooms forever. On room
  re-entry they can be replaced after strictly more than twice the normal,
  population-adjusted respawn interval, matching the original game.
- Occupied-room expiration also applies when reloading a dungeon save and to
  secondary-player room entry. Active co-op fights are preserved, and replacing
  surviving monsters does not incorrectly increase dungeon population.

## [0.1.95] — 2026-11-27

Remembered guild equipment with optional, item-safe restoration.

### Added
- Changing guilds remembers that character's outgoing equipment. When returning
  to a guild, choose **Restore** or **Keep Current** without undoing the guild
  change.
- The restoration chooser shows contested current and saved items side by side,
  with identification-aware icons. Weapon and shield choices share a group
  that permits a weapon plus shield or a two-handed weapon alone.
- Restoration uses existing matching items from that character's inventory or
  bank, allowing partial loadouts when saved items are unavailable. Unrestricted
  current gear is preserved by default; explicit choices can override this.
- Displaced equipment goes to the bank first, then unequipped inventory.
  Restoration applies atomically only when every item can be safely stored and
  equipped; missing items are never recreated and no items are discarded.
- Loadouts are saved separately for each character, including co-op characters,
  with grouped character-and-bank checkpoints after switching and restoring.

### Fixed
- Joining a new guild checks storage for mandatory equipment removals before
  charging the joining fee or changing the active guild.

## [0.1.94] — 2026-11-27

More responsive cloud saving, adaptive companion placement, and fixes for
store buyback, carried companions, and Seer predictions.

### Changed
- Cloud file cleanup no longer holds up local background checkpoints, cloud
  publishing, main-menu synchronization, or conflict-resolution saves.
  Interrupted cleanup yields rather than continuing an outdated deletion batch.
- Cloud synchronization reuses matching local or previously verified cloud
  content, avoids uploading unchanged objects, and skips unchanged manifest
  writes. Integrity, compatibility, party, and conflict checks remain in place.
- In single-player, monster companions appear beneath allies in the right
  column when they fit without shrinking portraits or reducing encounter space.
  Larger rosters retain the bottom-left layout; co-op placement is unchanged.

### Fixed
- Sold items that the General Store does not normally stock, including an
  unidentified Medusa's Head, remain available for buyback until you leave
  the store. Normal store stock is unchanged.
- Choosing **Leave Behind** for a petrified carried companion no longer causes
  the Raise Companion prompt to return on every visit to town.
- Seer monster predictions survive rejected encounter compositions and are
  consumed only when the predicted monster actually appears. Encounter retries
  retain the correct monster type, fixing lost predictions such as Nabutu hunts.

## [0.1.92] — 2026-11-25

Faster town screens and transitions, less redraw work during touch movement,
and fixes for dungeon companions.

### Changed
- Town loads buildings and the dungeon in the background so the interface
  stays responsive while entering them. Returning from a building reuses
  town artwork.
- The General Store builds buy-row contents as they come into view and
  updates existing stock rows in place when possible, making large stock
  lists and item sales faster.
- The Guild Hall reuses recently displayed artwork, and the Library reuses
  its lists when switching between unchanged catalogs.
- The Dungeon Character Panel builds secondary tabs on first use. The Tavern
  builds saved recruit cards as needed and reads each candidate's save once
  per inspection. Recruitment still revalidates the save before hiring.
- Touch movement button highlights no longer redraw the dungeon automap
  while they fade.

### Fixed
- Accepting a valid monster join offer no longer fails because the monster
  has no entourage. If your companion roster is full, the game tells you and
  keeps the offer available.
- The solo dungeon's left column collapses when your last living companion
  dies, even if you're carrying the body.
- The Store's sale receipt clears when you select a different item or
  alignment variant.

## [0.1.89] — 2026-11-24

Smoother dungeon exploration and combat, with AI settings for the character
you're playing.

### Added
- Open AI behavior settings for a controlled character from their own
  character details, not just from an ally's inspection screen.

### Changed
- The dungeon automap reuses terrain when you revisit known tiles and updates
  only affected sections as you discover new ones.
- The dungeon HUD does less repeated work when entering encounters and during
  combat, including when co-op players fight in separate rooms. Combat pacing
  and spell eligibility are unchanged.
- Removed the redundant **Party** button from the town character page.
  Character switching remains available through each player's town name
  dropdown; Party information and Exchange are unchanged.
- Updated the player guides and README for saved-character parties, solo/co-op
  limits, control switching, income sharing, item/gold Exchange, buff modes and
  AI behavior, the current dungeon HUD, targeted spells/items, gameplay settings,
  checkpoint saving, cloud saves, and remembered teleporter navigation.
- Added more surnames to the pool for generated Mage allies in the Tavern.

## [0.1.81] — 2026-10-19

Clearer dungeon controls, faster character switching, and redesigned party menus.

### Added
- Town character-name dropdowns let each player switch to an eligible saved
  party character without opening Character Details. **Y / Triangle** opens
  the owning player's dropdown; each co-op player controls their own list.
- Ally inspection includes natural/modified attributes, multiline status from
  equipped abilities and active conditions, and effective resistances.
- Ally AI can use typed Banish and Dispel spells through **Offensive Cast**
  and their individual permissions, respecting monster types, resistance,
  immunity, and the spells' actual damage and target limits.

### Changed
- Single-player dungeon allies sit at the top right and monster companions
  at the bottom left. Desktop maps use the extra upper-left space; Mobile
  maps extend behind the unchanged direction circles.
- Clicking a player's full name/stats card opens that character's details;
  **RB / R1** does the same for the owning player, including the second co-op
  player. Player stats use XP / HP / SP columns with aligned ally HP/SP.
- Town Exchange groups equipped items by slot above unequipped inventory.
  Selecting a character's **Gold** row opens one central amount slider and
  Give action, with thousands separators throughout. Character dropdowns
  contain only eligible saved characters; permissions follow their owners,
  not their screen columns.
- Ally inspection is organized as **Equipment**, **AI behavior**, **Spells**,
  then **Stats**. Equipment uses orange slot captions and identification-safe
  icons/names; generated Tavern equipment remains developer-only.
- Spell permissions appear before their aligned SP costs within each row.
  Manual-only spells remain visible without misleading automation toggles.
  Controllers can browse the trailing information without activating settings.
- Gameplay saves now checkpoint on dungeon floor changes, entering/leaving
  town, and hired-character membership changes. Ordinary room moves, town
  transactions, automated buffs, and control changes wait for the next
  checkpoint instead of requesting a save each time. A crash or forced
  termination can lose changes made since the last checkpoint.

### Fixed
- Zoomed-out map walls and door edges remain visible at different window sizes
  in the dungeon, Library, and destination picker.
- Releasing a tap after opening an ally popup no longer immediately closes it
  or hands the same touch to the Cancel hint.
- Voluntary companions show their contentment/stability icons as well as
  their bound counterparts.
- Learned spells and their AI permissions remain visible in inspection
  despite stat drain, insufficient current/maximum SP, or disabled master
  capabilities.
- Repeated inspection changes preserve the popup, controls, scroll position,
  focus, and the correct live ally for either player.

## [0.1.74] — 2026-10-15

Consistent switches, shared buff automation, and smoother local saving.

### Added
- A dedicated **Buffs** master and per-spell **Self / All / Disabled** modes
  for played characters and allies. Healing and cures remain separate.
- Confirmation dialogs before dismissing a character, attacking a companion,
  or kicking a companion out of the party.

### Changed
- Binary settings use one bordered control containing both their label and
  switch indicator, including settings, ally capabilities, movement lock,
  original-asset preferences, and keyboard Caps.
- Active characters in the same dungeon room share out-of-combat buff support,
  including both co-op parties when together. Urgent ally support goes first;
  useful cheaper mass casts precede self-casts, followed by the cheapest
  eligible **All** helper. Buffs use exact affordability without a healing-SP
  reserve, so automatic buffing can spend all available SP.
- Existing AI-enabled buffs migrate to **All**, even if their old Auto checkbox
  was off. Explicit new modes are preserved when saving and switching control.
- Automatic human combat defaults choose **Attack** when enabled, otherwise
  **Tank** when enabled, otherwise **Defend**. Manually selected stances remain
  in effect during the encounter.
- Local party/world saves run in the background to reduce pauses during
  movement, town visits, and sales. Pending saves coalesce to the latest state;
  coherent checkpoints and recovery protection are retained.
- Tavern cards scroll horizontally and show every saved character's guild
  levels, including an active guild at level zero.
- Store sale lists and receipts show the item's gross offer consistently;
  actual party sharing and ally expenses are unchanged.

### Fixed
- Leaving the game, switching apps, and Android Back flush the latest local
  save without waiting for a cloud upload.
- Ally capability and spell-mode changes preserve menu controls, scroll
  position, and focus instead of jumping back to the top.
- Mass Levitate, Mass Sight Veil, and Mass Protection affect eligible party
  characters, not charmed monsters, matching the original game. Automatic
  casting no longer spends SP solely for ineffective companion buff entries.
- Characters on different cells of a valid area-zero room can share buffs.
  Characters in other rooms or on other floors remain excluded.
- An already-buffed character can use a mass-buff item to help an unbuffed
  character in the actual participating party.
- Mobile slide-to-activate gestures toggle Caps and ally-menu switches
  correctly without double-activating ordinary taps.
- Compact spell lists retain readable names, aligned SP costs, and accessible
  buff controls without shrinking fonts.

## [0.1.71] — 2026-10-14

Recruit your own characters, build larger solo parties, and switch control
without leaving the dungeon.

### Added
- Other saved characters with compatible alignments appear in the Tavern,
  with their equipment shown alongside their character details. Hire them
  without a generated ally's recruitment fee.
- Single-player parties support up to three allies and eight monster
  companions. Each co-op player can hire one ally and keep four monsters.
- Expanded solo parties use a scrollable left sidebar for allies and companions.
- Switch control to a living, active saved party member in town or the dungeon.
  The character keeps their own equipment, progression, inventory, and bank;
  the original character remains the party's save anchor.
- Town party exchange supports items and bank gold between real characters,
  with an amount scroller capped at the sender's bank balance.

### Changed
- Saved recruits use the existing ally AI while retaining their own character
  progression. Their personal companion rosters remain inactive while hired.
- Party members and monsters exceeding the current mode's limits are parked
  rather than discarded, with reunion and dismissal support.
- Dungeon income is shared among eligible participants in the encounter;
  shared town sales credit the appropriate characters' banks.
- Monster kills by any party member or companion count toward the involved
  party members' monster quests.
- Canonical party members and the shared world are saved together through a
  recoverable local or cloud transaction. Newer or incompatible save data is
  rejected rather than overwritten.

### Fixed
- Saved recruits receive normal individual death and town recovery, using their
  own banks, including when a parked character rejoins in town.
- Party identification and perception consider every living active ally.
  Consumable stat gains no longer give saved recruits free mirrored increases.
- Replacing a chest-opening command cancels only the issuing character's
  opening; switching control preserves committed actions and the original opener.
- Switching characters saves both co-op players' live encounters, including
  encounters started after teleporting, so they survive reloading.
- Interrupted save preparation and blocked cleanup retain recovery journals.
  A failed journal deletion can no longer turn a committed save into a rollback
  or delete a newly saved character.
- Recovery-required parties cannot be retired, deleted, or mutated before
  recovery and reload.

## [0.1.69] — 2026-10-12

Mage allies, targeted item spells, and more reliable companion support.

### Added
- Mage is available as a primary or secondary Tavern ally guild, subject to
  the existing race, alignment, and guild eligibility requirements.
- A new ally **Charm** toggle controls automatic recruitment of suitable
  monsters during hostile combat and binding maintenance outside combat.
- Owned companions show qualitative binding/contentment assessments, clearer
  stability-face indicators, and a distinct permanent-binding icon.
- Optional **Use library knowledge to filter available spells** setting filters
  manual enemy spell choices using the acting player's monster knowledge.
  It is off by default and does not change automatic ally spell decisions.
- Friendly and peaceful monster-group buttons can select offensive spell and
  item targets without provoking the encounter.

### Changed
- Learned Control, Restrain, and Domination are cast on a selected companion
  through its context menu, rather than the generic Cast list or action bar.
- Spell-casting items used from inventory, equipped gear, or the hotbar offer
  useful recipient, destination, or locate/retrieve target pickers as needed.
  Binding items, including Life Domination, select a specific companion.
- Offensive spells and spell-casting items retain the selected monster group
  when a peaceful encounter becomes combat.
- Raise-item pickers distinguish dead characters, carried companion bodies,
  and dead roster companions.

### Fixed
- Manual spell availability and peaceful casting now respect the current
  encounter, recipient state, and original combat restrictions.
- Ally behavior and per-spell toggle changes made during combat apply to the
  live ally and remain in effect after combat ends.
- Shared co-op ally support preserves live HP, SP, and ailments instead of
  reverting to stale saved state.
- Item targeting preserves the actual item and companion across normal combat
  rounds; canceled or invalidated requests spend no charges. Newly created
  companion instances no longer report missing identity-metadata errors.
- Equipped-only spell items work from the hotbar, and successful item revival
  clears the ally's downed state.
- Item relocation settles the outgoing encounter and activates the destination
  room's encounter instead of carrying the old fight into the new room.
- NPC status icons keep font-relative sizing without the image-unit API
  dependency that could prevent the dungeon script from loading.

## [0.1.65] — 2026-10-11

More ally guild choices, exploration support, and clear cursed-item removal.

### Added
- Optional **Indestructible equipped items** setting protects equipped items
  from destruction.
- Optional **Don't restore drained stats in town** setting preserves temporary
  player stat drain instead of clearing it on returning to town.
- Seeker and Wizard are available as primary or secondary Tavern ally guilds.
  Seeker pairs with Warrior, Sorcerer, Healer, Paladin, Villain, Ninja, Thief,
  and Scavenger. Wizard pairs with Thief, Warrior, Ninja, Paladin, Scavenger,
  Healer, and Villain. All pairings work in both directions and still respect
  the original guild eligibility requirements.
- Villain allies can also pair with Sorcerer and Scavenger; Paladin allies can
  also pair with Scavenger.
- Context-sensitive ally commands for Depth Perception, Ethereal Portal,
  Find Direction, Displacement, and Teleport. Allies pay the spell cost while
  the effect applies to their owner; only currently usable commands appear.

### Changed
- Ally support AI can maintain levitation outside hostile combat with Feather
  Essence or Mass Levitate when buffs are enabled and spell/SP gates allow it.
- Newly offered Villain allies always have an allowed secondary guild, either
  leveled or pending.

### Fixed
- Auto-attached miscellaneous items such as Ball and Chain now appear as
  equipped items rather than unequipped inventory.
- Attached cursed items can be detached for the original removal fee through
  the General Store, Bank, or Character Panel, then sold or banked normally.
  Detachment works with a full backpack and does not duplicate the item.

## [0.1.60] — 2026-10-01

Clearer dungeon maps, reliable guild crest charges, and smoother spell travel.

### Added
- An offline biome-review atlas can be generated from the original dungeon
  maps for design review; it does not change the in-game dungeon or encounters.

### Changed
- The repository MIT License is now explicitly limited to the original
  distribution-site, documentation, and project-authored media files committed
  here. Downloadable game binaries and GitHub release assets are governed by
  the new End User License Agreement instead.
- `EULA.txt` is attached to every existing release and will be included in
  future Windows release archives.

### Fixed
- Ethereal Portal and other relocation spells now apply destination-room
  encounter effects immediately instead of waiting for the character to leave
  and re-enter the room.
- Monster names use more natural plural forms, including Hero and Goblin Shaman.
- Water and quicksand are both visible on dungeon-map cells where they overlap,
  with distinct wave patterns.
- Newly awarded guild crests start with their full charges. Depleted crests
  carried or equipped by the character recharge on returning to town.

## [0.1.55] — 2026-09-14

Accurate ownership attribution and release-version reporting.

### Changed
- The game’s About dialog now displays the version stamped into each release
  build from the project’s git-derived release version.
- Legal notices now identify Decklin's Domain as the current owner of the
  _Mordor: The Depths of Dejenol_ IP and related games. _Depths of Dejenol_ and
  _Darkness Awakening_ are attributed as Decklin's Domain Ltd. trademarks.

### Fixed
- The release build now verifies that the Godot project version used by the
  About dialog exactly matches the git-derived release version before export.

## [0.1.54] — 2026-09-14

More reliable dungeon navigation, clearer town item lists, and better Seer
guidance.

### Changed
- The Bank’s stored-item list now uses the same class-based headings and
  alphabetical item order as the General Store.
- In both the Bank and General Store, equipped items appear beneath their
  individual equipment-slot heading; backpack items appear under
  **Unequipped Inventory**.
- After a successful Seer monster search, entering a room that can spawn the
  target now rolls a direct encounter chance before ordinary monster-type
  selection. Misses raise that chance from 20% to 40%, 60%, then 80%.

### Fixed
- Face-marker squares now show the player facing the forced direction both
  while lost and when the map is rotated normally.
- Cursed miscellaneous loot that must attach itself—such as Ball and Chain—now
  attaches and applies its effects immediately, as in the original game.
- The Seer no longer recommends an item carrier when that monster cannot
  generate a chest capable of producing the requested item.
- Recruited-ally status icons now use the Godot 4.7 RichTextLabel image-unit
  API and no longer prevent the dungeon scene from loading.
- Data validation now reports missing map data explicitly instead of failing
  while examining a linked teleporter or chute.

## [0.1.46] — 2026-09-10

Clearer teleporter map knowledge.

### Changed
- A teleporter confirmed random by use now appears bright green in the dungeon
  and Library maps. Purple remains an unknown destination type; cyan remains a
  used fixed teleporter. The green state is shared across characters and does
  not apply when co-op temporarily converts a fixed teleporter into a random
  relocation.
- Library teleporter destination-cell highlights are now cyan, matching the
  used fixed-teleporter glyph rather than using the player/map-selection yellow.

## [0.1.44] — 2026-09-10

Remembered teleporter destinations, clearer map edges, and more reliable
stolen-gold recovery and automatic buffs.

### Added
- Fixed teleporters used while the source position and floor are known now
  appear cyan in the dungeon and Library maps. Knowledge is shared across all
  characters; random teleporters and unrecorded uses retain their usual color.
- When a fixed teleporter's arrival position and floor are known, the Library
  remembers its immediate destination. Click/tap the source, or use
  keyboard/gamepad navigation, to select the destination floor and highlight
  its cell. Facing loss alone does not prevent learning, and later lost arrivals
  do not erase learned destinations. Older saves remain compatible and start
  with no recorded teleporter history.

### Fixed
- Map edges containing both a wall and an ordinary door now display as walls,
  matching their blocked movement behavior. Genuine discovered secret doors
  retain their wall-and-door appearance.
- Recoverable stolen gold is added after treasure scaling, rather than being
  multiplied with ordinary treasure. Recovery is reported when the gold is
  paid out, using the original game's message wording.
- Missing auto-enabled buffs are retried after a Blackout trap and after combat
  ends safely. Active buffs are not cast again, and escaping into another
  hostile encounter does not trigger casts between the two combats.

## [0.1.38] — 2026-09-07

More reliable touch scrolling in spell lists.

### Fixed
- The enlarged button-text preview no longer remains stuck on screen when
  touch-scrolling the dungeon or character spell lists. Starting a scroll
  dismisses the preview, including gestures that begin between spell rows.

## [0.1.37] — 2026-09-07

More reliable cloud-save history across devices, safer touch scrolling, and
clearer item details.

### Added
- Completely identified items now show their special-effect summary in item
  details: stat modification or restoration of 50 or 200 spell points, as
  appropriate.

### Changed
- Cloud saves now track each file's history across devices. A version that
  incorporates all changes from the other version is selected automatically,
  even when different devices last saved them. Independent edits and deletion
  conflicts still require review; older cloud-save formats remain readable.
- Explicit cloud conflict choices record both histories and the chosen content,
  helping prevent the same content conflict from reappearing. This does not
  merge character or world gameplay data.

### Fixed
- Offline save edits now retain their inherited cloud history and persist a new
  revision before synchronization; retries reuse the revision for unchanged
  content. Cloud-state recovery is also more robust after interrupted writes.
- Dragging a touch-scrollable list no longer activates the button where the
  gesture began, preventing accidental spell casts while scrolling.
- Hennart's monster portrait no longer has letterboxing and is properly framed
  at full square resolution.

## [0.1.33] — 2026-09-06

Faster and less intrusive cloud saves, more reliable input hints, and several
dungeon and ally-behavior corrections.

### Changed
- Cloud save objects are now gzip-compressed independently and small files use
  one-request multipart uploads, substantially reducing synchronization time
  while retaining compatibility with older uncompressed manifests.
- Cloud manifests now record a per-installation writer identity and monotonic
  revision. When both variants came from the same installation, the newer
  revision is selected automatically instead of showing an unnecessary
  conflict-choice screen.
- An ally's decision to cast **Charm of Opening** now depends on spell
  availability, its enabled setting, and SP cost—not thieving competency.
  Choosing the best character to physically open the unlocked chest remains a
  separate decision made after either the player or ally casts the spell.

### Fixed
- While lost, walking into a wall no longer marks the unseen cell beyond that
  wall as discovered.
- Touch-only Android devices no longer show keyboard key-cap hints. Connecting
  and using a physical keyboard still enables them.
- The Z/X/C/V hints on monster-group buttons no longer blink between combat
  refreshes. The four rows, target dots, and glyphs now remain mounted while
  their labels and group bindings update in place.

## [0.1.27] — 2026-08-16

Guild Hall touch reliability and clearer action availability.

### Changed
- Item details now show an item's `(g)`, `(n)`, or `(e)` alignment marker in
  red when it is opposed to the current character and would become cursed when
  equipped.
- Quest forfeiture now requires an explicit confirmation that explains the
  accumulated XP progress and guild levels that will be lost.

### Fixed
- On Windows touchscreens, the enlarged button-text preview no longer remains
  stuck on screen after pressing **Make Level**.
- Rebuilding the Guild Hall action area after **Re-Acquaint** can no longer
  reuse the same touch contact to activate the replacement action or dismiss
  its result dialog.
- **Make Level** remains visible but disabled when the character has enough XP
  but cannot afford the fee, with the missing-gold reason shown beside it.
- **Join**, **Re-Acquaint**, and pinned-quest **Forfeit Quest** actions remain
  visible but disabled while cursed equipment blocks them, with an explanation
  telling the player to remove the cursed items.
- A cursed-item-blocked guild join no longer moves gold out of the bank before
  failing.

## [0.1.26] — 2026-08-11

Cloud-save interoperability and startup usability fixes for Windows and
Android.

### Added
- The main menu now shows a prominent animated status panel while cloud saves
  are being checked. It replaces the game-start buttons temporarily rather than
  extending the menu over the title artwork.

### Changed
- Windows and Android now use OAuth clients from the same Google Cloud project,
  allowing both platforms to see the same hidden Google Drive save data.
- Startup cloud checks are faster: manifest metadata returned by Drive is
  reused, and orphan-file maintenance is deferred until a manual sync or save
  publish.
- Google Drive manifest concurrency now uses Drive file versions and
  copy-on-write replacement, matching the behavior supported by Drive API v3.

### Fixed
- Cloud saves downloaded on a new Windows installation now refresh the main
  menu and enable Continue and Load Character correctly.
- Legacy combined-format save files no longer obscure valid split character and
  world saves after migration.
- Running without Google Drive authorization or network access no longer traps
  the player at the startup gate; local offline play remains available.
- Fixed a startup crash caused by endlessly rescheduling cloud publishing when
  authentication was unavailable.
- Fixed manifest-read races and preserved the replacement manifest's Drive
  version during duplicate reconciliation.

## [0.1.20] — 2026-08-09

Cloud saves and expanded signed release builds for Windows and Android.

### Added
- **Google Drive cloud saves** now use the private `appDataFolder`, sharing save
  data across Windows and Android. Files sync individually through an
  ETag-protected manifest, with conflict resolution, migration backups, and
  conservative cleanup of orphaned files.
- Windows OAuth uses **PKCE**, with refresh tokens protected by **DPAPI**;
  Android authorization uses **Google Identity**.
- Windows releases now include both **x86-64 and ARM64** builds, and Android
  releases include a **release-signed APK**.
- OAuth and signing credentials can be carried between repository checkouts in
  a repository-portable release vault encrypted with **AES-256-GCM**.

## [0.1.17] — 2026-07-27

An engine upgrade plus a round of combat-readability polish: things that take
damage now visibly react.

### Added
- Taking damage now **shakes** the thing that was hit. Alongside your own status
  bar, this now covers your **ally line**, each **companion entry**, and each
  **monster group** in the encounter panel — each one reacting to its own
  damage, so you can see at a glance which group your attack actually landed on.
  The strength of the shake scales with how hard the hit was and how close to
  death the target is. In co-op both players' panels react independently.

### Changed
- The game now runs on **Godot 4.7.1** (up from 4.6.2).
- Ally affliction icons now **scale with the interface font** instead of staying
  a fixed size, so they stay legible when the UI is scaled up on phones and TVs.
- A gamepad can no longer drive your character while the **game window is not
  focused**.
- On Android the **Godot boot splash is gone** — the system splash stays up
  until the game is ready, so startup no longer shows two splash screens.

### Fixed
- Corrected the alignment of **friendly-monster group portraits** when the peace
  sign is shown: with a single group the portrait now sits exactly where it does
  in a fight, with the peace sign to its right, instead of being pushed off
  center. (With three groups the whole block stays centered — there is no room
  for the peace sign to hang off the side.)
- Keyboard key-cap hints on the **monster group buttons** no longer flicker in
  the wrong place between turns.

## [0.1.12] — 2026-07-13

A large playtest pass (dungeon levels 1–4): 20 fixes plus 5 new ally-focused
features.

### Added
- **Healer/Sorcerer** (and Sorcerer/Healer) is now a valid recruited-ally guild
  combination — an ally that can both heal and cast resistances.
- Allies with **defensive casting** enabled now cast their **Resist** spells on
  you and on each other before and during fights.
- A new ally command to **force a recruited ally to cast Charm of Opening** on
  the current locked chest (they still cast it automatically when it's cheap).
- **Per-spell checkboxes** in the ally spell list (Character screen) to stop an
  ally from casting a specific spell.
- Recruited allies now **help identify** monsters and items — identification uses
  the best identifier among you and your living allies.
- The character screen now shows your **actual current number of combat swings**
  alongside the guild competency ratings.
- A **gamepad binding** for the "remove cursed item" action.
- In the store's buy list, **left/right (d-pad)** now jumps to the previous/next
  item category.

### Changed
- **Guild Abilities** are now shown as percentages (`n%`) on the character
  screen, tavern cards, ally details, and the Hall of Fame mastery records.
- The ally command menu is now a **single list** — Charm of Opening at the top
  (only when a locked chest is present and the ally can afford it), then every
  heal/cure/buff you can cast on that ally — titled by the ally's name. Spells
  you can't currently cast are **hidden** instead of shown greyed out.
- The Guild Hall HP line now names the CON bonus and reads
  "Grants X HP + CON bonus until level Y, then Z HP".
- The Guild Hall no longer lists ratings of 0.
- **Drained ally** stats (and the guild access that depends on them) are now
  restored on town entry, just like the player's — allies no longer lose spells
  or their secondary guild after being drained.
- Recruited allies can **never lose guild levels** when their experience is
  updated.

### Fixed
- No longer **dying right after taking the stairs** — a stale pending encounter
  from the previous level could act against your just-arrived character.
- Corrected the **horizontal alignment** of friendly-monster group portraits.
- Action and hotbar buttons are now **disabled for spells you can't currently
  cast** (for example, stats too low) instead of failing after you click them.
- The **Forfeit Quest** button now appears — and is labeled "Forfeit Quest"
  rather than "Make Level" — when you're at the level cap with a pending quest.
- The forfeit dialog no longer shows literal `%s` placeholders.
- **Hall of Fame** stat and HP records keep updating when the same holder
  improves past their own previous record.
- An ally with no usable weapon now **defends** instead of making an ineffective
  empty-handed attack; gear unequipped because of low stats is re-equipped on
  town entry.
- Keyboard and mouse hints only appear after a keyboard or mouse is actually
  used — phones no longer show them by default.
- Popup buttons are now **large enough to tap** in mobile and touch modes.
- Items you **sell to the store** now always appear in the Library.
- The Library now says a creature was last seen on **"Level N"** instead of a
  bare number.

## [0.1.10] — 2026-06-30

### Added
- Player help & guide: a per-screen how-to set under `docs/help/`, with a
  Quickstart, a per-page "differences from the original" section, and this
  changelog. Linked from the project README.
- Guild Hall details now show, for each guild: the HP gained per level
  ("Grants X HP until level Y, Z HP after level Y"), how likely the guild is to
  assign a quest as a level-up requirement, and its XP requirement normalized to
  Nomad (Nomad = 100%, e.g. Warrior 200%).
- Main menu **Help** button that opens the online Player Help & Guide
  (this GitHub Pages site) in your browser.

### Changed
- Character creation now shows each race's XP cost as a "XP Penalty: N%"
  relative to Human (the fastest learner) instead of the raw experience
  multiplier — Human 0%, Morloch 6%, … Troll 26%.
- The dungeon combat log now groups related messages for the same
  actor/round onto a single wrapped line — a character's attack swings, a
  round of monster attacks, companion actions, a chest's contents, and
  "Victory!" plus its gold — making better use of the limited log height.

### Fixed
- Monsters that turn hostile via the per-tick aggression roll now get their
  faithful free opening strike on that tick (the party's first action is skipped
  that round), matching the original game.
- Removed a duplicated "You walk away." message that could appear when leaving
  a fight.

## [0.1.3]

Baseline for this changelog. Earlier history is not itemized here; tracking
starts from this release going forward.
