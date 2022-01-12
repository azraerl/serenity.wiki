_The following FAQ page is an accumulation of questions and answers from various users in the #serenity-chat put together originally by **Kazu#1726** and being improved/expanded by community._

_It is intended to be used for the Serenity II, modlist that is publicly available from the automated modlist installer Wabbajack. The most prominent mod included in this list is **Requiem - The Roleplaying Overhaul**, along with a substantial amount of changes and additions from **Experience**, **Static Skill Leveling**, **LOTD**, **3DNPC**, **Wyrmstooth**, **Requiem - Enhanced Grimoire** and **Special Feats**, and many more mods that seek to touch almost every aspect of Skyrim in order to provide a beautiful, immersive, and jam-packed adventure to the player._

[IF YOU HAVE INSTALLATION RELATED QUESTIONS MAKE SURE TO LOOK AT THE SERENITY README FIRST](https://github.com/azraerl/serenity/blob/master/README.md)

# General FAQ

### What version of Serenity II am I on?
- Scroll up the left panel of Serenity's portable Mod Organizer 2, to see a version stamp;
- If you downloaded the modlist directly from Wabbajack, you’re on current stable version;
- You can try out the beta versions via the directions in the #serenity-teasers chat in the [Emporio’s Emporium Discord](https://discord.gg/867QtkVuUa)
- For further version details please see [Changelog](https://github.com/azraerl/serenity/blob/master/CHANGELOG.md)

### Killcams don’t seem to be active in my game. How do I enable this?
Go to Requiem in the MCM Menu and click on the Atmosphere tab. Select the slider for killmove Health Threshold and set the value to be greater than 1%, up to 100% to allow killmoves at X% health up to full health.

### I want to enable eating/drinking consumables during combat. How do I enable this?
Go to Mod Organizer 2 (MO2) and look for the SSE Gameplay Tweaks in the left-hand pane. Go into the `GamePlayTweaks.config.txt` and edit `BlockPotionUse.BlockFoodInCombat` = `true` -> `false`

### I want to be able to wait without having to sit.
Go to MO2 and look for the powerofthree’s Tweaks mod in the left hand pane. Go into the `po3_Tweaks.ini` and edit the `Sit To Wait` = `true` -> `false`

### I want to add X mod. Is it safe to add X mod?
- Adding mods to a Wabbajack list is generally unsupported, see Rule 11:

`If you make modifications to these Modlists, you do so at your own risk. Any discussion of changes to modlists should be done in #<modlist>-community-additions.`

- First of all, avoid reporting issues with modlist if you made any changes to the list. And if you absolutely must report, make sure you say upfront which changes has been done - or simply install clean copy of Serenity and see if issue is reproduceable.
- Back-up you list and load order, always have a restore point to go back to before installing mods. Do so at your own risk. Try to figure things out yourself before asking for help. A lot of mods require significant amounts of work to patch for requiem and this list due to the extensive amount of changes from vanilla Skyrim.
- Read more on [Lively's modding wiki](https://github.com/LivelyDismay/Learn-To-Mod/wiki)

### Do I need to revert from Anniversary Edition (AE) to use this modpack?
[YES, PLEASE DOWNGRADE. REFER TO THE LINK BELOW AND FOLLOW INSTRUCTIONS](https://github.com/azraerl/serenity/blob/master/README.md#downgrade-skyrim-anniversary-edition-to-special-edition)

### Who is Ossoberg?
He’s not part of this modlist. Don’t worry about it ;)

### Is X mod part of this modlist?
Please try to check for yourself in MO2 using the search bar on the bottom before asking in the general chat.

### How do I use these archeology perks points I’m getting from excavation sites?
This is Legacy of the Dragonborn (LOTD) content, you can eventually unlock and utilize the perks by completing LOTD quests. Refer to the [LOTD wiki](https://legacy-of-the-dragonborn.fandom.com/wiki/Legacy_of_the_Dragonborn_Wiki) for details.

### Infusion spells aren’t working. Is my game bugged?
Nope, as of 1.6 they are missing a script to properly function. Please go to #wj-serenity and download the fix. 

### Where are my saves stored?
Go to your Serenity install directory. Saves should be located in Serenity II -> Profiles -> Serenity -> Saves

### Where are my screenshots stored?
Go to your Serenity install directory. Screenshots should be located in Serenity II -> Stock Game.

### How I can change screenshot store location?
Go to your Serenity portable MO2, open INI Editor

![MO2 INI Editor](https://cdn.discordapp.com/attachments/623261438022254612/866498313606922260/unknown.png)

Select `Skyrim.ini` -> `[Display]` section -> edit `sScreenShotBaseName` property to include full path to screenshot folder (example: `E:\Games\Serenity\Stock Game\ScreenShot`)

# Gameplay FAQ

### How do I increase my skill level? How do I level my character?
Please see [Readme - Leveling Overhaul section](https://github.com/azraerl/serenity#leveling-overhaul)

### Can I block with a weapon in my main hand and spell in my offhand?
No, you will need a dual-wield parry mod for that - which is not part of modlist.

### What are these NPCs with red auras around them?
<details> 
  <summary>Click here to see spoiler below</summary>
  They’re vampires or werewolves that have silver items in their inventories. Careful, they may often look weak but can still pack a punch. 
</details>

### Is there a way to get a horse without having to pay for one?
<details> 
  <summary>Click here to see spoiler below</summary>
  Yes, look into the quest - Promises to Keep.
</details>

### How do I use infusions, and what do they do?
Infusions are added by Requiem - Enhanced Grimoire and are essentially spells that apply a magic effect to any weapon with the infused enchantment. The effect scales linearly with skill level, and is not affected by perks whatsoever besides initial spell cost and duration. The enchantment can be received by disenchanting the infused dagger available via console command or merchant.

### How many quests do I need to do to progress the Companion’s Guild questline?
Go into the MCM menu in-game and check the ESF: Companions tab to see the requirements needed to progress the appropriate questline. 

### How do I get wood?
If you have a Woodcutter’s axe, you can go to any log pile in town or near lumber mills and cut wood down. You can also forage for wood via the Harvest Wood power.  

### Can I open chests without Lockpicking?
Yes, please refer to the list below: 
- Non-metal doors and containers, up to adept level, can be bashed open with a weapon hit, by characters that are sufficiently brawny;
- Knock spells, which fall under the alteration school;
- Knock scrolls, which can usually be purchased from court wizards and similar vendors cover a one time use of unlocking up to adept or expert (Scroll of Knock Rank 2) level locks;
- Some followers have lockpicking capability and if you provide them with lockpicks can be asked to do so.

So there's a few different methods and they span across various character builds. Simply not having a method of opening locks is also completely viable. Aside from the occasional Companions radiant quest that sees an object in a locked metal chest, very little, if any essential content has a hard requirement of opening a lock - and as a rule such locks have a key hidden somewhere.

### What is the formula for bashing open locked chests?
Only wooden chests and doors can be bashed open. The formula is `(2 * Current Health) + Current Stamina >= Difficulty Threshold`. Difficulty thresholds are 350, 450, and 550 for Novice, Apprentice, and Adept locks respectively. Pro Tip: Alcohol is a very easy way to increase your current health above the threshold. 

### What happens if I edit the vanilla difficulty settings in Skyrim?
Nothing. Edit the damage taken and done values in the Requiem tab from the MCM menu to adjust difficulty. 

### What are these random cards I find and how do I make use of them?
These are Fate Cards added by LOTD. Please check the wiki to see locations of them, and how they can be turned into Decks of Fate to provide stat bonuses and effects for your character. They are useful, though it will take some time collecting them. 

### I don’t have enough carry weight! How can I increase it?
Carry weight will naturally increase once your max health/stamina is above 120 HP.

The formula is ` 4 * sqrt( Health * 0.8 + Stamina * 0.2 - 110 ) `. Also there are many additional ways to increase carry weight, see __not exhaustive__ list below:
- Campfire and LOTD backpacks;
- Campfire/SunHhelm survival perks (if you have SunHelm enabled);
- Sleeping gives CW bonus for a day (if you __do not__ have SunHelm enabled);
- LOTD Archeology perks;
- Bags of Holding, which are rare, handplaced drops in Requiem that give +50 CW;
- Your horse can be used as a portable chest by using the Examine power on it;
- LOTD adds Rain’s Shelter, and portable tent with access to the LOTD museum storage.

### What’s the dragon symbol on a lot of items? Is that a LOTD thing?
Yes, this is LOTD Curator's Companion expansion. See visual tip below -

![LOTD Curator's Companion](https://cdn.discordapp.com/attachments/775724193240842250/883967174136451142/unknown.png)

### Which weapons are curved enough to activate Redguard racial trait?
- One handed
> Windshear
>
> Bloodscythe
>
> Soulrender
>
> Ebony Sword
>
> Orcish Sword
>
> Daedric Sword
>
> Bound Sword
>
> Hagram's Light
>
> Cyrus' Sabre
>
> Winter Storm
>
> Scimitar

- Two handed
> Orcish Greatsword
>
> Ebony Greatsword
>
> Daedric Greatsword
>
> Bound Greatsword

### How do I use hotkey groups in Sky UI Favourites?
1. Item has to be in favourites
2. Hover over item you want. Press F
3. Click which group you want it in. It's at the bottom 1 - 10
4. Press E to place item in group.
5. Repeat 1 - 4 for rest of items.

You now can select group with F1-F4 (or even F5-F7*), to equip all items in group at once.

\* F5+ has to be set up in the SkyUI MCM separately.

### Which enemies are immune to sneak attacks?
> Storm/Flame/Frost Atronach
>
> Death Hounds
>
> Almost everything found in Soul Cairn
> 
> Dragon Priests
> 
> Dwarven Centurions/Spiders/Spheres
>
> Ice Wraiths
>
> Almost all variants of Skeletons
>
> Almost all variants of Spriggans
>
> Wisps

### What does the Oghma Infinium do?

It gives you +7 perk points and +200 to the attribute of your choice: Might for health, Endurance for stamina, and Magic for magicka.

### What are the options for the White Phial?

* _"I want to resist the forces of magic."_ +100% magic resistance for 60 seconds.
* _"I want to be tougher in battle."_ +500 maximum stamina for 300 seconds.
* _"I want to be better hidden in the shadows."_ Fortify sneak +20% for 3600 seconds.
* _"I want to strengthen my magical skills."_ +500 maximum magicka for 300 seconds.
* _"I want to deal more damage in battle."_ +50% damage with all weapons for 30 seconds.
* _"I'd like it to have the power of healing."_ Restores 500 health immediately.