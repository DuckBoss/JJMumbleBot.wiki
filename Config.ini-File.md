### Setting up your Config.ini File
#### Manual Method
1) Copy the `config_template.ini` file from your `JJMumbleBot/cfg/templates/` directory to your `JJMumbleBot/cfg` folder.
2) Follow the instructions in the individual sections of the config below to setup your own `config.ini` file.<br>
<b>Note: Don't use quotations in any text elements in the `config.ini` file</b><br>
<b>Note: Use absolute paths for all directories/paths in the `config.ini` file</b>
#### Web Interface Method
1) Visit this link: <a href="https://duckboss.github.io/JJMumbleBot/pages/qsu.html">Quick Setup Utility - Web Interface for Config.ini File Creation</a>
2) Fill in all the required fields, and click the "Download Config.ini File" button to generate the `config.ini` file for the bot.
3) Place the `config.ini` file in your `JJMumbleBot/cfg` folder.
<br>


### [Connection Settings] (REQUIRED)
Enter your server ip here, don't use quotations.
<br>
(example - 127.0.0.1)
<br>
`
ServerIP = SERVER_IP
`
<br>

Enter your bot username here, If the bot is registered with a certificate, the name must match the name in the certificate.<br>
(example - JJMumbleBot)
<br>
`
UserID = USERNAME
`
<br>

Enter the server password here to authenticate the bot.
<br>
(example - MyServerPassword123)
<br>
`
ServerPassword = PASSWORD
`
<br>

Enter the server port number here so the bot can connect to the server.
<br>
(example - 68734)
<br>
`
ServerPort = PORT_NUMBER
`
<br>

Enter the file path to your certificate. If your server doesn't require a certificate, leave this blank.
<br>
(example - /my/path/to/cert.pem)
<br>
`
UserCertification = CERT_FILE_PATH
`
<br>

Specify the default channel the bot should join when it connects to the server.
<br>
(example - Root)
<br>
`
DefaultChannel = DEFAULT_CHANNEL_NAME
`
<br>

Enter the bot owner's display name here. The bot must have at least 1 super user to be able to control all bot commands.
<br>
(example - SuperUserJason)
<br>
`
DefaultSuperUser = DEFAULT_SUPER_USER_NAME
`
<br>

The default comment associated with the bot that is shown to users when they view the bot's comment. This can be left blank.
<br>
(example - This is JJMumbleBot!)
<br>
`
DefaultComment = 
`
<br>

### [Web Interface] (OPTIONAL)
To enable the web interface for the bot, check the box. Uncheck it to disable.
<br>
`
EnableWebInterface = true
`
<br>

This sets the web server IP.
<br>
(example - 192.168.1.100, 127.0.0.1, etc)
<br>
`
WebServerIP = 127.0.0.1
`
<br>

This sets the port of the web server for the main web interface page.
<br>
(example - 7000)
<br>
`
WebPagePort = 7000
`
<br>

This sets the port of the web socket on the web interface providing live data.
<br>
(example - 7001)
<br>
`
WebSocketPort = 7001
`
<br>

This sets the the tick rate of the web interface loop. [Recommended 0.1 - 2]
<br>
(example - 1)
<br>
`
WebTickRate = 1
`
<br>

### [Media Directories] (REQUIRED)
Temporary media directory to store youtube thumbnails and other images content. This directory is cleared when the bot exits
<br>
(example - path/to/temp_media_dir)
<br>
`
TemporaryMediaDirectory = TEMP_MEDIA_DIR_PATH
`
<br>

Permanent media directory to store sound board clips, and other media that won't be deleted when the bot exits
<br>
(example - path/to/perm_media_dir)
<br>
`
PermanentMediaDirectory = PERM_MEDIA_DIR_PATH
`
<br>

### [Logging] (REQUIRED)
To enable logging for the bot, set this to true. Set it to false to disable.
<br>
`
EnableLogging = true
`
<br>

This sets the maximum number of logs the bot can have at a time before it overwrites the oldest one.
<br>
`
MaxLogs = 20
`
<br>

This is the path to directory where logs are stored. All bot logs will be stored in this directory.
<br>
(example - my/path/to/logs)
<br>
`
LogDirectory = LOGS_DIR_PATH
`
<br>

### [Plugin Settings] (OPTIONAL)
Disables plugins that are included in this list for regular operation. You can leave the list empty.
<br>
(example: DisabledPlugins = ["youtube", "sound_board"])
<br>
`
DisabledPlugins = []
`
<br>

The list of plugins that are available during safe-mode operation of the bot.
(example: SafeModePlugins = ["core_commands", "bot_commands", "auto-updater"])
<br>
`
SafeModePlugins = ["core_commands", "bot_commands"]
`
<br>

The root channels in which the creation of temporary channels are allowed. Change this list to include the channels in your server that you allow the bot to create temporary channels in.
<br>
(example: AllowedRootChannelsForTempChannels = ["Root", "MyChannel", "MyChannel2"]
<br>
`
AllowedRootChannelsForTempChannels = ["Root"]
`
<br>

### [Main Settings] (OPTIONAL)
Enable automatic internal database backups by checking the box, or disable by unchecking it.
<br>
`
EnableDatabaseBackup = True
`
<br>

Enable stereo output by setting this to True, or disable by setting it to False.
<br>
`
UseStereoOutput = True
`
<br>

The execution tick rate of commands in the command queue [Must be an integer/float]
<br>
`
CommandTickRate = 0.1
`
<br>

Maximum commands in a multi-command input (this includes multi-commands in aliases) [Must be an integer]
<br>
This determines the number of commands that can be inputted in a single line
<br>
`
MultiCommandLimit = 100
`
<br>

Maximum commands per queue (this includes commands in aliases) [Must be an integer]
<br>
This determines the maximum number of commands that the bot can process in it's queue.
<br>
`
CommandQueueLimit = 500
`

The command token to identify commands in the chat [Must be a single character]
<br>
`
CommandToken = !
`
<br>

The number of commands to store in the command history tracker [Must be an integer]
<br>
`
CommandHistoryLimit = 25
`
<br>

### [PGUI Settings] (OPTIONAL)
Determines the default background color of the UI canvas.
<br>
Refer to the following for more information on the limitations: 
<br>
<a href="https://doc.qt.io/qt-5/richtext-html-subset.html">Qt5 Html Subset</a>
<br>
<a  href="https://doc.qt.io/qt-5/qcolor.html#setNamedColor">Qt5 Named Colors</a>
<br>
`
CanvasBGColor = black
`
<br>

Determines the default background color of images in the UI canvas.
<br>
`
CanvasImageBGColor = black
`
<br>

Determines the default canvas alignment using html alignment tags
<br>
(example: center/left/right)
<br>
`
CanvasAlignment = center
`
<br>

Determines the default canvas border size [Recommended: 0]
<br>
`
CanvasBorder = 0
`
<br>

Determines the default canvas text color
<br>
`
CanvasTextColor = white
`
<br>

Determines the default font family for all PGUI content (can use all fonts supported by Qt5)
<br>
`
DefaultFont = Calibri
`
<br>

Determines the default header text color
<br>
`
HeaderTextColor = red
`
<br>

Determines the default index text color
<br>
`
IndexTextColor = cyan
`
<br>

Determines the default sub-header text color
<br>
`
SubHeaderTextColor = yellow
`
<br>