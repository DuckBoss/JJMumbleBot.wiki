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

- **ServerIP**: Enter your server IP here.
- **UserID**: Enter your bot username here, If the bot is registered with a certificate, the name must match the name in the certificate.
- **ServerPassword**: Enter the server password here.
- **ServerPort**: Enter the server port number here.
- **UserCertification**: Enter the file path to your certificate. If your server doesn't require a certificate, leave this blank.
- **AutoReconnect**: Enable/Disable Auto-Reconnect to the server if connection is lost.
- **DefaultChannel**: The default channel the bot joins when it connects to the server
- **DefaultSuperUser**: Enter the bot owner's display name here. The bot must have at least 1 super user to be able to control all bot commands.
- **SelfRegister**: Allows the bot to attempt to self-register to the server.
- **DefaultComment**: Custom bot comments that are shown when users view the bot's comment. This can be left blank.

```
[Connection Settings]

ServerIP = SERVER_IP
UserID = USERNAME
ServerPassword = PASSWORD
ServerPort = PORT_NUMBER
UserCertification = CERT_FILE_PATH
AutoReconnect = False
DefaultChannel = DEFAULT_CHANNEL_NAME
DefaultSuperUser = DEFAULT_SUPER_USER_NAME
SelfRegister = true
DefaultComment = Hello! I am JJMumbleBot!
```

### [Web Interface] (OPTIONAL)
- **EnableWebInterface**: To enable the web interface for the bot, check the box. Uncheck it to disable.
- **WebServerIP**: This sets the web server IP.
- **WebPagePort**: This sets the port of the web server for the main web interface page.
- **WebSocketPort**: This sets the port of the web socket on the web interface providing live data.
- **WebTickRate**: This sets the tick rate of the loop that sends data to the web interface.

```
EnableWebInterface = True
WebServerIP = 127.0.0.1
WebPagePort = 7000
WebSocketPort = 7001
WebTickRate = 1
```

### [Media Settings] (REQUIRED)
- **VLCPath**: VLC location
- **VLCStereoAudio**: Enable/Disable Stereo Audio
- **VLCRunQuiet**: Enable/Disable VLC Console Messages
- **VLCDefaultVolume**: The default volume when the bot starts (default=0.3)
- **VLCAudioDuck**: Enable Audio Ducking (off by default, use !duckaudio to toggle on and off)
- **VLCDuckingVolume**: The default audio ducking volume (How low the volume will drop down when ducking) (default=0.05)
- **VLCDuckingThreshold**: The default threshold before audio is ducked (default=2500.0)
- **VLCDuckingDelay**: The default delay before the audio ducking reacts to user voices (default=1.0)
- **VLCMaxQueueLength**: The default maximum queue length for the audio interface (default=50)
- **YoutubeDLProxyURL**: Optional Proxy URL - If you want to use a proxy server to use the youtube-dl library, fill this out
- **YoutubeDLCookieFile**: Optionally use a cookies.txt file for the youtube-dl library (useful to deal with rate limits).
- **TemporaryMediaDirectory**: Temporary images directory to store youtube thumbnails and other images content. This directory is cleared when the bot exits.
- **PermanentMediaDirectory**: Permanent media directory to store sound board clips, and other media that won't be deleted when the bot exits.

```
VLCPath = vlc
VLCStereoAudio = True
VLCRunQuiet = True
VLCDefaultVolume = 0.3
VLCAudioDuck = False
VLCDuckingVolume: 0.05
VLCDuckingThreshold: 2500.0
VLCDuckingDelay: 1.0
VLCMaxQueueLength = 50
YoutubeDLProxyURL =
YoutubeDLCookieFile =
TemporaryMediaDirectory = TEMP_MEDIA_DIR_PATH
PermanentMediaDirectory = PERM_MEDIA_DIR_PATH
```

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