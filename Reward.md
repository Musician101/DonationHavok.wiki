### Allow Targeting Via Notes (allow_targeting_via_note)
A [boolean](https://github.com/Musician101/DonationHavok/wiki/Configuration-Terminology#boolean), if set to true, will allow your audience to target different players on the server by adding the @ symbol in front of their Minecraft name (i.e. @Musician101).
### Blocks (blocks)
A list of [blocks](https://github.com/Musician101/DonationHavok/wiki/Block) that spawn.
### Commands (commands)
A list of [commands](https://github.com/Musician101/DonationHavok/wiki/Command) that are executed.
### [Delay](https://github.com/Musician101/DonationHavok/wiki/Common-Configuration-Values#delay-delay)
### Entities (entity)
A list of [entities](https://github.com/Musician101/DonationHavok/wiki/Entity) that are spawned.
### Items (items)
A list of [items](https://github.com/Musician101/DonationHavok/wiki/Item) that are given to the targeted player(s).
### Messages (messages)
A list of [messages](https://github.com/Musician101/DonationHavok/wiki/Message) that are sent the player(s).
### Minimum Amount (min_amount)
A [Double](https://github.com/Musician101/DonationHavok/wiki/Configuration-Terminology#double) that denotes the minimum required to trigger the reward.
### Name (name)
A [string](https://github.com/Musician101/DonationHavok/wiki/Configuration-Terminology#string) that contains the name of the reward.
### Particles (particles)
A list of [particles](https://github.com/Musician101/DonationHavok/wiki/Particle) that are spawned.
### Target All Players (target_all_players)
A [boolean](https://github.com/Musician101/DonationHavok/wiki/Configuration-Terminology#boolean), if set to true, will force the reward to target all players that are currently online.
### Target Players (target_players)
A list of [strings](https://github.com/Musician101/DonationHavok/wiki/Configuration-Terminology#string) of player names that will be targeted specifically by this reward if they are online.
### Schematics (schematics)
A list of [schematics](https://github.com/Musician101/DonationHavok/wiki/Schematic) that will be pasted into the world.
### Sounds (sounds)
A list of [sounds](https://github.com/Musician101/DonationHavok/wiki/Sound) that play.
### [Structures (structures)](https://minecraft.gamepedia.com/Structure_block_file_format)
A list of [structures](https://github.com/Musician101/DonationHavok/wiki/Structure)
## Reward Targeting
Targeting other players only works on multiplayer. The order for targeting is as follows:
* [Target Players](https://github.com/Musician101/DonationHavok/wiki/Reward/#target-players-target_players)
* [Target All](https://github.com/Musician101/DonationHavok/wiki/Reward/#target-all-players-target_all_players)
* [Targeting Via Notes](https://github.com/Musician101/DonationHavok/wiki/Reward/#allow-targeting-via-notes-allow_targeting_via_note)
* [The Default Player set in General Settings](https://github.com/Musician101/DonationHavok/wiki/General-Configuration/#minecraft-name-mc_name)