Here's how to run a deletion on Windows:

- [Download the latest release](https://github.com/cedws/discord-delete/releases) for Windows
- Open a new PowerShell window
- In PowerShell, run:
    - `./discord-delete-windows.exe`

    If that doesn't work, make sure you are signed into Discord and the client is not running.

    Otherwise, you may need to instead [find your authentication token](https://github.com/cedws/discord-delete/wiki/Finding-your-authentication-token) and run these commands:

    - `$env:DISCORD_TOKEN="[YOUR TOKEN HERE]"`
    - `./discord-delete-windows.exe`

Remember, you can pass `-v` to enable verbose output to get a better idea of what's going on.

If you don't want messages to be deleted, pass `-d` to run in dry run mode.