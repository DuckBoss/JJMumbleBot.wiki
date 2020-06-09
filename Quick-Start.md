## PAGE UNDER CONSTRUCTION

## Quick Start
1. Generate a .pem certificate and place it in the bot's root directory.
    - A certificate may be generated through the mumble client's certificate wizard, or by using the OpenSSL library like 
      so: 
      ```
      openssl req -x509 -nodes -days 3650 -newkey rsa:2048 -keyout jjmumblebot.pem -out jjmumblebot.pem -subj 
      "/CN=jjmumblebot"
      ```
      (Special thanks to [bamtan](https://github.com/bamtan) for providing the openssl command)