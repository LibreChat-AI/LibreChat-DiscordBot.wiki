Before proceeding with the installation, ensure that you have the following requirements:

- Python 3.7 or higher installed

## Follow these steps to install and set up the bot:

1. Install git [here](https://git-scm.com/download)
2. Clone the repository with `git clone http://github.com/Berry-13/LibreChat-DiscordBot.git`
3. Visit [this link](https://discord.com/developers/applications) and create an application. Navigate to the Bot section, scroll down until you find "Privileged Gateway Intents," and enable PRESENCE INTENT, SERVER MEMBERS INTENT, and MESSAGE CONTENT INTENT.

4. Reset the token and copy it to a safe place.

5. In the `bot_config.py` file, replace the following variables with the obtained values:

   ```python
   TOKEN = 'your-discord-bot-token'
   ```

6. Save the file by pressing Ctrl+S.

7. Install all dependencies with `pip install -r requirements.txt` in the command prompt.

8. Run the bot by opening the command prompt, navigating to the folder containing `bot.py`, and executing the following command: `python bot.py`