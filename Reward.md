### Allow Targeting Via Notes (allow_targeting_via_note)
A [boolean](https://github.com/Musician101/DonationHavok/wiki/Configuration-Terminology#boolean), if set to true, will allow your audience to target different players on the server by adding the @ symbol in front of their Minecraft name (i.e. @Musician101).
### Blocks (blocks)
A list of [blocks]() that spawn when the reward is triggered.
### [Delay](https://github.com/Musician101/DonationHavok/wiki/Common-Configuration-Values#delay-delay)
### Name (name)
A [string](https://github.com/Musician101/DonationHavok/wiki/Configuration-Terminology#string) that contains the name of the reward.
### Target All Players (target_all_players)
A [boolean](https://github.com/Musician101/DonationHavok/wiki/Configuration-Terminology#boolean), if set to true, will force the reward to target all players that are currently online.
### Target Players (target_players)
A list of [strings](https://github.com/Musician101/DonationHavok/wiki/Configuration-Terminology#string) of player names that will be targeted specifically by this reward if they are online.
## Reward Targeting
Targeting other players only works on multiplayer. The order for targeting is as follows:
* [Target Players](https://github.com/Musician101/DonationHavok/wiki/Reward/)
* [Target All](https://github.com/Musician101/DonationHavok/wiki/Reward/#target-all-players-target_all_players)
* [Targeting Via Notes](https://github.com/Musician101/DonationHavok/wiki/Reward/#allow-targeting-via-notes-allow_targeting_via_note)
* [The Default Player set in General Settings](https://github.com/Musician101/DonationHavok/wiki/General-Configuration/#minecraft-name-mc_name)