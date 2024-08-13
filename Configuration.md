The config.yml file is located at `/plugins/PlayerList` folder.

## Playerlist
### Header and footer
Example header and footer:
```yaml
playerList:
  header:
  - <red><bold>First line is red and bold
  - <rainbow>Hey look this is rainbow
  footer:
  - 'This uses MiniPlaceholders to show player ping -> <player_ping>'
```

### Playerlist name
The option `playerlist.playerListName` can be used to change the name shown in the player list.

For displaying prefixes and such it is preferred to use scoreboard instead as that will also display them above the players.
However for cases where the scoreboard features can't be used it is perfectly applicable to include the prefix here.

Example custom name:
```yaml
playerList:
  ...
  # This can be used for example displaying nickname in the player list
  playerListName: <someplugin_nickname>
```

## Scoreboard
The scoreboard features are disabled by default as it might collide with other plugins using the scoreboard.

> [!IMPORTANT]
> Please keep in mind that the player can only be in one scoreboard at any time. As such any other plugins modifying the scoreboard will interfere with this unless configured properly.

### Teams
The plugin uses scoreboard teams to achieve many functionality, such as the playerlist sorting.

### Prefix and suffix
This is the preferred way to display prefixes and suffixes which will display them in both playerlist and above the players heads.

### Sorting
There are multiple sorting options available. You define the sorter in the following format: `<sorter>:<order>:<options>`.

The order can be either `ASCENDING` or `DESCENDING`.

#### LuckPerms
The `LUCKPERMS` sorter has 3 different sorters available: `PREFIX_WEIGHT, SUFFIX_WEIGHT, GROUP_WEIGHT`.

To use the prefix weight in descending order you would do:
```yaml
scoreBoard:
  ...
  team:
    ...
    sorters:
    - LUCKPERMS:DESCENDING:PREFIX_WEIGHT
```

#### Placeholder
The placeholder sorter currently only supports MiniPlaceholders.

In this example we sort the players in the descending player name order.
```yaml
scoreBoard:
  ...
  team:
    ...
    sorters:
    - PLACEHOLDER:DESCENDING:<player_name>
```

### Team options
These options reflect the same settings that would otherwise be available for vanilla scoreboard teams.

Example settings:
```yaml
scoreBoard:
  ...
  team:
    ...
    collisions: true
    deathMessages: true
    nameTags: true
```