## Features
- Mirrors Steam's Rich Presence to Discord

## Previews
![A](https://i.imgur.com/6gUOcfO.png)![B](https://i.imgur.com/IWfN7Ta.png)

## Additional information
- Due to how steam handles their profile updating, it can take up to 10 minutes to update the presence, there is now way for me to change it right now.
- Requires config.json, you have to put your [steamID3](https://www.steamidfinder.com/lookup/) in the "Details" textfield in the config.json file.

## Example on how to use the steamID3

- Go to [https://www.steamidfinder.com/lookup/](https://www.steamidfinder.com/lookup/)
- Insert your handle or profile url
- You now see something like this in SteamID3: [U:1:41639699]
- Only copy this part 41639699
- Open up config.json and enter your ID in Details like this

```json
{
   "Games":{
      "Overwatch":{
         "Default":{
            "Details":"41639699",
            "State":""
         }
      }
   }
}

```