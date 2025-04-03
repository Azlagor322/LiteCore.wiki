# About
This file contains translation languages and GUI configuration.
# Translation
The translation contains format: `"key"`:`"translation"`.
Any language key must contain the beginning of `"gui."`.
# Guis

Below is an example of a custom GUI
```json
 {
  "guis": {
    "example": {
      "sound": "ENTITY_EXPERIENCE_ORB_PICKUP:2:0.5",
      "title": "!!! ALL LINES SUPPORTED Placeholders like %placeholder_1%",
      "icons": [
        {
          "id": "1",
          "displayName": "Display_Name",
          "material": "PAPER",
          "custom_model_data": "1001",
          "head_url": "f2f52f927efffd5d6cdb4ee6b78f9b54adbd02fe723445609d939b92523b6f67",
          "lore": [
            "line1",
            "line2",
            "line3"
          ],
          "pattern": "button",
          "actions": [
            "open:example",
            "command:say Hello world"
          ],
          "modifications":[
            "hide_tooltip"
          ],
          "sound": "ENTITY_EXPERIENCE_ORB_PICKUP:0.5:2"
        }
      ],
      "map": [
        "0 0 0 0 0 0 0 0 0",
        "0 0 0 1 1 1 0 0 0",
        "0 0 0 0 0 0 0 0 0"
      ],
      "map_bedrock": [
        "0 0 0 0 0 0",
        "0 0 0 0 0 0",
        "0 1 1 1 1 0",
        "0 1 1 1 1 0",
        "0 0 0 0 0 0",
        "0 0 0 0 0 0"
      ]
    }
  }
}
```
```json
{
  "guis": {
    "key_1": {/*gui_data_1*/},
    "key_2": {/*gui_data_2*/},
    "key_3": {/*gui_data_3*/}
  }
}
```  
`Java`  
<img src="https://imgur.com/CI5oI1V.png" alt="drawing" width="300"/>  
`Bedrock`  
<img src="https://imgur.com/EcM8BYR.png" alt="drawing" width="300"/>  

# GUI
`sound`: The sound that will be produced when you click on any icon. Format: `sound`:`volume`:`pitch`. List: https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/Sound.html  
`title`: Inventory title.  
`icons`: Array of icons. Here the icons that will be used in the gui are initiated.  
`map`: Map of icon locations, by ID.
# Icon
```json
{
  "id": "1",
  "displayName": "Display_Name",
  "material": "PAPER",
  "lore": [
    "line1",
    "line2",
    "line3"
  ],
  "pattern": "button",
  "actions": [
    "open:example",
    "command:say Hello world"
  ],
  "sound": "ENTITY_EXPERIENCE_ORB_PICKUP:0.5:2"
}
```
`id`: Icon id.  
`displayName`: Icon display name.  
`material`: Icon item material. Material list: https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/Material.html  
`custom_model_data`: Custom item model  
`lore`: Icon item lore.  
`pattern`: Icon behavior. Many icons can be reserved as system icons for the plugin to work; they are marked in this field.  
`actions`: Performing actions after clicking an icon. `open:%gui_name%`,`command:%my_command%`.  
`sound`: Sound when pressing an icon. Takes precedence and replaces the sound that is selected for the entire GUI.  