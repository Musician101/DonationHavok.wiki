### Bits Trigger Rewards (bits_trigger)
A [boolean](https://github.com/Musician101/DonationHavok/wiki/Configuration-Terminology#boolean), if set to true, that will allow cheers (a.k.a. bit donations) to trigger the rewards. Remember that 1 bit is the equivalent to $0.01.
### [Commands (commands)](https://github.com/Musician101/DonationHavok/wiki/Twitch-Chat-Command-Configuration)
Edit the settings for the [Twitch chat commands](https://github.com/Musician101/DonationHavok/wiki/Twitch-Chat-Commands).
### Enable (enable)
A [boolean](https://github.com/Musician101/DonationHavok/wiki/Configuration-Terminology#boolean), if set to true, that will enable Twitch integration.
### Factor Subscription Streaks Into the Final Total (factor_sub_streak)
A [boolean](https://github.com/Musician101/DonationHavok/wiki/Configuration-Terminology#boolean), if set to true, that will divide the current streak by the amount of months the [subscription tier]() represents and then multiplies it by the cost of the tier.
### Round Subscription Tier Costs (round_subs)
A [boolean](https://github.com/Musician101/DonationHavok/wiki/Configuration-Terminology#boolean), if set to true, that will round the cost of the subscription cost to the nearest dollar.
### Subscriptions Trigger Rewards (subs_trigger)
A [boolean](https://github.com/Musician101/DonationHavok/wiki/Configuration-Terminology#boolean), if set to true, that will allow subscriptions to trigger the rewards.
### Streamer Name (streamer_name)
A [string](https://github.com/Musician101/DonationHavok/wiki/Configuration-Terminology#string) that represents the name of the streamer who's chat the mod join.
## Twitch Subscription Tiers
|   Tier    | Months | Cost  |
|:---------:|:------:|:-----:|
|  Tier 1   |   1    | $5.99 |
|  Tier 2   |   3    | $9.99 |
|  Tier 3   |   6    | $24.99|
|  Prime*   |   1    | $5.99 |
| Unknown** |   1    | $5.99 |

*Technically Prime is free, but it represents monetary value is that of a Tier 1 sub.

**You should never purposefully set this as it's only there if a situation arises where a subscription tier isn't recognized.