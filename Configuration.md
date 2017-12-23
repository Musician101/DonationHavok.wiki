The configuration is quite big and complex so manually editing the config file isn't recommended. Also, for the my own mentality's sake and for the custom config GUI that I use, the config is written in [JSON](https://en.wikipedia.org/wiki/JSON).
# Terms
## [Boolean](https://en.wikipedia.org/wiki/Boolean)
In Java, this is simply a value that reads as `true` or `false`.
## [Double](https://en.wikipedia.org/wiki/Double#Mathematics_and_computing)
In Java, a Double is a an Integer that allows a decimal. (i.e. 1.25, 6.5, 90.098)
## [Float](https://en.wikipedia.org/wiki/Floating-point_arithmetic)
Basically it's a super accurate double. It's possible you won't need to be that accurate, but it's a required value.
## [Integer](https://en.wikipedia.org/wiki/Integer#Computer_science)
Integers are simply whole numbers. No decimals.
## [NBT](https://minecraft.gamepedia.com/NBT_format)
This is what Minecraft primarily uses to store it's data. Whenever using NBT for rewards, it's best to view the object's NBT format first to achieve intended functionality.
## [String](https://en.wikipedia.org/wiki/String_(computer_science))
This is a sequence of characters (letters, numbers, and symbols).
# Common Values
## Delay
There's a lot of sections of the config that have a `delay` value. This value is an [Integer](https://github.com/Musician101/DonationHavok/wiki/Configuration#Integer) and is measured in server ticks. Minecraft's in game clock in measured in ticks. 20 ticks is one real world second.
## ID
In Minecraft, just about everything has an ID. Blocks, Items, Entities, Sounds, and Particles are all examples of this.
The majority of IDs in Minecraft are [Strings](https://github.com/Musician101/DonationHavok/wiki/Configuration#String) and are usually prefixed by the mod's ID. In the case of Minecraft, this would simply be `minecraft`. For the popular mod ChanceCubes, this would be `chancecubes`.
Examples
* Block - minecraft:stone
* Entity - minecraft:chicken
* Item - minecraft:apple
* Particle - hugeexplosion
* Sound - minecraft:entity.generic.explode
## XYZ Offset
A lot of the reward parts have the ability to offset it's spawn location relative to the targeted player(s).
### [Double](https://github.com/Musician101/DonationHavok/wiki/Configuration#Double)
The entity, particle, and sound parts have Double offsets.
### [Integer](https://github.com/Musician101/DonationHavok/wiki/Configuration#Integer)
Only the block parts are use Integers as their offset because their coordinates are Integers.
# Specific Values
## Access Token ([String](https://github.com/Musician101/DonationHavok/wiki/Configuration#String))
Currently this is your StreamLabs token found at https://streamlabs.com/dashboard#/apisettings.
## Generate Book ([Boolean](https://github.com/Musician101/DonationHavok/wiki/Configuration#Boolean))
If true, gives the player with the name set in MC Name a book with the reward's name as the title, the donor as the author, and the note as the pages.
## [Delay](https://github.com/Musician101/DonationHavok/wiki/Configuration#Delay)
This delay refers to how often the mod checks for new donatons.
## MC Name ([String](https://github.com/Musician101/DonationHavok/wiki/Configuration#String))
This is the name of the default player that is to be targeted by rewards.
## Streamer Name ([String](https://github.com/Musician101/DonationHavok/wiki/Configuration#String))
This is the name of the streamer who's interacting with this mod.
## Replace Unbreakable Blocks ([Boolean](https://github.com/Musician101/DonationHavok/wiki/Configuration#Boolean))
If set to true, this will allow rewards to replace blocks that are otherwise considered unbreakable. A prime example of this is Bedrock.
## Non-Replaceable Blocks (List [String](https://github.com/Musician101/DonationHavok/wiki/Configuration#String))
This is a list of block [IDs](https://github.com/Musician101/DonationHavok/wiki/Configuration#ID) that the mod will not replace when triggering rewards.
## Rewards (List)
This is where all of the reward tiers are stored.
### Min. Amount ([Double](https://github.com/Musician101/DonationHavok/wiki/Configuration#Double))
This is the minimum required amount for a donation to trigger the reward tier.
### Allow Target Via Note ([Boolean](https://github.com/Musician101/DonationHavok/wiki/Configuration#Boolean))
If set to true, then this will allow donors to target specific players in their note by typing an `@` symbol right before their intended target's name.
### Target All Players ([Boolean](https://github.com/Musician101/DonationHavok/wiki/Configuration#Boolean))
If set to true, then this will target any and all players who are currently on the server.
### [Delay](https://github.com/Musician101/DonationHavok/wiki/Configuration#Delay)
In this case, the delay is to add a little gap between when the donation is received, and when it's triggered. This is especially useful if you happen to receive back to back donations.
### Name ([String](https://github.com/Musician101/DonationHavok/wiki/Configuration#String))
This is the name of the reward tier. This is usually used to help give a hint as to what the reward has in store.
### Blocks (List)
This is where the list of blocks that are spawned will go. It is possible to create large structures with this, though it's not recommended.
Values:
* [Delay](https://github.com/Musician101/DonationHavok/wiki/Configuration#Delay)
* [Integer](https://github.com/Musician101/DonationHavok/wiki/Configuration#Integer) [XYZ Offset](https://github.com/Musician101/DonationHavok/wiki/Configuration#XYZOffset)
* [Block State](https://minecraft.gamepedia.com/Block_states) of the block, including the block's [ID](https://github.com/Musician101/DonationHavok/wiki/Configuration#ID).
* [Tile Entity](https://minecraft.gamepedia.com/Chunk_format#Block_entity_format) for the block. This is based off of the block's [NBT](https://minecraft.gamepedia.com/NBT_format) and should be followed strictly to achieve the appropriate results/
### [Commands](https://minecraft.gamepedia.com/Commands) (List)
This is where the list of commands that will be executed will go. Remember that you can either chain commands here, or create [Functions](https://minecraft.gamepedia.com/Function) that could enhance the reward.
Values:
* [Delay](https://github.com/Musician101/DonationHavok/wiki/Configuration#Delay)
* Command
### Entities (List)
This is where the list of entities will go. Be aware of how powerful your computer/server is!
Values:
* [Delay](https://github.com/Musician101/DonationHavok/wiki/Configuration#Delay)
* [Double](https://github.com/Musician101/DonationHavok/wiki/Configuration#Double) [XYZ Offset](https://github.com/Musician101/DonationHavok/wiki/Configuration#XYZOffset)
* [NBT](https://github.com/Musician101/DonationHavok/wiki/Configuration#NBT) is the raw data for the entity and includes the entity's [ID](https://github.com/Musician101/DonationHavok/wiki/Configuration#ID). The [format](https://minecraft.gamepedia.com/Chunk_format#Entity_format) should be followed strictly to achieve the appropriate results.
### Items (List)
This is where the items will go. The items will spawn on top of the player as an entity.
Values:
* [Delay](https://github.com/Musician101/DonationHavok/wiki/Configuration#Delay)
* [Item Stack](https://minecraft.gamepedia.com/Player.dat_format#Item_structure), stored as raw [NBT](https://github.com/Musician101/DonationHavok/wiki/Configuration#NBT).
### Messages (List)
This is where the messages go.
Values:
* [Delay](https://github.com/Musician101/DonationHavok/wiki/Configuration#Delay)
* [Broadcast](https://github.com/Musician101/DonationHavok/wiki/Configuration#Boolean): When set to true, it will send the configured message to everyone on the server.
* [Message](https://minecraft.gamepedia.com/Commands#Raw_JSON_text) uses JSON formatting to configure what is said and how it's formatted. It can even include some click and/or hover events! Make sure to read up on the format carefully though.
### Particles (List)
This is where particles go. Again, be aware of how powerful your computer/server is.
Values:
* [ID](https://github.com/Musician101/DonationHavok/wiki/Configuration#ID)
* [Delay](https://github.com/Musician101/DonationHavok/wiki/Configuration#Delay)
* [Double](https://github.com/Musician101/DonationHavok/wiki/Configuration#Double) [XYZ Offset](https://github.com/Musician101/DonationHavok/wiki/Configuration#XYZOffset)
* XYZ Velocity, particles are able to be given movement while they're active. This is represented as a [Double](https://github.com/Musician101/DonationHavok/wiki/Configuration#Double) for each axis.
### Sounds (List)
This is where sounds go. Vanilla sounds work out of the box because the server already knows they exist, but custom sounds will only work if the server has a [resource pack](https://minecraft.gamepedia.com/Resource_pack) set. Players can opt out of the resource pack if they do not want to use it.
Values:
* [ID](https://github.com/Musician101/DonationHavok/wiki/Configuration#ID)
* [Delay](https://github.com/Musician101/DonationHavok/wiki/Configuration#Delay)
* [Double](https://github.com/Musician101/DonationHavok/wiki/Configuration#Double) [XYZ Offset](https://github.com/Musician101/DonationHavok/wiki/Configuration#XYZOffset)
* [Pitch](https://github.com/Musician101/DonationHavok/wiki/Configuration#Float)
* [Volume](https://github.com/Musician101/DonationHavok/wiki/Configuration#Float)
# Target Players (List [String](https://github.com/Musician101/DonationHavok/wiki/Configuration#String))
The list of players this reward should target.
# Trigger Tiers (List [Double](https://github.com/Musician101/DonationHavok/wiki/Configuration#Double))
The list of reward tier amounts that will be triggered right after this one. It's best to be precise so you don't accidentally have the wrong reward trigger.
# Example Config
```JSON
{
  "access_token": "token",
  "generate_book": true,
  "delay": 10,
  "mc_name": "Musician101",
  "streamer_name": "Musician101",
  "replace_unbreakable_blocks": false,
  "non_replaceable_blocks": [
    "minecraft:chest"
  ],
  "rewards": [
    {
      "min_amount": 1.0,
      "rewards": {
        "allow_target_via_note": true,
        "target_all_players": false,
        "delay": 0,
        "name": "A Default Reward",
        "blocks": [
          {
            "delay": 0,
            "x_offset": 1,
            "y_offset": 0,
            "z_offset": 0,
            "block_state": {
              "id": "minecraft:chest",
              "facing": "north"
            },
            "tile_entity": {
              "Items": [
                {
                  "Slot": 0,
                  "id": "minecraft:stone",
                  "Count": 1,
                  "tag": {
                    "display": {
                      "Name": "Oh Hai ;D"
                    }
                  },
                  "Damage": 0
                }
              ]
            }
          }
        ],
        "commands": [
          {
            "delay": 0,
            "command": "/say Quack \\_o\u003c"
          }
        ],
        "entities": [
          {
            "delay": 0,
            "x_offset": 0.0,
            "y_offset": 0.0,
            "z_offset": 0.0,
            "nbt": {
              "id": "minecraft:chicken",
              "CustomName": "Duck",
              "CustomNameVisible": 1
            }
          }
        ],
        "items": [
          {
            "delay": 0,
            "item_stack": {
              "id": "minecraft:wheat_seeds",
              "Count": 1,
              "tag": {
                "display": {
                  "Name": "Duck Feed"
                }
              },
              "Damage": 0
            }
          }
        ],
        "messages": [
          {
            "delay": 0,
            "broadcast": true,
            "message": {
              "text": "Hey look, a default message :D"
            }
          }
        ],
        "particles": [
          {
            "id": "hugeexplosion",
            "delay": 0,
            "x_offset": 0.0,
            "y_offset": 0.0,
            "z_offset": 0.0,
            "x_velocity": 0.0,
            "y_velocity": 0.0,
            "z_velocity": 0.0
          }
        ],
        "sounds": [
          {
            "delay": 0,
            "x_offset": 0.0,
            "y_offset": 0.0,
            "z_offset": 0.0,
            "pitch": 1.0,
            "volume": 1.0,
            "id": "minecraft:entity.generic.explode"
          }
        ],
        "target_players": [
          "Potato"
        ],
        "trigger_tiers": [
          1.0
        ]
      }
    }
  ]
}
```