# BungeeCord Commands
## In-Game
- `/premium`: This command change the Mode to Premium Mode, if you enable this option and don't own a Minecraft Premium Account you will lose all your data or progress.
- `/cracked`: This command change the Mode to Cracked Mode, if you enable this option and you had a Premium Mode before, you will lose all your data or progress.
# Plugin Commands
## Console
- `sauth setAdmin <Username>`: This enable the admin access to a certain user.
- `sauth remAdmin <Username>`: This disable the admin access to a certain user.
- `sauth force-login <Username>`: This makes the user to appear as logged-in instead of using their password to a certain user.
- `sauth unregister <Username>`: This sent a Remove request to delete a user from the DataBase. (User must be offline).
- `sauth register <Username>`: This create a new user in the DataBase, after that the created user will be asked to create a new password. (The name must be exacltly the same as the new user)
- `sauth info`: Get some useful information about your server and the plugin
## In-Game
- `/sauth`: This will open the Administrative GUI and will work only for users with Admin Access. To get the access see the Console Command `sauth setAdmin <UserName>`
# Auth Commands
## In-Game
- `/auth`: This will open the Auth GUI, this will only work if the user is in auth and if the User Auth method and the Plugin Auth Method is `GUI`
- `/register`: This is the classic register command, only available if the user is registering and the plugin auth method is `COMMANDS`
- `/login`: This is the classic login command, only available if the user is logging in and the user auth method is commands