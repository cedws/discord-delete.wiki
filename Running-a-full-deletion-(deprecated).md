**Full deletion is not capable of deleting messages from channels you've already left due to restrictions in the Discord API. This mode will be deprecated soon.**

Here's how to run a full deletion:
- Install Python 3
- Download the latest [release](https://github.com/c-edw/discord-delete/releases)
- Install the dependencies with `pip install -r requirements.txt`
- Navigate to `Privacy & Safety` in your Discord settings
- Scroll down to `Request all of my Data` and make a request

Wait up to 30 days to be emailed a data archive. If you want to ensure all messages are deleted then you must stop using your account after making this request.

- Once you receive an email, download the archive
- [Find your authentication token](https://github.com/c-edw/discord-delete/wiki/Finding-your-authentication-token)
- Then,
    - On Windows (in PowerShell), run:
        - `$env:DISCORD_TOKEN="[YOUR TOKEN]"`
        - `python ./discord_delete.py full -p [PATH TO ARCHIVE]`
    - On Linux, run:
        - `DISCORD_TOKEN=[YOUR TOKEN] ./discord_delete.py full -p [PATH TO ARCHIVE]`
- Wait for the deletion to complete

If any errors are raised, open an issue. The script is designed to gracefully handle unexpected conditions and shouldn't exit unless something has gone wrong.

Remember, you can pass `-v` to enable verbose output to get a better idea of what's going on.