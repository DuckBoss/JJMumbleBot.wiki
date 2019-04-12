## Logging Events

<b> 
If you want to add custom logging to existing plugins, or custom plugins then follow the instructions below.
<br>
Logging can make it easier to debug code, keep track of bot events in the server, etc.
</b>
<br>


### Logging Steps: 
<ol>
<li>Open the python script you wish to add logging to.</li>
<li>Add this line to the top of the file: 'from helpers.global_access import GlobalMods'</li>
    - Importing the GlobalMods file will allow you to use the logger that is used for the entire bot.
<li>There are various logging levels (<b>info, warning, critical</b>) in which each level indicates the severity of the event. In most cases the info level is used to log general bot events. <br>
To log an event you can type: 'GlobalMods.logger.loglevel("I logged an event!")</li>
    <b>Example Usage:<br>
    - GlobalMods.logger.info("I logged an info event!")<br>
    - GlobalMods.logger.warning("I logged a warning event!")<br>
    - GlobalMods.logger.critical("I logged a critical issue!")<br></b>
</ol>

<br>
By default, logs are time rotated every day at midnight.<br>
The bot will store a maximum of 30 logs (30 days worth) before recycling the oldest logs.<br>

### Example Saved Log:
![image](https://user-images.githubusercontent.com/20238115/56070599-a0ed7d00-5d56-11e9-8076-21fa32467461.png)