A partial deletion will find and delete as many of your messages as possible. However, messages sent in servers which you're no longer participating in won't be found. If you want these messages to be deleted too, you must run a [full deletion](https://github.com/c-edw/discord-delete/wiki/Running-a-full-deletion).

Here's how to run a partial deletion:
- Clone this project
- Install the dependencies with `pip install -r requirements.txt`
- [Find your authentication token](https://github.com/c-edw/discord-delete/wiki/Finding-your-authentication-token)
- Then,
    - On Windows (in PowerShell), run:
        - `$env:DISCORD_TOKEN="[YOUR TOKEN]"`
        - `python ./discord_delete.py partial`
    - On Linux, run:
        - `DISCORD_TOKEN=[YOUR TOKEN] ./discord_delete.py partial`
- Wait for the deletion to complete

If any errors are raised, open an issue. The script is designed to gracefully handle unexpected conditions and shouldn't exit unless something has gone wrong.

Remember, you can pass `-v` to enable verbose output to get a better idea of what's going on.