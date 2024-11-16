# About
The config includes a number of required parameters:  
`version`: version of the plugin you are using. This parameter is updated automatically. If the config version is different from the plugin version, there will be an automatic update.  
`plugin_prefix`: Any messages that the plugin will send will contain this prefix.  
`auto_update_customization`: Automatically updates customization.json if you have updated the plugin. Adds new elements or pages for customization.  I advise you to disable it if you are using your custom menu, because... New icons/translations may be released that may take precedence over your own in the GUI map.  
`worlds_white_list`: Worlds where the plugin will work  
`data_base`: Example: `"data_base": "ip:port:login:password:db_name"`. After connecting, a table will be created automatically.

# Time format
`time_format`: Allows you to set a custom time display.  
• Example (1day 15min 20sec): `"%days_d %%hours_h %%minutes_min %%seconds_sec %"` - will show you `1d 15min 20sec`  
• Example (1day 15min 20sec): `"%days_days:%%hours_h %%minutes_minutes:%%seconds_seconds%"` - will show you `1days:15minutes:20seconds`  
• Example (1day 15min 20sec): `"%days_DD(day) %%hours_HH(hour) %%minutes_MM(minute) %%seconds_SS(second) %"` - will show you `1DD(day) 15MM(minute) 20SS(second)`  
