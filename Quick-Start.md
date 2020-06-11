## PAGE UNDER CONSTRUCTION

## Quick Start - 3 Step Process (Assuming you've downloaded the dependencies/requirements)
1. <b>Generate a .pem certificate and place it in the bot's root directory.</b>
    - A certificate may be generated through the mumble client's certificate wizard, or by using the OpenSSL library like 
      so: 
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
3. <b>Setup your global_aliases.csv file</b>
    - Copy the `aliases_template.csv` file from the `JJMumbleBot/cfg/templates/` directory into the `JJMumbleBot/cfg/` directory and rename it to `global_aliases.csv`
    - Edit the file and add/remove alias commands as much as you like. <b>(OPTIONAL)</b>
    - If you are a new user, I suggest leaving the file as is, after copying it to the `JJMumbleBot/cfg/` directory.
4. <b>Setup your plugins (OPTIONAL)</b>
    - Modify the `privileges.csv` file for any plugin if you want to change the default command privileges.
    - Modify the `aliases.csv` file for any plugin if you want to change/add-to the default command aliases.