The `config.toml` file is located at `/plugins/PlayerList` directory.

## Groups
Using groups, you can configure player list **header**, **footer** and other options on a **per-world basis**.
A regular expression (regex) is used to define which worlds the group applies.

Groups can stack, meaning that multiple groups can target the same world.
In a typical configuration, you would have one "default" group that targets all the worlds and then could have additional groups that override options for just some of the worlds.

Below is an example of a group configuration:
```toml
[[group]]
player-list-name = "<luckperms_prefix><player_name>"
regex = ".*"
footer = [
	"<rainbow>Every string in a group config supports MiniMessage and MiniPlaceholders",
	"<#04c2ff>The player-list-name in this example uses MiniPlaceholders to display a player's prefix from LuckPerms",
	"Apart from the regex, all group options are optional and can be left out if you don't need them"
]
header = [
	"<green>This is an example group that applies to all worlds",
	"It is useful to have a default group like this, so you don't",
	"need to repeat same settings for each world"
]

[[group]]
regex = "world_nether"
header = [
	"<red>This header is only visible in the Nether!",
	"<yellow>Do note, that all the other options are still inherited from",
	"<yellow>the group above since we didn't define those here"
]
```

A world group is defined by writing `[[group]]` followed by the options, separated by newlines.
The `regex` option is required, while every other option is optional and can be fully omitted.

| Option | Description |
|---|---|
| `header` | Player list header content |
| `footer` | Player list footer content |
| `player-list-name` | The displayed player name in the player list. Can be used to display prefixes, suffixes, etc. |

## Sorting
The player list can be sorted using sorters. Below you can see the example sorter configuration:
```toml
[[sorter]]
criteria = "PREFIX_WEIGHT"
order = "DESCENDING"
type = "LUCKPERMS"

[[sorter]]
case-sensitive = false
criteria = "NAME"
order = "ASCENDING"
type = "PLAYER"
```

The example above is a very common setup where you first sort the players by prefix weight and then by the player names.

When configuring a sorter you must always define a `type` and `order`. The order can be either `ASCENDING` or `DESCENDING`. For the sorter type you can see all the sorters listed below for reference:

#### LuckPerms
The `LUCKPERMS` sorter can sort based on these criteria: `PREFIX_WEIGHT, SUFFIX_WEIGHT, GROUP_WEIGHT`.

To use the prefix weight in descending order you would do:
```toml
[[sorter]]
criteria = "PREFIX_WEIGHT"
order = "DESCENDING"
type = "LUCKPERMS"
```

#### Placeholder
The placeholder sorter supports both MiniMessage and PlaceholderAPI placeholders.

```toml
# MiniPlaceholders
[[sorter]]
case-sensitive = false
order = "DESCENDING"
placeholder = "<player_rank>"
type = "PLACEHOLDER"

# PlaceholderAPI
case-sensitive = false
order = "DESCENDING"
placeholder = "%player_rank%"
type = "PLACEHOLDER"
```