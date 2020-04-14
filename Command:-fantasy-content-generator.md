# Command: fantasy-content-generator

## General
Aliases: `%fcg`, `%generate`, `%gen`

Description: Uses the functions of [Fantasy Content Generator](https://github.com/thomascgray/fantasy-content-generator) by Tom Gray.

## Subcommands (actions)

### Name
Usage: `%fcg name [optional parameters]`

Parameters:
* `-r`: race
* `-g`: gender

### NPC
Usage: `%fcg npc [optional parameters]`

Parameters:
* `-r`: race
* `-g`: gender
* `-s`: seed, to access a previously generated character
* `-wa`: worldanvil, appends a link at the end of the response that creates a new article on WorldAnvil

### Settlements
Usage: `%fcg [settlement/sett/town/city/s] [optional parameters]`

Parameters:
* `-t`: type, can be any of the following: `thorp`, `hamlet`, `village`, `small_town`, `medium_town`, `large_town`, `small_city`, `medium_city`, `large_city`, `great_city`, `metropolis`
* `-n`: name, if not specified, the bot will choose a random name
* `-wa`: worldanvil, appends a link for both the settlement and the establishment at the end of the response that create new articles on WorldAnvil