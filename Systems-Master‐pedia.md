## 1. Rocks & Spawning Ecosystem
_Rocks are the central world entity — the root of the gameplay loop._

**Core Archetypes / Categories (baseline progression)**:
Pebble → Small → Mid → Large → Boulder → Monolith → Titanstone → Terralith.
Special types include Daily Rocks (per-player, respawn every 24h), Event Rocks (temporary themed variants), and Quest Rocks (spawned via contract scripts). 

**Mechanical Differences**:
Each tier has its own DRNG weight multipliers, required player level, minigame difficulty, and creature size bias. Pebbles are non-flippable collectibles (slingshot ammo). Small to Terralith define the main curve from common to ultra-rare. Event/Daily/Quest rocks bypass normal spawn logic via Config overrides.

**Spawning Logic**:
Rocks spawn from invisible SpawnAttachments placed across the map, filtered by biome tags. A RockSpawner script handles interval-based spawning that scales with server player count, total existing rock density, and per-biome caps. Rock definitions reference Config.Rocks for weights, rarity, VFX style, and eligible creatures. & For scalability, the spawning will scale based on #of SpawnAttachments, making game updates easy. (Builders add more attachments on new area of map -> script automatically calculates that higher rock spawn rates are needed)

**Special Triggers**:
* Daily Rock: Per-player check on local time; one spawns nearby each day.
* Event Rocks: Activated via Config.Events; can alter global rock appearance or rates.
* Quest Rocks: Spawn dynamically near quest targets using a weighted random attachment search.


***

## 2. Weather & Time Systems
_Weather and time are server-wide state machines that influence DRNG odds, lighting, and ambience._

**Weather List**:
* Sunny, Storm, Heatwave, Fog, Aurora, Solar Eclipse, Lunar Eclipse, EventWeather (reserved).

**Durations & Transitions**:
* Each weather has a base duration (e.g., 5–15 min) and smooth transitions using LightingService interpolation.

**Mutation Influence**:
* Each weather modifies mutation odds (e.g., Storm +0.05 to Stormy, Sunny +0.03 to Solar). These modifiers are stored in Config.Mutations.

**Time-of-Day Phases**:
* Morning → Noon → Dusk → Night → Late Night, each affecting DRNG weighting (e.g., Shadow mutations +night).

_Optional dynamic events include rainbows (after storms) or auroras (after multiple storm cycles)_.

_It's important to note that for the sake of vibrance & retention, brighter events like sunny will be more common, & night time will last shorter than day. _


***

## 3. Biomes
_Biomes provide spatial and thematic diversity._

**Planned Biomes**:
Forest, Coast, Desert, Swamp, Mountain, Meadow, Event Biome (rotating).

**Each biome config defines**:
* Rock spawn density and chosen rock models.
* Creature weighting tables.
* Local ambience (fog color, soundscape, music).

Lighting presets and sound zones update dynamically when players cross biome boundaries.


***


## 4. Player Progression System
_Progression is long-form and non-linear, rewarding exploration and collection._

**XP Sources**:
* Flipping rocks, discovering new species, finding rare mutations, completing quests/events, decorating terrarium.

**Level Curve**:
* Starts fast for onboarding; exponentially slows past level 200; theoretical cap ~500.

**Unlock Table Examples**:
* Lv10: +1 Pet Equip Slot
* Lv20: +3 Inventory Slots
* Lv250: Prestige cosmetic aura

**Player Stats**:
Level, XP, ClickMultiplier, LuckMultiplier, ClickSpeedCap, EquippedPetBuffs, Coins, Fireflies, Pebbles

**Advanced Stats**:
TimePlayed, RocksFlipped, CreaturesCaught, 

_Alongside various other obvious storage related stats & systems like inventory, plot saving, terrarium saving, etc._


***


## 5. Inventory Framework
_Universal inventory capable of storing multiple item types and metadata._

**Categories**: Pets, Gear, Materials, Décor & their position, Quest Items & Quest Progress.
**Schema**: { ID, Type, Name, Rarity, Modifiers, Owner, Timestamp, Provenance, Tradeable, Equipped }.

_Inventory expands via level-ups or Robux purchases._
**Equip logic supports**:
* Up to N equipped pets (scaled by level).
* One active tool.
* Optional cosmetic slot (hat/accessory).


***

## 6. Quest / Contract System
_Quests contextualize exploration through modular objectives._

**Tutorial Chain**:
Flip Your First Rock → Capture → Bring To Terrarium → (Optional Bonus for +N coins Have a Friend Visit Your Terrarium.). (invite players bonus)

**Contracts**:
* Task templates include Flip, Capture, Discover, Decorate, Find, Trade, or Weather-specific challenges.
* Rewards: XP, coins, décor, event currency, unique mutations.
* Contracts stored in Config.Quests and instantiated per player.
* Supports daily, weekly, and limited-time rotations.

Placeholder NPCs: NPCs found throughout the map will give out specific quests.


***

## 7. Event Framework
_Handles all temporary or global occurrences._

**Event Types**:
* Community (global rock flip goal).
* Server (temporary storm intensification).
* Global (new biome unlock or crossover, NPC region / questline etc).

**Activation**:
Triggered via Config.Events with realtime start/end timestamps.

**Rewards**:
Participation (base rewards) and Top Contributor (exclusive pets or décor).

_Events can temporarily override spawn rates, weather cycles, or introduce unique rocks._



***


## 8. Terrarium System
_The mid to late-game sandbox and passive income system._

**Slots & Capacity**:
Defined by player level or upgrades. Each pet contributes Happiness and IncomeRate.

**Economy Loop**:
Income = BaseRate × Happiness × MutationBonus × DécorMultiplier.
Overcrowding decreases Happiness.

**Furniture Categories**:
Plants, Lighting, Toys, Structures, Seasonal.

**Roaming AI**:
Simple navmesh wander using per-pet animations.

**Future additions**: player visits, “Like” interactions.


***


## 9. Trading & Social
_Interaction systems that create community and economy._

**Player Interaction**:
* Proximity prompts open a radial menu with “Trade,” “View Stats,” “Visit Terrarium.”

**Trade Flow**:
* Drag-and-drop offers → dual confirm → countdown lock → final accept.

**Social Stats**:
* Displayed on hover: Rocks Flipped, Index %, Terrarium Value, Playtime.

**Leaderboards**: 
* server (local top 10) and global (via DataStore).


***


## 11. Economy & Currency
_Multiple currency types with clear sinks and non-predatory flow._

**Currencies**:
* Coins (core, universal).
* Fireflies (rare, for NPC trades).
* Pebbles (crafting/projectile).
* Event Tokens (temporary).

**Sources**: Flips, quests, terrarium income, events.
**Sinks**: Décor, upgrades, rename tokens, cosmetics.

Economy Config defines exchange rates, drop weights, and inflation caps.


***


## 12. Index / Collection System
_Progress tracking and retention layer._

**Schema**: { CreatureID, DiscoveredBy, DateFound, Biome, Mutation, Rarity(DRNG), Weight }.

**UI Tabs**: All | Biome | Mutation | Size | Date.
Undiscovered entries show silhouettes; discovered entries show stats and “Found By.”

**Rewards**: completion XP, titles, décor, or passive buffs.


***


## 13. Audio & VFX Framework
_A shared effect system for ambience and feedback._

**Sound Groups**:
UI, Ambience, Weather, Creatures, Terrarium.

**Event Hooks**:
FlipStart, FlipSuccess, CaptureSuccess, CreatureReveal, TerrariumIncome.

**VFX Pool**:
DustPoof, RockBreak, Sparkle, GlowBurst, MutationFlash.

_Volume curves and priorities defined in Config.Audio_


***


## 14. Security / Data Handling

Foundation for safe persistence.

local PROFILE_V1 = {
  SchemaVersion = 1,
  CreatedAt = os.time(),         -- set on first create
  LastLoginAt = os.time(),       -- update on join
  DailyResetAt = 0,              -- epoch of last daily reset (for Daily Rock, dailies)
  Locale = "en",                 -- future localization

  -- Core Progression
  Level = 1,
  XP = 0,
  Prestige = 0,                  -- cosmetic-only later
  Titles = {},                   -- unlocked title ids
  Badges = {},                   -- unlocked badge ids

  -- Currencies (map so we can add new ones without schema rewrite)
  Wallet = {
    Coins = 0,
    Fireflies = 0,
    Pebbles = 0,
    EventTokens = 0,             -- rotates by event id in EventState if needed
  },

  -- Inventory buckets
  Inventory = {
    Pets = {},                   -- array of Pet objects (see PET_SCHEMA below)
    Gear = {},                   -- array of Gear items (see GEAR_SCHEMA)
    Materials = {},              -- [{Id="Scrap", Qty=123}, ...]
    Decor = {},                  -- array of Decor items (placeable in Terrarium)
    QuestItems = {},             -- ephemeral quest items (small)
    Capacity = {                 -- scalable limits
      Pets = 3,
      Gear = 20,
      Materials = 9999,
      Decor = 10,
    },
  },

  -- What the player is actively using/wearing
  Equipped = {
    Pets = {},                   -- array of PetUIDs (ordered slots)
    ActiveTool = nil,            -- GearUID
    Cosmetics = {                -- future-safe
      Hat = nil,                 -- AccessoryUID
      Aura = nil,
      Trail = nil,
    },
  },

  -- Terrarium state
  Terrarium = {
    Theme = "Default",
    Slots = 1,                   -- number of terrarium rooms/plots
    Rooms = {                    -- array: each room has layout + placed items
      -- see TERRARIUM_ROOM_SCHEMA below
    },
    IncomeBank = 0,              -- unclaimed accrued income
    LastIncomeTs = 0,            -- timestamp for offline accrual cap
  },

  -- Creature Index / Collection log (lightweight and queryable)
  Index = {
    Discovered = {               -- set-like table: [CreatureId]=true
      -- Lizard=true, Worm=true
    },
    FirstFoundTimestamps = {     -- [CreatureId]=epoch (for “First Found By” proofs)
    },
    Milestones = {               -- e.g., {ForestSet=true, SizeSmallMaster=true}
    },
  },

  -- Quests & Contracts
  Quests = {
    Tutorial = {                 -- one-time, linear
      Stage = 0,                 -- 0=not started; increments through steps
      Completed = false,
    },
    Dailies = {                  -- regenerated at daily reset
      Active = {},               -- [{Id="FlipStorm50", Progress=12, Goal=50, ExpiresAt=...}]
      CompletedToday = {},       -- [QuestId]=true (for UI badges)
    },
    Weeklies = { Active = {}, CompletedThisWeek = {} },
    ResearchContracts = {        -- long-form, multi-step contracts
      Active = {},               -- [{Id="StormStudyA", Step=2, Data={...}}]
      Completed = {},            -- [ContractId]=true
    },
  },

  -- Events & Community participation
  Events = {
    ActiveFlags = {},            -- [EventId]=true
    Contributions = {},          -- [EventId]={ Rocks=1234, Rank=10023 }
    RewardsClaimed = {},         -- [EventRewardId]=true
  },

  -- Trading & Social
  Social = {
    Stats = {
      RocksFlipped = 0,
      CreaturesFound = 0,
      TradesCompleted = 0,
      TerrariumLikes = 0,
      TimePlayed = 0,            -- seconds
    },
    TerrariumVisits = {          -- simple counters
      Sent = 0,
      Received = 0,
    },
    FriendsVisited = {},         -- [UserId]=lastVisitedEpoch (optional)
  },

  -- Player Settings (client UX & accessibility)
  Settings = {
    VFXLow = false,
    HoldToFlip = false,          -- accessibility alternative
    TextScale = 1.0,
    MusicVolume = 0.6,
    SFXVolume = 0.8,
    ColorSafeMode = false,       -- colorblind-friendly palette
    ShowTooltips = true,
  },

  -- Monetization safety & entitlements
  Entitlements = {
    Gamepasses = {},             -- [GamepassId]=true
    DevProductsLedger = {},      -- [DevProductId]=count (for chargebacks/double-grant prevention)
    Unlocks = {                  -- non-store unlocks (e.g., “ExtraEquipSlots”)
      ExtraPetSlots = 0,
      InventoryUpgrades = 0,
    },
  },

  -- DRNG personalization (pity/luck that should persist across sessions)
  LuckState = {
    BadLuckPity = 0,             -- increases on misses, resets on hit
    Streaks = {                  -- optional telemetry that might influence pity
      NoMutationFlips = 0,
    },
  },

  -- Audit / Provenance (lightweight in profile; heavy logs server-only)
  Audit = {
    LastTradeAt = 0,
    LastRenameAt = 0,
    LastDailyRockAt = 0,
  },
}



Fail-Safes:
Auto-save every 60s; manual save on exit.
Audit log for trades and purchases.
Server validation for all client RemoteEvents.

_Exploit prevention via rate limiting, distance checks, and deterministic DRNG seeds._


**Pet object (stored in Inventory.Pets)**
local PET_SCHEMA = {
  UID = "pet_<guid>",            -- unique per instance
  CreatureId = "Lizard",
  Name = "RandomizedName",
  Gender = "Male",               -- "Female" | "Unknown"
  Weight = 0.73,                 -- kg or abstract units
  Color = "Moss",                -- base color/breed unless overridden
  Mutation = nil,                -- "Solar" | "Storm" | "Shadow" | nil
  FoundAt = {
    Epoch = os.time(),
    RockType = "Large",
    Biome = "Forest",
    Weather = "Overcast",
    TimeOfDay = "Dusk",
    FoundBy = 1234567890,        -- original owner userId
    RarityDisplay = "1 in 14,394" -- string shown at capture time
  },
  Bond = {
    Level = 1,
    XP = 0,
  },
  Flags = {
    TradeLocked = false,         -- e.g., new-capture cooldown
    FirstDiscoverer = false,     -- cosmetic honorific
  },
}

**Gear item (stored in Inventory.Gear)**
local GEAR_SCHEMA = {
  UID = "gear_<guid>",
  GearId = "BugNet_T1",          -- config-driven
  Modifiers = {                  -- affect minigame/capture range etc.
    ClickMultiplier = 0.10,
    CaptureRange = 2.0,
  },
  Durability = { Current = 100, Max = 100 },  -- optional
  Cosmetic = { Skin = nil },     -- future skins
  Equipped = false,
}

**Terrarium room**
local TERRARIUM_ROOM_SCHEMA = {
  RoomId = 1,
  Theme = "Default",
  Placed = {                     -- array of placed decor
    -- { DecorUID="decor_<guid>", DecorId="Lamp_Mushroom", Pos={x=0,y=0,z=0}, Rot=0 }
  },
  Roaming = {                    -- which pet UIDs roam here
    -- "pet_<guid>", ...
  },
  Happiness = 1.0,               -- 0..1 for income multiplier
}
