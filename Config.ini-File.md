### Setting up your Config.ini File
1) Copy the config_template.ini file from your JJMumbleBot/cfg/templates/ directory to your JJMumbleBot/cfg folder.
2) Follow the instructions in the config below to setup your own config.ini file.
<b>Note: Don't use quotations in any text elements in the config.ini file</b>

```
[Connection Settings]
; Enter your server ip here, don't use quotations. (example - 127.0.0.1)
ServerIP = SERVER_IP
; Enter your bot username here, If the bot is registered with a certificate, the name must match the name in the certificate.(example - JJMumbleBot)
UserID = USERNAME
; Enter the server password here to authenticate the bot. (example - MyServerPassword123)
ServerPassword = PASSWORD
; Enter the server port number here so the bot can connect to the server. (example - 68734)
ServerPort = PORT_NUMBER
; Enter the file path to your certificate. If your server doesn't require a certificate, leave this blank. (example - /my/path/to/cert.pem)
UserCertification = CERT_FILE_PATH
; Specify the default channel the bot should join when it connects to the server. (example - Root)
DefaultChannel = DEFAULT_CHANNEL_NAME
; Enter the bot owner's display name here. The bot must have at least 1 super user to be able to control all bot commands.
DefaultSuperUser = DEFAULT_SUPER_USER_NAME
; Enter true if you want the bot to automatically self-register to the server, or false to not auto-register.
SelfRegister = true

[Media Directories]
; Temporary images directory to store youtube thumbnails and other images content. This directory is cleared when the bot exits
TemporaryImageDirectory = TEMP_IMG_DIR_PATH
; Permanent media directory to store sound board clips, and other media that won't be deleted when the bot exits
PermanentMediaDirectory = PERM_MEDIA_DIR_PATH

[Logging]
; Enable Logging Flag
EnableLogging = true
; Maximum Log Limit
MaxLogs = 20
; Path to the logs directory. All bot logs will be stored in this directory.
LogDirectory = LOGS_DIR_PATH

[Plugin Settings]
; Disables plugins that are included in this list for regular operation.
DisabledPlugins = []
; Plugins to use during safe mode operation.
SafeModePlugins = ["core_commands", "bot_commands"]
; Root channels in which the creation of temporary channels are allowed.
AllowedRootChannelsForTempChannels = ["Default"]

[Main Settings]
; Enable or disable stereo sound output
UseStereoOutput = True
; The execution tick rate of commands in the command queue [Must be an integer/float]
CommandTickRate = 0.1
; Maximum commands in a multi-command input (this includes multi-commands in aliases) [Must be an integer]
MultiCommandLimit = 100
; Maximum commands per queue (this includes commands in aliases) [Must be an integer]
CommandQueueLimit = 500
; The command token to identify commands in the chat [Must be a single character]
CommandToken = !
; The number of commands to store in the command history tracker [Must be an integer]
CommandHistoryLimit = 25

[PGUI Settings]
; Limitations: https://doc.qt.io/qt-5/richtext-html-subset.html
; Default Canvas BG Color (https://doc.qt.io/qt-5/qcolor.html#setNamedColor)
CanvasBGColor = black
; Default Canvas Alignment
CanvasAlignment = center
; Default Canvas Border
CanvasBorder = 0
; Default Canvas Text Color
CanvasTextColor = white
; Default Header Text Color
HeaderTextColor = red
; Default Index Text Color
IndexTextColor = cyan

; DONT EDIT THIS SECTION:
[Bot Information]
AboutText = <br> A plugin-based All-In-One mumble bot solution in python 3.7+ with extensive features and support for custom plugins.<br><a href="https://github.com/DuckBoss/JJMumbleBot">https://github.com/DuckBoss/JJMumbleBot</a><br>

```