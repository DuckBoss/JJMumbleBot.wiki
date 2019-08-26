### How do I run/start the bot?
 - <a href="https://github.com/DuckBoss/JJMumbleBot/wiki/Quick-Start">Quick Start Guide</a>

### There is a runtime error, what do I do?
- Try downloading the latest release (even if you have the same version) because I update the bot frequently and fix bugs regularly.
- Make sure the dependencies are up to date according to the requirements.txt file in the master branch.
- Make sure you're running the latest python 3 version.
- If the previous suggestions doesn't solve your problem, please post an issue here: <a href="https://github.com/DuckBoss/JJMumbleBot/issues">Issue Reports</a>

### The youtube plugin keeps giving me errors about extracting information
- Update the youtube_dl dependency to the newest available release.
- Youtube frequently changes their meta information which means that youtube_dl has to update to account for these changes. They usually update within a day or two.

### The youtube plugin doesn't show errors, but won't play some videos
- This is most likely because the VLC youtube parser needs to be updated.
- The latest parser can be found here:
https://github.com/videolan/vlc/blob/master/share/lua/playlist/youtube.lua

### My bot can't make channels, what's wrong?
 - If the !make command isn't working, make sure that the bot has higher user privileges in your murmur server by registering the bot.

### My bot has a SSL: TLS Protocol error!
 - From past issues, it seems that this is caused by outdated .pem certificates.

### The server doesn't require a password, what do I do?
 - Leave the server password field in the config.ini blank.

### I want to rename the bot to customize it for my server, how do I do that?
 - In the config.ini, change the name of your UserID field but make sure the certificate you use is registered with the name or it won't be able to authenticate.

### The bot can't authenticate during start up.
 - This can be caused by an outdated certificate.
 - This can be caused by a bot name that doesn't match the certificate's registered name.

### How do I generate a certificate?
 - Luckily, this is a generic mumble certificate. You can find instruction on how to do that here: <br>
<a href="https://www.mumble.com/support/mumble-creating-a-certificate.php">Mumble Certification Creation Tutorial</a>

### What is this bot's compatibility?
- This bot is compatible with Linux and Windows (and possibly Mac OS, but it is untested.)