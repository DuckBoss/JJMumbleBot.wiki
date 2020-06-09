<h2>User Privileges System</h2>
<p>
<b>Privileges are a way to limit a users usage/access of the bot.</b> <br>
Some commands in JJMumbleBot are restricted to only administrators of the bot so that regular users may not abuse them.
These commands include blacklisting, whitelisting, quitting the bot, etc.
<br>
</p>
<hr>
<h3>Setting User Privileges</h3>
<p>
To modify the user privileges of a user in your mumble server, follow these steps:
<h4> Manual Method: </h4>
<ol>
<li>Access the <i>jjmumblebot.db</i> database file located under the cfg directory using a sqlite browsing software.</li>
<li>Add the names of mumble users that you want if they don't already exist to the <i>users</i> table. Set their permission levels to whatever level number you wish in the <i>permissions</i> table. Make sure that the permission level you choose is a valid permission level from the <i>permission_levels</i> table.</li>
<br>The default available user privilege levels are: 
<ul>
<li>BLACKLIST - level 0</li>
<li>DEFAULT - level 1</li>
<li>ELEVATED - level 2</li>
<li>MODERATOR - level 3</li>
<li>ADMINISTRATOR - level 4</li>
<li>SUPER USER- level 5</li>
</ul>
</li>
<li>Save the file and start the bot.</li>
</ol>
<h4> Normal/Command Method: </h4>
<ol>
<li>As an administrator or super user, if the user doesn't already exist in the database, <br>
use the command: <b>[!addprivileges 'username' 'level_number']</b> to add the user to the database with the given privilege level.
<li>As an administrator or super user, <br>
use the command: <b>[!setprivileges 'username' 'level_number']</b> to set an individual user's privilege level. By default, any new users detected by the bot are set to default privilege levels.
</ol>
<b>NOTE: Only super users can modify the user privileges of an administrator through the command method. Administrators cannot modify another administrator's user privileges.<br>
Users may also not modify their own user privileges (so an admin can't change his user privilege level to owner).</b>
<hr>
<h3>Checking User Privileges At Runtime</h3>
There is a command available for checking the user privileges of all the registered users in the database at runtime.<br>
Use <b>[!privileges]</b> as an administrator or super user to view the entire list of users and their privilege levels.<br>
This is particularly useful when you need to quickly check a user's privilege level after modifying it recently.
<hr>
</p>
<h2>Adding Users To The Blacklist</h2>
<p>
There are commands that are used in plugins which you may not want all users to be able to access. For this purpose, administrators and owners are able to use the <b>[!blacklist 'username' 'reason']</b> command to blacklist users from using certain commands.<br>
To add a user to the blacklist, follow these steps:
<h4>Manual Method:</h4>
<ol>
<li>Access the <i>jjmumblebot.db</i> database file located under the cfg directory using a sqlite browsing software.</li>
<li>Add the names of mumble users that you want if they don't already exist to the <i>users</i> table. Set their permission levels to <i>0</i> in the <i>permissions</i> table. 
<li>Save the file and start the bot.</li>
</ol>
<h4>Normal/Command Method:</h4>
<ol>
<li>Use the <b>[!blacklist 'username' 'reason']</b> command to blacklist specific users from using non-blacklist only commands. You can optionally provide a reason to the blacklist so that the user can know why he/she was blacklisted.</li>
for example: <b>!blacklist baduser123</b><br>
This command is equivalent to <b>[!setprivileges 'username' 0]</b><br>
for example, blacklisting with a reason: <b>!blacklist baduser123 because you are bad!</b><br>
</ol>
</p>
<h2> Removing Users From The Blacklist [A.K.A Whitelisting]</h2>
If for whatever reason you want to remove a user from the blacklist, either modify the <i>jjmumblebot.db</i> database file manually and change their level to anything but 0. Or use the command <b>[!whitelist 'username']</b>.<br>
for example: <b>!whitelist notsobaduser123</b><br>
This command is equivalent to <b>[!setprivileges 'username' 1]</b>
</p>