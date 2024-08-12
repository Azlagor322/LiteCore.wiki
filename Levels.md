# About
The plugin contains an internal level system.
# Mechanics
The player has 500 experience. To reach the next level he needs to gain 1000 experience points. If a player is given 600 points, then 1000 points will be spent on leveling up and he will have 100 points left.
# Levels
Examples of level configurations
```json
{
  "levels": [
    {
      "display_name": "{#707173}Rank D",
      "need_exp": 0
    },
    {
      "display_name": "{#97ADA5}Rank C",
      "need_exp": 200,
      "rewards": [
        "/money give %player_name% 500"
      ]
    },
    {
      "display_name": "{#C5DB6D}Rank B",
      "need_exp": 500,
      "rewards": [
        "/money give %player_name% 1000"
      ]
    }
  ],
  "new_level_msg": "Congratulations! You have reached %level_name%!"
}
```

```json
{
  "levels": [
    {
      "display_name": "1",
      "need_exp": 0
    },
    {
      "display_name": "2",
      "need_exp": 200
    },
    {
      "display_name": "3",
      "need_exp": 500
    }
  ],
  "new_level_msg": "Congratulations! You have reached level %level_name%!"
}
```

`display_name`: Level display name.  
`need_exp`: The required amount of experience at which the player will up to the next level
`new_level_msg`: The message that the player will see when leveling up  
`rewards`: [Dispatch command](https://github.com/Azlagor322/LiteCore/wiki/Utils)
