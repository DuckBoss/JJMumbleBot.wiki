## PGUI System
The PGUI System is a pseudo-graphical user interface created with html tags.
It is used to wrap output data from the bot such as messages, images, etc and neatly present it to the server in the form of an html table with clean formatting.

### Usage in custom plugins:
To send output data wrapped in a PGUI, you have the following methods available:<br>
- <b>quick_gui(...)</b> - This method creates a quick pgui using the default pgui properties set in the config.ini file.
    It wraps text content in a pgui and sends it to the server to display.
    - <b>Overrides</b>:
        - <b>text_type</b>: "data" for normal text, "header" for header text. (default="data")
        - <b>text_color</b>: "red", "white", "blue" and any other Qt supported color strings which overrides the text color 
          of the pgui. (default="white")
        - <b>text_font</b>: "Calibri", "Impact", "Comic Sans" and any other Qt supported font. (default="Calibri")
        - <b>text_align</b>: "center", "left", or "right" for text alignment formatting in html. (default="center")
        - <b>bg_color</b>: "red", "white", "blue" and any other Qt supported color strings which overrides the background 
          canvas color of the pgui. (default="black")
        - <b>text_color</b>: "red", "white", "blue" and any other Qt supported color strings. (default="white")