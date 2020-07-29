### Server Configuration
- Please make sure your murmur server supports sending text messages of over 90000 characters. (Configurable in your murmur.ini file)
    - Although the actual character usage won't be that high, it's better to leave some buffer room for plugins.

### Web Interface
- The web interface (if enabled in your `config.ini` file) must have the bot itself as a high-privileged user in the user privileges.
- To add the bot to the user privileges, use the !addprivileges command: `!addprivileges MyBotName 5` (This sets the bot at an equal privilege level as the owner)
- If the bot is already in the user privileges, use the !setprivileges command: `!setprivileges MyBotName 5` (This sets the bot at an equal privilege level as the owner)

### Already configured the bot? Here's how to start it
- Use the `-ip` launch parameter to specify the server ip.
- Use the `-port` launch parameter to specify the server port.
- Optionally, use the `-password` launch parameter to specify the server password (if it has one).
- <a href="https://github.com/DuckBoss/JJMumbleBot/wiki/Command-Line-Arguments">Full command line arguments list</a>
```
python JJMumbleBot/ -ip <serverip> -port <serverport>
```


## Quick Start - 5 Steps
0. <b>Install the required dependencies and python version.</b>
    - Download and install python 3.7+
        - Linux: Depends on the distribution.
        - Mac OSX: <a href="https://www.python.org/downloads/mac-osx/">Mac OSX Python Downloads</a>
        - Windows: <a href="https://www.python.org/downloads/windows/">Windows Python Downloads</a>
    - Install project dependencies
        - `pip install -r requirements.txt`
        - <b>Note: You must have libopus installed and installation varies by operating system.</b>
1. <b>Generate a .pem certificate and place it in the bot's root directory.</b>
    - You can skip this step if your server won't be using a certificate.
    - A .p12 certificate may be generated through the mumble client's certificate wizard and converted to .pem:
      ``` 
      openssl pkcs12 -in jjmumblebot.p12 -out jjmumblebot.pem -clcerts -nokeys for the cert file and
      ```
    - Alternatively, a certificate can be generated using OpenSSL:
      ```
      openssl req -x509 -nodes -days 3650 -newkey rsa:2048 -keyout jjmumblebot.pem -out jjmumblebot.pem -subj 
      "/CN=jjmumblebot"
      ```
      (Special thanks to [bamtan](https://github.com/bamtan) for providing the openssl command)
2. <b>Setup your config.ini file</b>
    - Quick rundown: 
        - Copy the `config_template.ini` file from the `JJMumbleBot/cfg/templates/` directory to the `JJMumbleBot/cfg/` directory and rename it to `config.ini`
        - Fill in the placeholder fields in the config file under each section.
    - Detailed explanation:
        - <a href="https://github.com/DuckBoss/JJMumbleBot/wiki/Config.ini-File">Config.ini Setup Page</a>
    - Optional setup using web interface:
        - <b>For Release Versions:</b><br><a href="https://duckboss.github.io/JJMumbleBot/pages/qsu.html">Quick Setup Utility - Web Interface For Config.ini File</a>
        - <b>For Master/Development Versions:</b><br><a href="https://duckboss.github.io/JJMumbleBot/pages/qsu_master.html">Quick Setup Utility - Web Interface For Config.ini File (MASTER BRANCH)</a>
3. <b>Setup your global_aliases.csv file</b>
    - Copy the `aliases_template.csv` file from the `JJMumbleBot/cfg/templates/` directory into the `JJMumbleBot/cfg/` directory and rename it to `global_aliases.csv`
    - Edit the file and add/remove alias commands as much as you like. <b>(OPTIONAL)</b>
    - If you are a new user, I suggest leaving the file as is, after copying it to the `JJMumbleBot/cfg/` directory.
4. <b>Setup your plugins (OPTIONAL)</b>
    - Copy your third-party plugins into the `JJMumbleBot/plugins/extensions/` directory.
    - Modify the `privileges.csv` file for any plugin if you want to change the default command privileges.
    - Modify the `aliases.csv` file for any plugin if you want to change/add-to the default command aliases.