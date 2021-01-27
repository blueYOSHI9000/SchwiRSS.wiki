**Note: This is only temporary. An easier way will be added in the future through discord commands.**

First of all, here's an example of what database.json could look like:
```json
{
    "general": {
        "lastChecked": 1598612570866.0,
        "RPCCommands": [],
        "lastRPCUsed": false,
        "RPCStartedAt": 1598612570866.0
    },
    "RPC": [
        {
            "name": "RetroAchievements",
            "aliases": [
                "ra"
            ],
            "client_name": "RetroAchievements",
            "RetroAchievements": true,
            "perGameOptions": {
                "559": {
                    "gameName": "Minish Cap",
                    "replaceRegex": "^.{0,13}"
                }
            }
        },
        {
            "name": "test",
            "aliases": [],
            "client_name": "Schwi-RPC",
            "RetroAchievements": false,
            "richPresence": {
                "state": "Just a test",
                "details": "test"
            }
        }
    ],
    "feeds": {
    }
}
```
And here's token.json (actual tokens being replaced obviously):
```json
{
	"token": "<token>",
	"_message": "Only the above token is needed to get the bot running!",
	"RPCClientIDs": {
		"RetroAchievements": "<id 1>",
		"Schwi-RPC": "<id 2>"
	},
	"retroachievements": {
		"username": "blueYOSHI",
		"APIkey": "<API key>"
	}
}
```

It's probably easier to just copy and use these. I'll just explain what each of these properties do so you can edit them to your liking.  
First, the important part for Rich Presence is only inside the "RPC" part (line 9-32) and that part is split into two seperate entries (first being the "RetroAchievements" part from line 9-22, second being the "test" part from line 23-32). Only one entry is needed but you might want multiple ones.  
Each entry represents a seperate rich presence profile. There can be infinite amounts of entries, all of them can be selected at any point to display something different.

Now, here's what all of these properties mean:  
- "name": The name of the entry
- "aliases": Aliases, these and "name" are used to open them (`schwi.startrpc test` would start the 2nd entry, `schwi.startrpc ra` would start the 1st)
    - Multiple aliases can be used like this: `['ra', 'retro', 'cheevos']` (they don't have to be on multiple lines but can be)
- "client_name": This is used to get the token which is saved in token.json. The second entry has "Schwi-RPC", you can see the same name in token.json above (on line 6), this means the token "<id 2>" will be used.
    - More on this below
- "RetroAchievements": If this is set to `true` (this should **NOT** be surrounded by `"`!) it displays the rich presence from RetroAchievements. If set to `false` (again, *no* `"`) you can use a custom rich presence.
- "richPresence": This is only used if "RetroAchievements" is set to `false`. This contains info about what should be displayed. [Uses the exact attributes pypresence itself uses.](https://qwertyquerty.github.io/pypresence/html/doc/presence.html#update)
- "perGameOptions": Completely optional, only used if "RetroAchievements" is set to `true`. Contains entries with the Game ID used on RetroAchievements ("559" above would correspond to [Minish Cap](https://retroachievements.org/game/559) (Game ID can be found in the URL)).
    - "gameName": Overwrites the normal game name (which would be "Legend of Zelda, The: The Minish Cap"), if this is not used it will simply use the normal name on RetroAchievements ("Legend of Zelda, The: The Minish Cap")
    - "replaceRegex": Optional. A Regex string that will be removed from the rich presence (this would turn "Name: Yoshi, 3 Heart Containers, 0 Figurines, 0 Fusions" into simply "3 Heart Containers, 0 Figurines, 0 Fusions")
    - "useRegex": Optional. Not present in the example. A Regex string that is used (instead of removed), would turn the previous example into "Name: Yoshi, "

## Tokens
The token system is a bit complicated. The token is saved under a name (above in token.json they're saved as "RetroAchievements" and "Schwi-RPC", both have a different ID) and they're accessed with that name from database.json. Above in database.json the "Schwi-RPC" token is accessed on line 26.  

**Why do it this way??**
It's done this way so database.json has no important information in it so it could be shared without someone getting access to your Discord application (which would be possible through the tokens). This way all tokens are inside token.json and that's the only file that has them.

### Where do I get these tokens?
- Go to https://discord.com/developers/applications
- Click on "New application" and give it a name
- Copy the "Client ID"
- Enter this in token.json under the correct name

### Where do I get the RetroAchievements API key?
- Go to https://retroachievements.org/controlpanel.php
- Copy the "Web API Key"
- Paste it in token.json alongside your username (username is case-sensitive)

# I don't understand anything
One possible solution to this is wait until I finally make it user-friendly (one day, hopefully...). Another is to just contact me, I don't mind helping out at all!  
- Discord: blueYOSHI#1333
- [Open a Github Discussion thread](https://github.com/blueYOSHI9000/SchwiRSS/discussions/new)
- Twitter: [@yoshisrc](https://twitter.com/yoshisrc)