[[← Go Back|Home]]

Contributing to the ModCabinet wiki is quite easy if you've already checked
in your mod to the Github.  Just include a file named `cabinet.info` alongside
your mod(s) to specify the category you'd like to use for the mods.  The
current valid categories are:

| Category Name | Description |
| --- | --- |
| `major-pack` | Major Overhauls and Mod Packs
| `mode-balance` | General Gameplay and Balance: Game Mode Balance
| `scaling` | General Gameplay and Balance: Scaling Changes
| `element` | General Gameplay and Balance: Elements and Damage Types
| `quest-changes` | General Gameplay and Balance: Quest Changes
| `currency` | General Gameplay and Balance: Currencies
| `gameplay` | General Gameplay and Balance: Other Gameplay Changes
| `char-overhaul` | Characters and Skills: Full Character Overhauls
| `skill-system` | Characters and Skills: Skill System Changes
| `char-axton` | Characters and Skills: Axton Changes
| `char-gaige` | Characters and Skills: Gaige Changes
| `char-krieg` | Characters and Skills: Krieg Changes
| `char-maya` | Characters and Skills: Maya Changes
| `char-sal` | Characters and Skills: Salvador Changes
| `char-zero` | Characters and Skills: Zer0 Changes
| `char-athena` | Characters and Skills: Athena Changes
| `char-aurelia` | Characters and Skills: Aurelia Changes
| `char-claptrap` | Characters and Skills: Claptrap Changes
| `char-jack` | Characters and Skills: Jack Changes
| `char-nisha` | Characters and Skills: Nisha Changes
| `char-wilhelm` | Characters and Skills: Wilhelm Changes
| `char-other` | Characters and Skills: Other Character Changes
| `gear-general` | Weapons/Gear: General
| `gear-brand` | Weapons/Gear: Brand Overhauls
| `gear-pack` | Weapons/Gear: Packs
| `gear-ar` | Weapons/Gear: Assault Rifles
| `gear-laser` | Weapons/Gear: Lasers
| `gear-pistol` | Weapons/Gear: Pistols
| `gear-launcher` | Weapons/Gear: Rocket Launchers
| `gear-shotgun` | Weapons/Gear: Shotguns
| `gear-smg` | Weapons/Gear: SMGs
| `gear-sniper` | Weapons/Gear: Sniper Rifles
| `gear-grenade` | Weapons/Gear: Grenade Mods
| `gear-com` | Weapons/Gear: COMs
| `gear-shield` | Weapons/Gear: Shields
| `gear-relic` | Weapons/Gear: Relics
| `gear-ozkit` | Weapons/Gear: Oz Kits
| `loot-system` | Farming and Looting: Loot System Overhauls
| `enemy-drops` | Farming and Looting: Enemy Drop Changes
| `chests` | Farming and Looting: Chest and Container Changes
| `vendor` | Farming and Looting: Vending Machines
| `slots` | Farming and Looting: Slot Machines
| `quest-rewards` | Farming and Looting: Quest Rewards
| `loot-sources` | Farming and Looting: Other Loot Sources
| `spawns` | Enemies: Enemy Spawns
| `enemy` | Enemies: Enemy Changes
| `vehicle` | Maps and Public Transport: Vehicles
| `fast-travel` | Maps and Public Transport: Fast Travel
| `maps` | Maps and Public Transport: Map Alterations
| `av` | Audio and Visual: General A/V Settings
| `particles` | Audio and Visual: Particles
| `ui` | Audio and Visual: UI Changes
| `av-gear` | Audio and Visual: Weapon and Gear Visuals
| `av-char` | Audio and Visual: Character Visuals
| `av-enemy` | Audio and Visual: Enemy Visuals
| `audio` | Audio and Visual: Audio Changes
| `text` | Audio and Visual: Text Changes
| `qol` | Quality of Life: General QoL
| `qol-ui` | Quality of Life: UI QoL Changes
| `inventory` | Quality of Life: Inventory/Bank Changes
| `bugfix` | Other: Bugfixes
| `cheat` | Other: Cheat Mods
| `modpack` | Other: Mod Packs
| `translation` | Other: Translations
| `joke` | Other: Joke Mods
| `resource` | Other: Resource Mods

## Assigning Categories

If you have only one mod per directory, the `cabinet.info` file can contain
*just* the category name.  So to put your mod into the "gear-general" category,
the file would just contain the single word:

    gear-general

If you have more than one mod in a directory, you'll have to be a little
more wordy.  For instance, if you've got three files which should all be
in the "gear-general" category, you can list them in `cabinet.info` like so:

    BastardV3.txt: gear-general
    CatO'NineTails.txt: gear-general
    DarlinV2.txt: gear-general

## Assigning Multiple Categories

Mods can also be in multiple categories.  For instance, Apocalyptech's BL2
Better Loot mod fits decently in both the "loot-system" and "cheat" categories,
so its `cabinet.info` file looks like this:

    loot-system, cheat

## Update Frequency / Error Reporting

The process which updates the ModCabinet wiki checks for new/changed files
every ten minutes.  You can see when the wiki was last updated by visiting
the [[Wiki Status]] page.  That page will also show you any errors which
happened during the last update.  If you had a typo in one of your category
names, or something, it will show up on that page.

## Screenshots and Nexus Mods Links

To link to external resources like screenshots, or to provide an alternate
download to Nexus Mods, simply add in URLs, one per line, beneath the line which
specifies the categories.  That means that a single-mod directory might have
a `cabinet.info` file which looks like this:

    gear-general
    https://i.imgur.com/ClUttYw.gif

Or a directory which has multiple mods might look like this:

    BastardV3.txt: gear-general
    CatO'NineTails.txt: gear-general
    https://i.imgur.com/W5BHeOB.jpg
    DarlinV2.txt: gear-general

You can also add in text labels for your URLs by prefixing them with some text
and separating them with a pipe (`|`) character:

    BastardV3.txt: gear-general
    CatO'NineTails.txt: gear-general
    A pic of the new weapon in action|https://i.imgur.com/W5BHeOB.jpg
    DarlinV2.txt: gear-general

If a URL ends in `.jpg`, `.gif`, or `.png`, it will be embedded into the
cabinet page.  Youtube URLs will be displayed separately from other URLs.

## Comments

Any line which starts with a `#` will be ignored, as will empty lines, so you
can format your `cabinet.info` files a little more nicely, if you want.
For instance, this would be a valid file:

    BastardV3.txt: gear-general

    # Include a screenshot for this one...
    CatO'NineTails.txt: gear-general
    A pic of the new weapon in action|https://i.imgur.com/W5BHeOB.jpg

    DarlinV2.txt: gear-general

## Mods Whose Filenames Start With A Hash Sign (#)

If, by chance, you have a filename which starts with a hash sign (`#`),
specifying that file in your `cabinet.info` would make it look like a
comment, so the sorter would totally ignore it.  To make it show up
anyway, prefix the hash with a backslash (`\`).  For instance:

    319: gear-smg
    \#Bast mod ever!!!!!!!: gameplay
    Davud: gear-sniper

Though really, it's easier to just name your files sensibly, instead.

## That's it!

Just check in your `cabinet.info` file the exact same way you'd check in a mod
file, and it'll get picked up the next time it's run.  If you have problems,
feel free to stop by [Shadow's Evil Hideout](http://borderlandsmodding.com/community/)
and ask for help.  (Apocalyptech is the maintainer of this code at the moment,
if you wanted to @ him specifically.)