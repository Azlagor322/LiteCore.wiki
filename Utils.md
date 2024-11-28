# Dispatch command
Some plugins allow you to execute commands when performing actions
<img src="https://imgur.com/3HfrzFh.png" alt="drawing" width="500"/>  
**Placeholders**  
`%random_MIN_MAX%` - get a random number. (Example: `%random_0_5%` - can generate numbers `0`,`1`,`2`,`3`,`4`,`5`)  
`%randomlist_ELEMENT1_ELEMENT2_ELEMENT3_...%` - get a random element. (Example: `%randomlist_one_two_three%` - can generate `one`,`two`,`three`)  

**Custom Commands**  
The plugin contains internal commands. They are not initialized on the server, but can be processed by the plugin.  
<img src="https://imgur.com/VdwYijo.png" alt="drawing" width="500"/>

| Command         | Description                     |
|-----------------|---------------------------------|
| close_inventory | Closes the player's inventory   |
| plugin_message  | Send message with plugin prefix |
| message         | Send message                    |
| server_message  | Send message to all players     |

# Title progress generator
This placeholder allows you to fill in the progress in the form of a line.
```text
%litecore_line[size=10,s1={#5B9EE7}§m ,s2=§8§m ,l={#5B9EE7}🌢 ,r= {#5B9EE7}🌢,data=water]%
```
<img src="https://imgur.com/gzRyean.png" alt="drawing" width="600"/>.  
`l`/`r` - symbols of the left/right side  
`s1` - full placeholder character  
`s2` - empty placeholder character  
`size` - line length  
`data` - what data will be transferred to the progress

# Message Manager
You can send the title to players, set the text for `sendTitle(Title Text, Subtitle Text)` or `sendActionBar(Message)`
Example: ` "gui.haveInsomnia": "sendTitle(§cYou have insomnia,§7Do you need medication)"`

# LiteAnimation
The module allows you to play sounds and particles  
```json
    {
      "lite_animation": 
      {
        "sound_1": "ENTITY_ITEM_PICKUP",
        "sound_2": "ENTITY_ITEM_PICKUP:1:1",
        "particle_1": "COMPOSTER",
        "particle_2": "COMPOSTER:20",
        "particle_3": "COMPOSTER:20:0.5:0.5:0.5"
      }
}
``` 
Sound format: `sound_name`:`vol`:`pitch`  
Particle format: `particle_name`:`amount`:`offset_x:`offset_y`:`offset_z`  