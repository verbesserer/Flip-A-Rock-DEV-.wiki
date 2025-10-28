## Master Bible

_This page contains the entire context, premise, flow, progression & philosophy in Flip a Rock. Nothing is left out, this is the entire context of the game, & the scripts, builds & models made for the game should fall into this structure. Treat this as a bible, to reload your memory on exactly how Flip a Rock should operate._


***

The main loop goes as follows. Players spawn in near a town / hub center, not cluttered with buildings, however, it should serve as the main area the average player chooses to hang out at, to flex their items, meet up with players etc. The world will be split into multiple biomes, and those biomes will likely be updated & altered every few updates, & this goes for a large majority of the game's features, because of such it is imperative all scripts are made with the idea of expansion, extension & progression in mind. Every script will need to be easily scalable / expandable to add features.

_The main goal of the game is to feel as though there are so many RNG factors in the game.. that the RNG is dynamic. This means, that every single rock flip, will feel different to another. Of course, not literally, but in practicality.. yes. The term DRNG comes from the idea that typical roblox RNG games have preset, predetermined 1 in x odds. Our game, will have many factors determining the rarity, and using a advanced algorithm, the player will be able to see what the odds of them getting that specific pet will be. Now of course, the algorithm will need to be clamped, since statistically, with so many variables.. everything will be 1 in 100+. Players should still be able to see creature's odds say things like 1 in 5.. 1 in 10.. & it should feel true. The math doesnt have to perfectly align, but it must be consistent. Players getting a lame, common worm for example should see 1 in 10, players getting a rare mutated animal under a large rock should get something rarer. This is why it all needs to be dynamically calculated._

The player's #1 objective once they spawn in, is to collect rare creatures & pets by finding them under rocks they interact with to flip over. Many features & factors of the game will impact other variables. 

Rocks will have varying sizes (pre-modeled, however slightly variable via scripting), colors (pre-modeled), and even some rare special rocks will appear. Here's the current idea for those categories in order of least significant to most, however, remember, it may be expanded upon at any time, and scripts should all keep that in mind.

- (_expansion idea_) **Pebbles**: This will be a small, non-flippable rock, that serves as a sort of ammunition for a potential weapon like a slingshot, which will be used for non-PvP related activities. Players can collect them & load them into their slingshot as ammo.

- **Small rock**: These will be the most common rock, not by a large margin, but a considerable one. The smallest creatures will be found under these, however that doesn't mean that only common simple creatures will be found under these, as rare small creatures that sound exotic, are still planned to be added. Player's will not only flex their creatures that are big, but super rare small critters should exist as well. This is to create an appeal to flipping every rock, instead of just large ones. Coins should also be able to be found under small rocks too, an in-game currency that also gives small rocks an appeal.

- **Mid-Size Rock**: These will store slightly larger creatures, you can still get small creatures under them, but the odds become slightly more skewed towards larger ones & the ceiling for how large of creatures can come out of them is higher.

- **Large Rock**: These will store slightly larger creatures, you can still get small creatures under them, but the odds become even more skewed towards larger ones & the ceiling for how large of creatures can come out of them is even higher.

- **Boulder**: These will store mid-large creatures, they can still rarely have small ones but it's far less common. The ceiling for how big of creatures you can get from this also increases higher.

- **Monolith**: colossal, ancient-feeling stone, much rarer than the last 5, only large+ creatures can spawn under these. & of course the ceiling for how large of creatures you can get is higher

- **Titanstone**: stupidly rare, massive stone, that will only yield you rarer, larger, creatures.

- **Terralith**: Impossibly rare, massive rock yielding only rare creatures, irregardless of size.

It's important to note that future special rocks, will be added to the pool such as.. a "Daily Rock" a rarer rock that can be found once every 24hrs. (local, per player), or event related rocks etc. Once again, can't stress enough, we need to ensure scalability for updates & events is made easy on the scripting side. Player's will have their own levels, and for certain rocks your level will make it harder or even impossible to lift.

Let's get into creatures, since this will always be growing it's not worth listing off each one. However, it's important to note, every creature will have it's own size category, it's own colors varieties (pre modeled, individual per creature) & they can all get mutations, which override the creature's color, and gives it a mystical rare material (pre modeled, however,universal across creatures, no one creature will have it's own mutations besides funny gags, like there being a "sunny or flaming" mutation, and worms ending up charred / looking like they dried out in the sun, compared to other creatures actually appearing flaming. Creatures will have randomly rolled stats depending on the rock they came from, and their own intrinsic skews. The main stats should be gender, (male or female), weight, type / breed, & stats that will be calculated after you collect them. Such as a name, or their own levels.

_Overall mutations & their odds of being rolled, will be impacted by weather, time of day, & biome. You can now see why structure, is so important, and DRNG is becoming advanced, so many dynamic variables will impact odds._

**Weather** will be it's own system entirely, however it will impact others. The idea, is that different weathers (server wide), will impact the odds of certain mutations.. For example, if it's sunny, your creature may get a "Sunny" / "Solar" mutation (names are in dev). Raining? Stormy mutation, weird, rare weathers will also be added. So once again it's important that this is easily scalable & configurable, as more will be added, which means more mutations tweaks will be added, which means the DRNG algorithm will change, so once again it has to be dynamic.

**Biomes** will impact the odds of getting certain creatures as well.. and though every creature will be discoverable in every biome, certain biomes will skew you towards certain creatures & colors, and in the future, some biomes may have their own exclusive mutations you can ONLY get if you're in that biome. 

**Time of day**, will also impact mutations, if it's night your odds of getting a sunny mutation will be rare, however, shadow / dark mutation may be more common etc. Once again, names are definitive yet, however, the concepts are. As always, this needs to be scalable, and easily calculable by the DRNG & Creature Rolling scripts, as one addition to the Time of day or weather module should automatically scale the chances for the rest of the game, autonomously. You shouldn't need to tweak one module, and then have to rewrite the code for the rest of the game, it should be fluid.

Let's touch up on player **levels**. The player can level up from lifting rocks, finding rare creatures, finding new, undiscovered creatures, completing quests & achievements, and participating in events. Player leveling / experience speed may also be impactable in the future via gamepasses. The higher up your level, the easier the clicking minigame for lifting a rock becomes for the player. Think of it as a "strength" system, but it isn't worded as such. The higher your level, the easier the click spam minigame is, & certain features become unlocked as well. The higher your level is, the harder it should be to level up further, and so though there wont be a level cap, i'd say around level 200, things get really difficult to get more levels.. and level 500 should be like.. nearly impossible to get with maybe just a few grinding players ever reaching it.

The game will also have **currencies**, the main one likely being coins. However, there will be some odd, niche currencies. These will be viewable by hovering over your coin amount, a tooltip / dropdown should appear showing you your other more niche currencies. These other currencies will likely be things you find around the map, like fireflies.. pebbles.. etc. They should be for side related things, like weird NPCs only wanting "fireflies" as payment etc.

Naturally, players will also have an **inventory** system. This is where they store their pet collection. At the start players should only be able to equip one pet at a time, and only store around 3 pets. However, through leveling, or spending robux they can upgrade how many slots they have of inventory or equip. It's important to note that even at max level, players who spend robux should still be able to equip a few more.. giving F2P players a slight cosmetic disadvantage. The inventory system must be secure & adept. Players should be able to click on their pets and view their stats, and equip or unequip their pet. Pet's should also have their own level stat, that can passively increases the more a player plays with them equiped, or feeds them. And with that said, there also needs to be a gear / tools inventory, and a food inventory.

With all of this said let's get into the gameplay loop~

## Core Gameplay Loop / Flow

_Everything listed here, must be in the game, before the game is ready for launch_

The player spawns in, searches for a rock, and when they find one, when they're near the rock, they can hover over it, and the rock will jiggle a little, highlight with an outline, and their mouse cursor get's a little tooltip saying "Click to Flip". They will also get a little overhead UI that tells the player what type of rock it is "Small Rock".. "Monolith" etc. Depending on the rock, the outline color may vary. Rocks in different biomes will have different colors / different models will be used. Mobile & Console player's will instead have a invisible proximity prompt, with a visible UI constantly positioned to be clamped on top of the proximity prompt, that they can tap on to interact with the rock, however, PC players will get the aforementioned system. PC players can receive a proximity prompt if used to calculate if the player is close enough to the rock, however, they wont get a UI overlay on top of the proximity prompt like other devices. Players on other devices will get the overhead UI that describes the rock type, if they're within proximity prompt range.

when the player interacts with the rock, via clicking on PC, or via proximity prompt on other devices.. it will then begin a click spam minigame. This is an interactive minigame where a bar on the bottom of the screen appears, with text above it saying "Click Fast! (00)" appearing. Every time the player clicks the bar will raise, and the counter next to "Click Fast" will raise. The bar will autodrain if the player stops clicking, and letting the bar drain all the way back down to 0 will result in the minigame failing. (players can re-interact with the rock and try again if they choose, however there should at least be a 10s cooldown before they can try again).
 
To prevent PC players having an autoclick advantage, there will be a reasonable cooldown / cap on how fast players can register clicks. Furthermore, the level of the player, and the size of the rock will determine how difficult the minigame is. High level players should be able to beat the minigame for smaller rocks in like one click.. while lower level players struggle to lift boulders.. and basically cannot possibly lift monoliths and above. Even at high levels, terraliths should take a decent amount of effort, but not a ton. The creatures players have equipped can also help the player flip rocks. Furthermore, players will be able to buy gears like shovels that give them a click multiplier / makes flipping easier. Players may also be able to buy strength consumables, OR developer products that temporarily raise their strength -> their ability to flip rocks faster & easier raises. 

In the multiplayer context, once a player interacts with a rock, and enters the minigame, no other players will be able to interact with that same rock, and the rock will be highlighted / outlined red on other player's screen, indicating it can't be interacted with. When other players try to hover over a rock that's being interacted with by another player, a tooltip saying "Another Player Is Already Flipping" will appear over their cursor. & If they try to click / interact with the rock regardless, a UI notification at the top of their screen saying "Another player is already flipping this rock" will appear. Of course however, if the original player fails the minigame, then the other player can try their hand while the original player enters cooldown.

This minigame will need peak, UI/UX satisfaction and retention metrics, however at heart, all it consists of is "spam as fast as you can and hope your level is high enough, your creatures are good enough & your gears are good enough". Players should also have a little UI somewhere showing their click multiplier on their screen. This is important as it confirms the user's purchase if they buy potions, and they'll be addicted to making the multiplier higher and higher.

Now then, once the player completes the minigame, a creature will be rolled from the rock, based on biome, weather, time of day & what size & type of rock it came from. The rock will go flying (based on how easy / difficult the minigame was for the player, as a symbol of their strength) & eventually fade away or poof away, and while that's happening, from where the rock was originally, a poof / dust effect will appear, and from where that dust settles a creature will spawn. The creature will have a 0.2s pause where it's anchored and doesnt move (to prevent the rock colliding with it), and then after that timer ends, the creature will then begin to try to get away from the player / flee. (varies depending on the creature, e.g worms go slow, lizards may be fast etc). At the same time, a UI will appear on the player's screen showing the Type of animal at the top of the screen. "Snake, Worm" etc, and under that will be a text saying "Tap The Creature To Collect it (10s)" or "Click The Creature To Collect it (10s)" will appear depending on device. The timer at the end will tick down to how long the player has to capture the creature before the creature despawns (typically 10s, but certain pets, gamepasses, or gears may give the player a longer time / grace period). Players need to be near the creature for their click / capture attempt to register, if they hover their cursor over the creature a tooltip appearing above the cursor will say "Click To Collect", however if the player is too far itll say "Too Far To Collect". When hovering over the creature itll get a highlight outline. For other devices, whether or not the outline appears just depends on how close they are to the creature's proximity prompt. We need to ensure the proximity prompt always appears *above* the creature on these devices. Once again, all proximity prompts will be invisible on PC, and on other devices, it will be invisible, yet another UI will appear clamped & positioned where the proximity prompt would be. Certain tools & gears like "bug nets" will increase the range of which you can collect the creatures. While all this exists, at the bottom of the player's screen they'll see a UI that tells the player all of the creatures stats such as weight, breed (color / type), gender & mutation. If the creature has a mutation their breed / color will say "Mutated" & the mutation stat will show the true creature's type.

Most important thing of all this, is in this UI will be a rarity, displaying 1 in x. This is the DRNG effect at WORK. An advanced algorithm that takes into account, weather odds, biome odds, time cycle odds, the creature's weight, the creature rolled, the breed given, the mutation etc, will all go into play to calculate the chances, and display to the player that their pet is 1 in "14,394" for example. This should be calculated not including potential player luck boost dev products or gears that are added, but at the game's base. This is the most important, and most complex feature of this game, and needs to be easily expandable. Changing one line or adding one creature into a module, should automatically change and update this system's calculations.

Creatures themselves will all be custom models using mesh parts, and will all need to be custom animated. Because of such, its imperative a linear, repeatable system is made for every creature, that way making new ones is as easy as adjusting a module slightly, and putting the creature in a folder, and doesnt require custom coding per creature. 

Once you collect a creature, a satisfying sound will play, & then the creature will appear on your screen in a clean viewport animation, and be rotating on the player's screen. Above the viewport will be the creature's randomly generated name in a textbox. & The player can spend robux with a dev product to give their creature a custom name. If the player chooses not to interact with the name system, the viewport animation will automatically disappear in a few seconds, however, if the player attempts to buy the dev product / change the name, the UI will pause and allow the player time to purchase and confirm a new name selection. If the name is censored the game wont allow the player to input it just yet, to prevent players from feeling ripped off because they bought a tagged creature name.

Once a creature is collected, it then goes to the player's inventory. It's important to mention if a player's inventory is full, they won't be able to flip rocks in the first place. It's also important to mention that while all of that beyond the minigame is going on, from a multiplayer perspective, other players can still see what's happening such as the rock flipping, or the animal running away from the player, but it will all be outlined in faint red, to symbolize that they other player cannot interact with it.

Players can open their inventories and see how rare their creature's stats including rarity, weight & breed / mutation, along side other hidden stats like level, what rock it was found under, when it was found, and who it was found by.

The who it was found by stat is important, as this game will have trading on launch, so it's important to note who found what originally. Every stat besides level when transfer when a creature is traded. Level will be intrinsic between one player and the creature however. It will be almost a "relationship" level stat.

The trading system is important to mention. Players will be able to hover over other player's and see a player outline (once again, proximity prompt for mobile users). As per usual, there will be a tooltip over the cursor for pc players, or a custom UI over the proximity prompt for other devices. When interacted with, it will show a cool menu, putting the player's avatar in a viewport, and showing options & player stats, such as "Rocks Flipped, Level, Index (23/283 creatures for example), Play Time" etc.. however, it'll also have options like "Visit Terrarium" & "Trade" and this is important

Players can click that button to invite someone to a trade, and should the player accept, it begins a trade UI where the players can put up pets, and if they both accept, a countdown begins & locks their inputs, and if they're still accepting once the countdown goes down, the trade goes through.

The main appeal of players collecting their rare pets is to bring them back to their terrarium. Thing of this as a upgradeable pod, able to be decorated with furniture, unequipped pets, and even the pod / terrarium exterior itself can be upgraded. This is a very complex inventory plot system essentially. Think grow a garden with planting crops & furniture, but instead, terrarium with planting furniture, plants & having your pets walk around and interact with it. Players will try to deck out their terrariums and make them look nice often, and the money player's make passively will come from the creatures roaming in their terrarium & the furniture. 

Furthermore, certain mutations will give certain passive buffs, for example gold giving 25% extra money universally.

The map itself will be somewhat midsize, with a decent amount to explore for new players, when players enter a new biome they'll get a little UI at the top telling them the region they entered, and a slight atmospheric & lighting change. Different biomes will spawn different rocks. Rocks will spawn based on preset, attachments placed around the map. And the integer of which allows rock spawning should be slightly random like 1 rock every 1 to 30s. with the more rocks on the map causing more to spawn slower and slower, until it reaches the upper limit and no more rocks spawn. This system should be dynamic, meaning it should scale off of players in the server, & attachments in the game. this will make updating and adding regions seamless, as the script should dynamically just see how many attachments are in the game, and spawn rocks based on that.

here's a list of more features necessary:

Players will have a complex, easily scalable index system which:
Shows silhouettes for undiscovered creatures.
Tracks first discoverer (“First Found By ___”) for leaderboard potential.
Allows filters: by biome, mutation, weight class, rarity, discovery date.
Could later integrate seasonal collections (“Autumn Critter Set”).

Leaderboards: “Most Rocks Flipped,” “Rarest Creature Found,” “Top Terrarium Value.”

Titles / Badges: e.g., “Stone Turner,” “Mutation Master.”
Collection Mastery: upgrading Index pages grants “prestige” bonuses.
Achievements: small dopamine hits for micro-milestones (X rocks flipped, Y rare finds).
Seasonal Pass (future): layered on top of XP with cosmetics.

There will likely be pets cosmetics so, that should also be integrated in the systems flow, for example a attachment on every pet's head labeled HatAccessory etc.

Daily Rocks (personal)
Server Event (weather-based)
Global Event (scheduled content patch)

🔹 8. Creature Personalities & AI Archetypes

All creatures currently just “flee.” Conceptually, but we may add behavior archetypes:
Flee (worms, lizards)
Hide (burrowers that dive after a few seconds)
Hop (erratic movement pattern)
Chase (rare aggressive types)
Teleport / Blink (mythic or mutated ones)

0. Terrarium Depth & Endgame Loop
This could become your “late game housing sim” pillar.
Conceptual expansions:
Terrarium Energy / Ecology: pets generate income, but overpopulation lowers happiness → passive balancing.
Creature Interactions: certain species play/fight; unique animations.
Decor synergy: item sets that buff nearby pets or visuals.
Visitors Leave Gifts: small random coin or pebble drop when another player visits.
Expand to Regions: multiple terrariums per biome eventually (scalable).

Toggle for low-VFX mode.
Optional “hold to flip” for players who can’t spam click.
Clean readable UI font sizes.

design commandments:

Every system must accept new content by adding data, not rewriting code.

No hard-coded numbers; use Config modules.

No UI flow that can’t be duplicated for new content types.

Every player-visible system must have space for monetization or cosmetic expansion later.

Every player-generated object (pet, trade, terrarium) must be traceable by unique ID.