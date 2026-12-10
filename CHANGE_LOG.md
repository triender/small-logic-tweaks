# 🛠️ Unreleased (Đang phát triển)

---
# 🐛 Bugfixes & Stability Update (Version 1.6.1)

### 🔧 Fixed
* **[Only for 26.3] Item Tag Path:** Migrated `#small_logic_tweaks:magma_cookable` tag to `tags/item/` and standardized raw meat item IDs to `minecraft:beef`, `minecraft:porkchop`, `minecraft:chicken`, `minecraft:mutton`, and `minecraft:rabbit` for full Minecraft 26.3 parity.
* **Timber Region Protection Support:** Routed Timber multi-block tree felling through `ServerPlayerGameMode#destroyBlock` with a re-entrancy guard so region-protection mods and plugins can intercept or cancel chopped blocks.
* **Adventure Mode Respect:** Added build-permission checks (`player.mayBuild()`) to Bone Meal propagation, Concrete Hydro-Hardening, and Dirt Reversion right-click interactions so players in Adventure mode cannot bypass build restrictions.
* **Overworld Phantom Prevention:** Added a Phantom spawner guard to prevent Phantom spawns outside the End even when leftover `TIME_SINCE_REST` stats exist from prior vanilla saves, and reset leftover Overworld insomnia stats on player join.
* **Jungle Sustainability Vanilla Fallback:** Replaced the static vanilla `jungle_leaves` loot override with a conditional runtime loot replacement hook (`JungleLootHelper`), preserving vanilla and third-party mod loot when `ENABLE_JUNGLE_SUSTAINABILITY` is disabled.
* **Poisonous Potato Composter Fill Rate:** Fixed `DataComponents.COMPOSTABLE` for Poisonous Potatoes using `ContextIntProviders.COMPOSTABLE_MEDIUM` instead of a constant `65` layers, matching vanilla Potato's 65% chance per item instead of instantly filling the Composter.
* **Unmodded Server Client Prediction:** Clients joining a vanilla or unmodded server now keep client-side tweak prediction disabled until a mod config sync packet is received, avoiding false client-side action predictions.
* **Kitchen Registry Cleanup:** Cleared dimension-scoped cooking reservations in `KitchenRegistry` on server stop to prevent stale reservation state across world reloads.

### 🛡️ Security
* **Config Validation Hardening:** Added null-safety and `[1, 72000]` tick range clamping for `magmaCookTimes` entries in `SmallLogicTweaksConfig` during loading and validation.

### ⚙️ Changed
* **[Only for 26.4] Minecraft 26.4 Support:** Ported to Minecraft 26.4 (Fabric Loader `0.20.1`, Fabric API `0.169.2+26.4`). The 26.4 build ships for **Fabric only**; Quilt and NeoForge builds will follow once those loaders support Minecraft 26.4.
* **[Only for 26.3] NeoForge & Quilt Platform Support:** Upgraded NeoForge target from `26.3.0.43-beta` to stable `26.3.0.103`, enabled Quilt (`0.30.2+`) and NeoForge `26.3` release distribution, and standardized per-loader release version suffixes (`-fabric` / `-neoforge`).
* **Automated Testing:** Added standalone two-phase pipeline `scripts/test_clean_removal.ps1` to automatically verify clean mod removal and world integrity on both Fabric Loader and pure Vanilla servers, alongside expanded GameTest and unit test coverage for disabled tweaks, Adventure mode, Poisonous Potato composting/brewing behavior, and client config sync state.
* **Documentation & Standards:** Renamed `CLAUDE.md` to `KNOWLEDGE.md`, updated `README.md` mechanics, compatibility, and roadmap notes, and established project-wide English-first documentation standards in `.agents/AGENTS.md`.

**Status:** Release. Feedback is welcome!

---
# 🔨 Memory Preserved & 🐢 Weightless Creatures Update (Version 1.6.0)

Welcome to the 1.6.0 release of Small Logic Tweaks! This update currently focuses on Minecraft 26.3, introducing routine anvil preservation and delicate mob protection for turtle eggs. Corresponding releases for Minecraft 26.2 and 26.1.2 will be added in upcoming updates.

### ✨ Added

**🔨 Memory preserved (Anvil preserved):**
* **Preserve repair cost:** Repairing tool durability with raw materials or like-items and renaming tools no longer increase the Prior Work Penalty (`RepairCost`).
* **Progression-only penalty scaling:** Only applying new enchantments or upgrading existing enchantment tiers will increment the anvil penalty cost.
* **Configurable:** Added `ENABLE_ANVIL_PRESERVED` toggle in the configuration file (default: `true`).

**🐢 Weightless creatures:**
* **Delicate footsteps:** Floating, winged, and ethereal creatures (bats, bees, allays, phantoms, ghasts, parrots, vexes) no longer trample and destroy turtle eggs when flying or landing on them.
* **Data-driven entity tag:** Introduced `#small_logic_tweaks:cannot_break_turtle_eggs` entity type tag to fully customize which delicate mobs are exempt from breaking turtle eggs.
* **Configurable:** Added `ENABLE_WEIGHTLESS_MOBS` toggle in the configuration file (default: `true`).

### ⚙️ Changed
* **Modular architecture:** Decoupled codebase into a shared `common` module and platform-specific loader modules to prepare for multi-loader support in future releases.
* **Distribution JAR optimization:** Excluded internal GameTest classes and DataGenerator files from the production distribution JAR and sources JAR, reducing artifact size by ~20% (from 97.6 KB to 78.6 KB).

**Status:** Release. Feedback is welcome!


---
# 🌱 Dirt Reversion & 🍳 Aesthetic Kitchen Update (Version 1.5.0)

### ✨ Added

**🌱 Dirt Cycle (Pickaxe Reversion):**
* **Pickaxe Reversion:** Right-click Farmland or Dirt Path with any Pickaxe to restore it back into normal Dirt. Consumes 1 tool durability (supports Unbreaking and proper tool-breaking mechanics) with custom digging sound and dust particles.
* **Data-driven Reversion Tag:** Introduced `#small_logic_tweaks:pickaxe_reversion` block tag allowing players and modpack creators to customize which cultivated/compressed ground blocks can be reverted by pickaxes.

**🍳 Aesthetic Kitchen System:**
* **Dry Roasting:** Allows raw food entities to be slowly roasted when placed directly on heat sources (Magma, Fire, Lava) even when covered by Trapdoors, Pressure Plates, Slabs, or Carpets.
* **Cauldron Boiling:** Enables food stacks dropped into a heated Water Cauldron to be sequentially boiled, spawning cooked items one by one with a water-pop effect.
* **Immersive Audio & Visuals:** Introduces dynamic cooking feedback, including crackling fire sounds, boiling bubbles, smoke particles, and specific sizzle or splash effects upon cooking completion.
* **Carpet Insulation:** Simulates thermal insulation where placing a wool carpet over a heat source reduces the overall cooking speed by 1.5x.
* **Thermodynamics (Heat Decay):** Implements progress retention where cooking progress gradually decays linearly over time if the food item is moved or pushed away from the heat source.

**⚙️ Core Architecture:**
* **Standardized Error Codes & Config Engine:** Integrated `IModError` and `SltError` taxonomy across configuration and networking. Streamlined configuration loading and saving with generic `BaseModConfig` engine featuring automated annotation scanning and atomic persistence.

### ⚙️ Changed
* **Stove Reservation Cache:** Restricts each heat source block to process only one food item entity at a time to maintain gameplay balance and prevent mass-cooking exploitation.
* **[Only for 26.3] Brewing (Data-driven):** Poisonous Potato brewing recipe migrated to the new `minecraft:brewing` data-driven recipe system. Recipe file: `data/small_logic_tweaks/recipe/brewing/`.
* **[Only for 26.3] Composting (Data Component):** Poisonous Potato composting now registered via `DataComponents.COMPOSTABLE` using Fabric's `DefaultItemComponentEvents` (replaces removed `ComposterBlock.COMPOSTABLES`).

### 🛡️ Security
* **Item Entity Merge Prevention:** Prevents food items undergoing the cooking process from automatically merging with other dropped items, eliminating duplication exploits and stack-processing bugs.

**Status:** Released. Feedback is welcome!



---
# 🐛 Hotfix (Version 1.4.1)

Welcome to the 1.4.1 patch release of Small Logic Tweaks! This minor update addresses loot table drops for Jungle Leaves and enhances GameTest automated testing reliability.

### 🔧 Fixed
* **Jungle Leaves Loot Table:** Fixed an issue where shears, Silk Touch, and sticks were not working correctly with Jungle Leaves. You can now get the leaves themselves and standard stick drops again.
* **Test Stability:** Implemented a failsafe for Mock Players in the GameTest framework to guarantee stable phantom spawning logic, resolving test instability caused by random ticks.

**Status:** Beta. Feedback is welcome!

---
# 🌌 Void Insomnia & 🛡️ Network Security Update (Version 1.4.0)

Welcome to the 1.4.0 release of Small Logic Tweaks! This update introduces a complete relogic to Phantom spawning, optimizes Timber's underlying performance, and implements rigorous server-client configuration security.

### ✨ Key Features

**🌌 Void Insomnia:**
* **Dimension Shift:** Phantoms will no longer terrorize the Overworld. They now exclusively spawn in The End dimension to challenge players navigating the void.
* **Dynamic Insomnia Thresholds:** Spawning logic now intelligently adapts to your game progression, featuring separate insomnia thresholds based on whether you have acquired an Elytra.
* **Full Customization:** Phantom mob caps, spawn heights, minimum/maximum pack sizes, and check cooldowns are now fully adjustable via the configuration file.

**🪓 Timber Optimization:**
* **Performance Boost:** Optimized internal block calculations to prevent lag and maintain smooth performance when felling massive trees.

### ⚙️ Technical & Security

* **Network Failsafe & Sync:** The server now strictly enforces and synchronizes its local configuration on all connected clients. A new intelligent client-side failsafe automatically disables features if corrupted or malicious out-of-bounds values are detected.
* **Bulletproof Config Management:** Enhanced the configuration engine with atomic saving (`.tmp` file swapping) to completely prevent data corruption, automated boundary correction for invalid inputs, and strict file size limits to guard against large file DOS attacks.
* **Coal to Black Dye Recipe:** Added a new configuration toggle (`ENABLE_COAL_TO_BLACK_DYE`, default: false) alongside a dynamic resource condition. This allows server owners to enable crafting Black Dye directly from Coal without leaving orphaned recipes in the game's registry when disabled.

**Status:** Beta. Feedback is welcome!

---
# 🥔 Poisonous Potato & 💧 Hydro Hardening Update (Version 1.3.0)

Welcome to the 1.3 release of Small Logic Tweaks! This update introduces exciting new uses for the Poisonous Potato and a concrete hardening mechanic, alongside some neat under-the-hood polish.

### ✨ Key Features

**💧 Hydro Hardening:**
* **Water Bottle Interaction:** Right-click on Concrete Powder with a Water Bottle to instantly harden it into solid Concrete. You will get an empty Glass Bottle back.
* **Splash Potion AOE:** Throwing a Splash Water Bottle will harden Concrete Powder in a localized area!
    * *Realistic Splash:* The block directly hit is guaranteed to harden. Surrounding blocks have a 40% chance to get wet and harden, creating a natural splash effect.
    * *Smart Physics:* Water will no longer unrealistically phase through solid walls.

**🥔 Poisonous Potato Tweaks:**
* **Composting:** You can now throw Poisonous Potatoes into a Composter (65% chance to increase the compost level).
* **Brewing:** Brew it with an Awkward Potion to create a Potion of Poison. Finally, a practical use for it!

### ⚙️ Technical & Fixes

* **Timber Config Sync:** The Timber mechanic now correctly reads and applies your custom limits (like search radius and decay threshold) from the `small_logic_tweaks.json` config file.
* **Under-the-hood Polish:** Optimized internal block-checking mechanics for smoother server performance.

**Status:** Beta. Feedback is welcome!

---
# 🌑 Charcoal, 🌴 Jungle & ⚙️ Config Update (Version 1.2.0)

Welcome to the 1.2.0 release of Small Logic Tweaks! This update adds new logic tweaks for charcoal and jungle trees, expands bone meal customization, along with a configurable settings file.

### ✨ Key Features

**🌑 Charcoal & Jungle Tweaks:**
* **Charcoal Dye:** Charcoal can now be crafted directly into Black Dye to give it a unique practical use.
* **Jungle Sustainability:** Slightly increased the drop rate of Jungle Saplings from Jungle Leaves to help keep the biome renewable.

### ⚙️ Technical & Balance Notes

**⚙️ Configuration System:**
* **Config File:** Added `small_logic_tweaks.json` to let you toggle individual features and adjust values like search radius or decay thresholds.
* **Bone Meal Options:** Added config settings to require a nearby spreading source block before allowing conversion (default: false) and to expand conversion logic to all blocks within the Dirt Tag (default: false).
* **Error Handling:** The system automatically handles formatting mistakes, case-insensitivity, and missing text to avoid crashes.

**Status:** Beta. Feedback is welcome!

---
# 🍂 Leaf Destruction Update (Version 1.1.0)

Welcome to the 1.1.0 release of Small Logic Tweaks! This update seamlessly integrates leaf destruction into the Timber mechanics, making tree felling much more efficient for everyday survival.

### ✨ Key Features

**🍂 Integrated Leaf Destruction:**
* **Instant Leaf Decay:** Leaves belonging to felled trees are now instantly destroyed alongside the logs, dropping saplings and apples immediately.
* **Smart Canopy Protection:** Employs an intelligent distance-simulation algorithm to accurately detect and protect leaves that are still connected to or shared with neighboring trees.

### ⚙️ Technical & Balance Notes

* **Timber Balance:** Increased the Level III block limit from 128 to 140 to fully support massive mega-trees, such as Mega Jungle and Mega Spruce variants.

**Status:** Beta. Feedback is welcome!

---
# 🚀 First Beta (Version 1.0.0)

Welcome to the 1.0.0 release of Small Logic Tweaks! This mod is dedicated to refining foundational survival mechanics through simple and intuitive improvements to the vanilla experience.

### ✨ Key Features

**🦴 Bone Meal Logic:**
* **Dirt Conversion:** Apply Bone Meal to Dirt blocks to instantly convert them into Grass Blocks.
* **Biome Awareness:** Automatically generates Mycelium instead of Grass when used within Mushroom Fields biomes.

**🪓 Timber Enchantment:**
* **Tree Felling:** A specialized enchantment for axes that allows you to fell entire trees by breaking a single base block.
* **Progressive Levels:** 3 levels available. Block limits are set at 16, 64, and 128 blocks respectively.
* **Combat Potency:** Each level grants +1.0, +1.5, or +2.0 bonus Attack Damage.
* **Intelligent Safety:** The algorithm specifically targets natural leaves (persistent=false) to protect your house and decorative wooden structures.
* **Precision Control:** Hold Shift to bypass the enchantment and mine blocks one by one.

### ⚙️ Technical & Balance Notes

* **Vanilla Balance:** Timber is mutually exclusive with the Efficiency enchantment to maintain game progression.
* **Performance:** Optimized leaf-processing logic is included; however, expect minor MSPT spikes when felling massive trees at Level III.
* **Requirement:** This mod must be installed on both the Client and Server.

**Status:** Early Beta. Feedback is welcome!