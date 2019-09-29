Here's how to run a partial deletion:
- Download the latest [release](https://github.com/adversarialtools/discord-delete/releases)
- [Find your authentication token](https://github.com/adversarialtools/discord-delete/wiki/Finding-your-authentication-token)
- Then,
    - On Windows (in PowerShell), run:
        - `$env:DISCORD_TOKEN="[YOUR TOKEN]"`
        - `./discord-delete-windows partial`
    - On Linux, run:
        - `DISCORD_TOKEN=[YOUR TOKEN] ./discord-delete-linux partial`
    - On macOS, run:
        - `DISCORD_TOKEN=[YOUR TOKEN] ./discord-delete-darwin partial`
- Wait for the deletion to complete

If any errors are raised, open an issue. The script is designed to gracefully handle unexpected conditions and shouldn't exit unless something has gone wrong.

Remember, you can pass `-v` to enable verbose output to get a better idea of what's going on.