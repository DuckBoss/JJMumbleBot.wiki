## PAGE UNDER CONSTRUCTION

## Quick Start
1. <b>Generate a .pem certificate and place it in the bot's root directory.</b>
    - A certificate may be generated through the mumble client's certificate wizard, or by using the OpenSSL library like 
      so: 
      ```
      openssl req -x509 -nodes -days 3650 -newkey rsa:2048 -keyout jjmumblebot.pem -out jjmumblebot.pem -subj 
      "/CN=jjmumblebot"
      ```
      (Special thanks to [bamtan](https://github.com/bamtan) for providing the openssl command)
2. <b>Setup your config.ini file</b>
    - TODO
3. <b>Setup your global_aliases.csv file</b>
    - TODO
4. <b>Setup your plugins (optional)</b>
    - Modify the `privileges.csv` file for any plugin if you want to change the default command privileges.
    - Modify the `aliases.csv` file for any plugin if you want to change/add-to the default command aliases.