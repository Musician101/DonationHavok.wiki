### Delay (delay)
There's a lot of sections of the config that have a `delay` value. This value is an [Integer](https://github.com/Musician101/DonationHavok/wiki/Configuration-Terminology#Integer) and is measured in server ticks. Minecraft's in game clock in measured in ticks. 20 ticks is one real world second.
### ID (id)
In Minecraft, just about everything has an ID. Blocks, Items, Entities, Sounds, and Particles are all examples of this.
The majority of IDs in Minecraft are [Strings](https://github.com/Musician101/DonationHavok/wiki/Configuration-Terminology#String) and are usually prefixed by the mod's ID. In the case of Minecraft, this would simply be `minecraft`. For the popular mod ChanceCubes, this would be `chancecubes`.
Examples
* Block - minecraft:stone
* Entity - minecraft:chicken
* Item - minecraft:apple
* Particle - hugeexplosion
* Sound - minecraft:entity.generic.explode
### XYZ Offset (x_offset,y_offset, or z_offset)
A lot of the reward parts have the ability to offset it's spawn location relative to the targeted player(s).
#### [Double](https://github.com/Musician101/DonationHavok/wiki/Configuration-Terminology#Double)
The entity, particle, and sound parts have Double offsets.
#### [Integer](https://github.com/Musician101/DonationHavok/wiki/Configuration-Terminology#Integer)
Only the block parts are use Integers as their offset because their coordinates are Integers.