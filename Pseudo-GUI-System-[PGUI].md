## PGUI System
The PGUI System is a pseudo-graphical user interface created with html tags.
It is used to wrap output data from the bot such as messages, images, etc and neatly present it to the server in the form of an html table with clean formatting.

### PGUI API For Custom Plugins:
To send output data wrapped in a PGUI, you have the following methods available:<br>
- <b>quick_gui(...)</b> - This method creates a quick pgui using the default pgui properties set in the config.ini file.
    It wraps text content in a pgui and sends it to the server to display.
    - <b>Overrides</b>:
        - <b>channel</b>: None or "channel name". Sends the pgui message to the specified channel.
          'None' echoes it to the current channel the bot is in. (default=None)
        - <b>user</b>: None or "user name". Sends the pgui message to the specified user. (default=None)
        - <b>text_type</b>: "data" for normal text, "header" for header text. (default="data")
        - <b>text_color</b>: "red", "white", "blue" and any other Qt supported color strings which overrides the text color 
          of the pgui. (default="white")
        - <b>text_font</b>: "Calibri", "Impact", "Comic Sans" and any other Qt supported font. (default="Calibri")
        - <b>text_align</b>: "center", "left", or "right" for text alignment formatting in html. (default="center")
        - <b>bg_color</b>: "red", "white", "blue" and any other Qt supported color strings which overrides the background 
          canvas color of the pgui. (default="black")
        - <b>border</b>: None or float/int value. Works the same as table borders in html. (default=None)
        - <b>row_align</b>: "center", "left", or "right" for table row alignment formatting in html. (default="center")
        - <b>cellpadding</b>: "1, 2, 3, etc". Works the same as table cell padding in html. (default="5")
        - <b>cellspacing</b>: "1, 2, 3, etc". Works the same as table cell spacing in html. (default="5")