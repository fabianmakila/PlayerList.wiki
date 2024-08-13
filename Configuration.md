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