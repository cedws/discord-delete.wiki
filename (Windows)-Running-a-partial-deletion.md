Here's how to run a partial deletion on Windows:

- [Download the latest release](https://github.com/adversarialtools/discord-delete/releases) for Windows
- Open a new PowerShell window
- In PowerShell, run:
    - `./discord-delete-windows.exe partial`

    If that doesn't work, make sure you are signed into the Discord Client. The tool will not be able to automatically fetch your authentication token if you are not signed in.

    As a last resort, you may need to instead [find your authentication token](https://github.com/adversarialtools/discord-delete/wiki/Finding-your-authentication-token) and run these commands in PowerShell:

    - `$env:DISCORD_TOKEN="[YOUR TOKEN HERE]"`
    - `./discord-delete-windows.exe partial`

Remember, you can pass `-v` to enable verbose output to get a better idea of what's going on.

If you don't want messages to be deleted, pass `-d` to run in dry run mode.