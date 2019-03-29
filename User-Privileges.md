<p>
<h3>
<i>The current user privilege system is in the process of being reworked. This information is subject to change!</i>
</h3>
<hr>
</p>

<h2>User Privilege System</h2>
<p>
<b>Privileges are a way to limit a users usage of the bot.</b> <br>
Some commands in JJMumbleBot are restricted to only administrators of the bot so that regular users may not abuse them.
These commands include blacklisting, whitelisting, quitting the bot, etc.
<br>
</p>
<h3>Setting User Privileges</h3>
<p>
To modify the user privileges of a user in your mumble server, follow these steps:
<b> Manual Method: </b>
<ol>
<li>Access the <i>privileges.csv</i> file located under the privileges directory.</li>
<li>Add the names of mumble users that you want if they don't already exist and set their levels to whatever role you wish.<br>The available user privilege levels are: 
<ul>
<li>BLACKLIST - level 0</li>
<li>DEFAULT - level 1</li>
<li>ELEVATED - level 2</li>
<li>MODERATOR - level 3</li>
<li>ADMINISTRATOR - level 4</li>
<li>OWNER - level 5</li>
</ul>
</li>
<li>Save the file and start the bot.</li>
</ol>
<b> Command Method: </b>
<ol>
<li>As an administrator or owner, use the command: [!setprivileges 'username' 'level'] to set an individual user's privilege level. By default, any new users detected by the bot are set to default privilege levels.
</ol>
<b>NOTE: Only owners can modify the user privileges of an administrator through the command method. Administrators cannot modify another administrator's user privileges.</b>

</p>
<h2>Blacklist</h2>
<p>
<b>There are commands that are used in plugins which you may not want all users to be able to access. For this purpose, a blacklist file is available to limit specific users from using certain commands.<br>
To add a user to the blacklist, follow these steps:</b>
<h4>Manual Method:</h4>
<ol>
<li>Access the <i>blacklist.txt</i> file located under the privileges directory.</li>
<li>Add the names of mumble users that you want to blacklist separated by a commas</li>
<li>Save the file and start the bot.</li>
</ol>
<h4>Normal/Command Method:</h4>
<ol>
<li>Use the <b>!blacklist</b> command to blacklist specific users from using non-blacklist only commands.</li>
for example: <b>!blacklist baduser123</b>
</ol>
</p>
<h2> Removing Users From A Blacklist </h2>
If for whatever reason you want to remove a user from the blacklist, either modify the blacklist.txt file manually or use the command <b!whitelist</b>.<br>
for example: <b>!whitelist notsobaduser123</b>
</p>