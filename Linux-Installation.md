Before proceeding with the installation, make sure you have the following requirements:

- Python 3.7 or higher installed
- Docker and Docker Compose installed on your server

Follow these steps to install and set up the bot:

1. Install git [here](https://git-scm.com/download)

2. Clone the repository with `git clone http://github.com/Berry-13/LibreChat-DiscordBot.git`

3. Visit [this link](https://discord.com/developers/applications) and create an application. Navigate to the Bot section, scroll down until you find 
"Privileged Gateway Intents," and enable PRESENCE INTENT, SERVER MEMBERS INTENT, and MESSAGE CONTENT INTENT.

4. Reset the token and copy it to a safe place.

5. Open Discord, go to `Settings`, then to `Advanced`, and enable developer mode. Go back to the Discord homepage, locate your username in the bottom-right corner, left-click, and copy the User ID.

6. In the `bot_config.py` file, replace the following variables with the obtained values:

   ```python
   TOKEN = 'your-discord-bot-token'
   USER_ID = 'your-discord-user-id'
   WORKING_DIR = "your-LibreChat-dir" 
   ```

7. Save the file by pressing `Ctrl+X`, then `Y`, and finally `Enter`.

8. Install discord.py by running the command `pip install discord.py`. If you encounter issues with pip, try installing it using `apt install python3-pip` and then run `pip install discord.py`.

9. Run the bot by executing `python3 bot.py` in the terminal.

