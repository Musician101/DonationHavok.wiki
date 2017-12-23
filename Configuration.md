The configuration is quite big and complex so manually editing the config file isn't recommended. Also, for the my own mentality's sake and for the custom config GUI that I use, the config is written in [JSON](https://en.wikipedia.org/wiki/JSON).
# Common Values
## delay ([Integer](https://en.wikipedia.org/wiki/Integer#Computer_science))
The amount of [ticks](https://minecraft.gamepedia.com/Tick#Game_tick) before something is triggered. This is used a lot in the config to to allow for offset timing for everything. For a quick reference, 20 ticks in Minecraft is 1 second of real world time.
## XYZ Offset ([Double](https://docs.oracle.com/javase/8/docs/api/java/lang/Double.html) or [Integer](https://en.wikipedia.org/wiki/Integer#Computer_science))
When a reward tier is triggered, it takes the player's/s' current location and spawns everything in relation to that location. Depending on what is being spawned, the offset might be an Double or Integer.
# Specific Values
## access_token ([String](https://en.wikipedia.org/wiki/String_(computer_science)))
Currently, this is the StreamLabs API Access Token found at https://streamlabs.com/dashboard#/apisettings.
## generate_book ([Boolean](https://en.wikipedia.org/wiki/Boolean))
When a reward tier is triggered and this is set to true, a book while be given to the player that matches the `mc_name` option.
## mc_name ([String](https://en.wikipedia.org/wiki/String_(computer_science)))
The Minecraft name of the default target.
## streamer_name ([String](https://en.wikipedia.org/wiki/String_(computer_science)))
The streamer name of the default target.
## replace_unbreakable_blocks ([Boolean](https://en.wikipedia.org/wiki/Boolean))
If set to true, unbreakable blocks, like bedrock, will be replaced by any new blocks that spawn from a reward tier.
## non_replaceable_blocks (List [String](https://en.wikipedia.org/wiki/String_(computer_science)))
This has a list of block ids that will not be replaced by new blocks that spawn from a reward tier. The format is `modId:blockId`. For Vanilla chests, this would be `minecraft:chest`. For a Chance Cube from ChanceCubes, it would be `chancecubes:chance_cube`.
## rewards (List Havok Reward Tiers)
A list of all of the reward tiers.
### min_amount ([Double](https://docs.oracle.com/javase/8/docs/api/java/lang/Double.html))
The minimum amount someone has to donate to trigger this reward tier.
### rewards (part 2, will be removed in a future version so it's in the same section as min_amount)
### allow_target_via_note ([Boolean](https://en.wikipedia.org/wiki/Boolean))
If set to true, this will allow your viewers to target anyone who's currently on the server by typing `@` and their player name.
### target_all_players ([Boolean](https://en.wikipedia.org/wiki/Boolean))
If set to true, all players on the server will be targeted when a reward tier is triggered.
### delay ([Mentioned Earlier](https://github.com/Musician101/DonationHavok/wiki/Configuration#delay-integer))
### name ([String](https://en.wikipedia.org/wiki/String_(computer_science)))
This is the name of the reward tier.
### blocks (List Block)
In this case, a Block contains a [delay](https://github.com/Musician101/DonationHavok/wiki/Configuration#delay-integer), an [XYZ Integer offset]()