## Logging Events

<b> 
If you want to add custom logging to existing plugins, or custom plugins then follow the instructions below.
<br>
Logging can make it easier to debug code, keep track of bot events in the server, etc.
</b>
<br>
<b> You can optionally disable logging in your config.ini file </b>

### Logging Features
- There are various logging levels (<b>INFO, WARNING, CRITICAL</b>) in which each level indicates the severity of the event. In most cases the INFO level is used to log general bot events.
- The logging system also supports specifying the origin of the log event. The logging origin definitions are as follows:
    - L_GENERAL = "General"<br>
    - L_USER_PRIV = "UserPrivileges"<br>
    - L_DATABASE = "Database"<br>
    - L_COMMAND = "Command"<br>
    - L_STARTUP = "StartUp"<br>
    - L_SHUTDOWN = "ShutDown"<br>
    - L_ALIASES = "Aliases"<br>
    - L_LOGGING = "Logging"<br>
    - L_DEPENDENCIES = "Dependencies"

### Logging Steps
<ol>
<li>Open the python script you wish to add logging to.</li>
<li>Add this line to the top of the file: 'from JJMumbleBot.lib.utils.logging_utils import log'
    - Importing the logging_utils file will allow you to use the logger that is used for the entire bot.</li>
<li>To log an event you can use: 'log(log_level, log_message, origin=log_origin)'
    <b>Example Usage:<br>
    
    log(INFO, "I logged an info event!", origin=L_GENERAL)<br>
    output:
    [JJMumbleBot(3.0.4).General]: I logged an info event!
     
    log(WARNING, "I logged a warning event!", origin=L_LOGGING)<br>
    output: 
    [JJMumbleBot(3.0.4).Logging]: I logged a warning event!

    log(CRITICAL, "I logged a critical issue!", origin=L_ALIASES)<br></b>
    output: 
    [JJMumbleBot(3.0.4).Aliases]: I logged a critical event!
</li>
</ol>

<br>
By default, logs are time rotated every day at midnight.<br>
The bot will store a maximum of 20 logs (20 days worth) before recycling the oldest logs.<br>

### Example Saved Log:
![image](https://user-images.githubusercontent.com/20238115/84191244-358c6180-aa66-11ea-9589-abb527ee4c80.png)