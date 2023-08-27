Before proceeding with the installation, make sure you have the following requirements:

- Python 3.7 or higher installed

Follow these steps to install and set up the bot:

1. Install git [here](https://git-scm.com/download)

2. Clone the repository with `git clone http://github.com/Berry-13/LibreChat-DiscordBot.git`

3. Visit [this link](https://discord.com/developers/applications) and create an application. Navigate to the Bot section, scroll down until you find 
"Privileged Gateway Intents," and enable PRESENCE INTENT, SERVER MEMBERS INTENT, and MESSAGE CONTENT INTENT.

4. Reset the token and copy it to a safe place.

5. In the `bot_config.py` file, replace the following variable with the obtained values:

   ```python
   TOKEN = 'your-discord-bot-token'
   ```

6. Save the file by pressing `Ctrl+X`, then `Y`, and finally `Enter`.

7. Install all dependencies with `pip install -r requirements.txt` in the command prompt.

8. Run the bot by executing `python3 bot.py` in the terminal.

## Use PM2 to keep the bot always active

1. Install PM2 with `npm install pm2 -g`

2. Start bot.py using `pm2 start bot.py --interpreter python`

At this point, PM2 will handle your bot.py script. PM2's feature includes automatic restart on crashes, which will keep your Python bot running a lot easier.

**Note**: For Python3, you may need to specify python3 instead of python in the command.