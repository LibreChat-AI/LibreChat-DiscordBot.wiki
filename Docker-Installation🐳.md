## Install Docker
1. On Windows, download Docker Desktop from [here](https://desktop.docker.com/win/main/amd64/Docker%20Desktop%20Installer.exe?utm_location=module). On Linux, type `sudo apt install docker.io && apt install docker-compose`.

***

## Setup variables

2. Visit [this link](https://discord.com/developers/applications) and create an application. Go to the Bot section, scroll down until you find "Privileged Gateway Intents," and enable PRESENCE INTENT, SERVER MEMBERS INTENT, and MESSAGE CONTENT INTENT.
3. Reset the token and save it in a secure location.
4. Open Discord, go to Settings, then to Advanced, and enable developer mode. Go back to the Discord homepage, find your username in the bottom-right corner, left-click on it, and copy the User ID.

***

## Run Docker!

5. Run the following command in the terminal: `docker run -d -e TOKEN="your-token" -e USER_ID="your-user-id" berry13/librechat-discordbot`
