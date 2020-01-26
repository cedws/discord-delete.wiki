Here's how to run a partial deletion:
- Download the latest [release](https://github.com/adversarialtools/discord-delete/releases) for your operating system
- Then,
    - On Windows (in PowerShell), run:
        - `./discord-delete-windows.exe partial`

        If that doesn't work, ensure you are logged into the Discord client otherwise the tool will not be able to automatically fetch your authentication token.

        As a last resort, you may need to instead [find your authentication token](https://github.com/adversarialtools/discord-delete/wiki/Finding-your-authentication-token) and do the following:
        - `$env:DISCORD_TOKEN="[YOUR TOKEN HERE]"`
        - `./discord-delete-windows.exe partial`
    - On Linux:
        - [Find your authentication token](https://github.com/adversarialtools/discord-delete/wiki/Finding-your-authentication-token)
        - `DISCORD_TOKEN=[YOUR TOKEN HERE] ./discord-delete-linux partial`
    - On macOS:
        - [Find your authentication token](https://github.com/adversarialtools/discord-delete/wiki/Finding-your-authentication-token)
        - `DISCORD_TOKEN=[YOUR TOKEN HERE] ./discord-delete-darwin partial`
- Wait for the deletion to complete

If any errors are raised, open an issue. The script is designed to gracefully handle unexpected conditions and shouldn't exit unless something has gone wrong.

Remember, you can pass `-v` to enable verbose output to get a better idea of what's going on.