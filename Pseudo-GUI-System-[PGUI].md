## PGUI System
The PGUI System is a pseudo-graphical user interface created with html tags.
It is used to wrap output data from the bot such as messages, images, etc and neatly present it to the server in the form of an html table with clean formatting.

<hr>

### Simple Pre-Configured PGUI
Use one of the two commands below:
1) Simple PGUI with only text content
    - <b>quick_gui(...)</b>
2) Simple PGUI with only text content and 1 image (with an optional caption)
    - <b>quick_gui_img(...)</b>

<b>Need a more custom PGUI to fit your needs? Make one from scratch as shown below with my 5-step guide.</b>
<br>

### Custom PGUI - 5 Step Guide
1) Open the PGUI Container:
    - <b>open_box(...)</b>
2) Prepare PGUI Content:
    - <b>make_content(...)</b>
3) Fill the PGUI Container with PGUI Content:
    - <b>append_row(...)</b>
4) Close the PGUI Container:
    - <b>close_box(...)</b>
5) Display the PGUI:
    - <b>display_box(...)</b>
<hr>

### PGUI API Quick Start For Custom Plugins:
<b> Most plugins will probably only need the 'quick_gui' and 'quick_img_gui' methods to get pgui integration.</b><br>
To send output data wrapped in a PGUI, you have the following methods available:<br>
- <b>quick_gui(...)</b> - This method creates a quick pgui using the default pgui properties set in the config.ini file.
    It wraps text content in a pgui and sends it to the server to display.
    Refer to any built-in plugin that displays data to see how this method is used.
    - <b>Overrides</b>:
        - <b>channel</b>: None or "channel name". Sends the pgui message to the specified channel.
          'None' echoes it to the current channel the bot is in. (default=None)
        - <b>user</b>: None or "user name". Sends the pgui message to a specified user. (default=None)
        - <b>ignore_whisper</b>: Decide if the echo message should ignore whisper targets. (default=False)
        - <b>text_type</b>: "data" for normal text, "header" for header text. (default="data")
        - <b>text_color</b>: "red", "white", "blue" and any other Qt supported color strings which overrides the text color 
          of the pgui. (default="white")
        - <b>text_font</b>: None, "Calibri", "Impact", "Comic Sans" and any other Qt supported font. (default=set in config.ini)
        - <b>text_align</b>: "center", "left", or "right" for text alignment formatting in html. (default="center")
        - <b>bg_color</b>: "red", "white", "blue" and any other Qt supported color strings which overrides the background 
          canvas color of the pgui. (default="black")
        - <b>border</b>: None or float/int value. Works the same as table borders in html. (default=None)
        - <b>row_align</b>: "center", "left", or "right" for table row alignment formatting in html. (default="center")
        - <b>cellpadding</b>: "1, 2, 3, etc". Works the same as table cell padding in html. (default="5")
        - <b>cellspacing</b>: "1, 2, 3, etc". Works the same as table cell spacing in html. (default="5")
- <b>quick_gui_img(...)</b> - This method creates a quick pgui with image support using the default pgui properties set in 
  the config.ini file. It wraps image content in a pgui and sends it to the server to display.
  Refer to the youtube plugin to see how this method is used for youtube thumbnails.
    - <b>Overrides</b>:
        - <b>format</b>: True/False, use True if the image needs to be formatted for mumble or False if it is already 
          pre-processed. (default=False)
        - <b>caption</b>: None or "caption_text". Appends a text caption to the image. (default=None)
        - <b>caption_font</b>: None or "Calibri", "Impact", "Comic Sans" and any other Qt supported font. (default=set in 
          config.ini)
        - <b>caption_align</b>: "center", "left", or "right" for text alignment formatting in html.
        - <b>bg_color</b>: "red", "white", "blue" and any other Qt supported color strings which overrides the background 
          canvas color of the pgui. (default="black")
        - <b>channel</b>: None or "channel name". Sends the pgui message to the specified channel.
          'None' echoes it to the current channel the bot is in. (default=None)
        - <b>user</b>: None or "user name". Sends the pgui message to a specified user. (default=None)
        - <b>ignore_whisper</b>: Decide if the echo message should ignore whisper targets. (default=False)
        - <b>img_size</b>: Set the finalized image size goal after processing. (default=65536 (65Kb))
        - <b>cellspacing</b>: "1, 2, 3, etc". Works the same as table cell spacing in html. (default="5")
- <b>open_box(...)</b> - This method opens a container for pgui allowing full customization of what the pgui contains. 
  Refer to the help plugin to see how this method is used.
    - <b>Overrides</b>:
        - <b>bg_color</b>: "red", "white", "blue" and any other Qt supported color strings which overrides the background 
          canvas color of the pgui. (default="black")
        - <b>border</b>: None or float/int value. Works the same as table borders in html. (default=None)
        - <b>align</b>: None, "center", "left", "right". Works the same as table alignment in html. (default=None)
        - <b>cellpadding</b>: "1, 2, 3, etc". Works the same as table cell padding in html. (default="5")
        - <b>cellspacing</b>: "1, 2, 3, etc". Works the same as table cell spacing in html. (default="5")
- <b>make_content(...)</b> - This method takes in text-content and prepares it so that it is ready to use for the PGUI. This is used when a custom gui is being made after the open_box() method.
    - <b>Overrides</b>:
        - <b>text</b>: Any string text-content.
        - <b>text_type</b>: "data" or "header". "data" content is formatted like regular text and "header" content is bold.
        - <b>text_color</b>: "red", "white", "blue" and any other Qt supported color strings which overrides the text color 
          of the pgui. (default="white")
        - <b>text_font</b>: None, "Calibri", "Impact", "Comic Sans" and any other Qt supported font. (default=set in config.ini)
        - <b>text_align</b>: None, "center", "left", "right". Works the same as text alignment in html. (default="center")
        - <b>image</b>: True/False. Sets the image flag so that the PGUI can format the image into a usable format.
- <b>append_row(...)</b> - This method takes in prepared PGUI content and appends it to the PGUI with appropriate table formatting. This is used when a custom gui is being made after the open_box() method.
    - <b>Overrides</b>:
        - <b>content</b>: Any string text-content.
        - <b>align</b>: None, "center", "left", "right". Works the same as table row alignment in html. (default="center")
- <b>append_content(...)</b> - This method takes in non-prepared text-content and appends it directly to the PGUI content without any formatting. For most cases, I recommend using the append_row() method as it creates a cleaner gui.
    - <b>Overrides</b>
        - <b>content</b>: Any string text-content.
- <b>close_box()</b> - This method closes a pgui container to prepare it for displaying. 
  Refer to the help plugin to see how this method is used.
- <b>display_box(...)</b> - This method displays uses a closed pgui container and sends it to the server to display. 
  Refer to the help plugin to see how this method is used.
    - <b>Overrides</b>:
        - <b>user</b>: None or "user name". Sends the pgui message to a specified user. (default=None)
- <b>get_box_content()</b>: Returns the contents of the currently open PGUI container.
- <b>clear_display()</b>: Clears the contents of the currently open PGUI container.

<h3> For the full comprehensive list of methods and pgui functionality, please check the pgui.py script in the lib directory.</h3>