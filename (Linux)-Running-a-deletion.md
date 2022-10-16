Here's how to run a deletion on Linux:

- [Download the latest release](https://github.com/cedws/discord-delete/releases) for Linux
- In a terminal, run:
    - `./discord-delete-linux`

    If that doesn't work, make sure you are signed into Discord and the client is not running.

    Otherwise, you may need to instead [find your authentication token](https://github.com/cedws/discord-delete/wiki/Finding-your-authentication-token) and run these commands:

    - `DISCORD_TOKEN=[YOUR TOKEN HERE] ./discord-delete-linux`

Remember, you can pass `-v` to enable verbose output to get a better idea of what's going on.

If you don't want messages to be deleted, pass `-d` to run in dry run mode.