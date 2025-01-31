Here is a working config.json file.  
Download the pre-made file here: [config.json](https://raw.githubusercontent.com/Dekirai/MultiPresence/refs/heads/main/MultiPresence/config.json) (Right-Click -> Save as..)

You can also remove any games you don't want in this file to keep it cleaner, you don't need to have everything in there.  
For example, if you only want to play Kingdom Hearts II, you can remove everything but Kingdom Hearts II.  
Note that the file is not required for MultiPresence to work, it's just optional so that users can edit the details and state to their liking.  
A list of placeholders for each game can be found [here](https://github.com/Dekirai/MultiPresence/tree/main/Placeholders).    

Here is an example on how the file can look like

```json
{
  "Games": {
    "Call of Duty®": {
      "Default": {
        "Details": "{steam_display}",
        "State": "",
        "LargeAsset": "logo",
        "SmallAsset": "",
        "LargeAssetText": "Call of Duty®",
        "SmallAssetText": "",
        "Button1Text": "",
        "Button1URL": "",
        "Button2Text": "",
        "Button2URL": ""
      },
      "Zombies": {
        "Details": "Playing {mode}",
        "State": "Surviving on {map}",
        "LargeAsset": "logo",
        "SmallAsset": "",
        "LargeAssetText": "Call of Duty®",
        "SmallAssetText": "",
        "Button1Text": "",
        "Button1URL": "",
        "Button2Text": "",
        "Button2URL": ""
      }
    },
    "CRISIS CORE –FINAL FANTASY VII– REUNION": {
      "Default": {
        "Details": "Lv. {level} ({difficulty})",
        "State": "HP: {hp}/{maxhp} | MP: {mp}/{maxmp}",
        "LargeAsset": "logo",
        "SmallAsset": "",
        "LargeAssetText": "CRISIS CORE –FINAL FANTASY VII– REUNION",
        "SmallAssetText": "",
        "Button1Text": "",
        "Button1URL": "",
        "Button2Text": "",
        "Button2URL": ""
      },
      "Mission": {
        "Details": "[In Mission] Lv. {level} ({difficulty})",
        "State": "HP: {hp_mission}/{maxhp_mission} | MP: {mp_mission}/{maxmp_mission}",
        "LargeAsset": "logo",
        "SmallAsset": "",
        "LargeAssetText": "CRISIS CORE –FINAL FANTASY VII– REUNION",
        "SmallAssetText": "",
        "Button1Text": "",
        "Button1URL": "",
        "Button2Text": "",
        "Button2URL": ""
      }
    },
    "Final Fantasy VII Rebirth": {
      "Default": {
        "Details": "HP: {hp}/{maxhp} | MP: {mp}/{maxmp}",
        "State": "Level {level} - Chapter {chapter}",
        "LargeAsset": "logo",
        "SmallAsset": "",
        "LargeAssetText": "Final Fantasy VII Rebirth",
        "SmallAssetText": "",
        "Button1Text": "",
        "Button1URL": "",
        "Button2Text": "",
        "Button2URL": ""
      }
    },
    "Hello Kitty": {
      "Default": {
        "Details": "{steam_display}",
        "State": "",
        "LargeAsset": "logo",
        "SmallAsset": "",
        "LargeAssetText": "Hello Kitty Island Adventure",
        "SmallAssetText": "",
        "Button1Text": "",
        "Button1URL": "",
        "Button2Text": "",
        "Button2URL": ""
      }
    },
    "Kingdom Hearts Final Mix": {
      "Default": {
        "Details": "Lv. {level} ({difficulty})",
        "State": "{room}",
        "LargeAsset": "{world_icon_name}",
        "SmallAsset": "",
        "LargeAssetText": "{world}",
        "SmallAssetText": "",
        "Button1Text": "",
        "Button1URL": "",
        "Button2Text": "",
        "Button2URL": ""
      }
    },
    "Kingdom Hearts II Final Mix": {
      "Default": {
        "Details": "Lv. {level} ({difficulty})",
        "State": "{room}",
        "LargeAsset": "{world_icon_name}",
        "SmallAsset": "",
        "LargeAssetText": "{world}",
        "SmallAssetText": "",
        "Button1Text": "",
        "Button1URL": "",
        "Button2Text": "",
        "Button2URL": ""
      }
    },
    "Marvel's Spider-Man Remastered": {
      "Default": {
        "Details": "Health: {health} (Level {level})",
        "State": "Swinging in {location}",
        "LargeAsset": "logo",
        "SmallAsset": "",
        "LargeAssetText": "Marvel's Spider-Man Remastered",
        "SmallAssetText": "",
        "Button1Text": "",
        "Button1URL": "",
        "Button2Text": "",
        "Button2URL": ""
      }
    },
    "Mega Man Battle Network 6": {
      "Default": {
        "Details": "HP: {hp}/{maxhp}",
        "State": "{location}",
        "LargeAsset": "logo",
        "SmallAsset": "",
        "LargeAssetText": "Mega Man Battle Network 6",
        "SmallAssetText": "",
        "Button1Text": "",
        "Button1URL": "",
        "Button2URL": "",
        "Button2Text": ""
      },
      "In_Battle": {
        "Details": "HP: {hp_battle}/{maxhp_battle}",
        "State": "{location} (In Battle)",
        "LargeAsset": "logo",
        "SmallAsset": "",
        "LargeAssetText": "Mega Man Battle Network 6",
        "SmallAssetText": "",
        "Button1Text": "",
        "Button1URL": "",
        "Button2Text": "",
        "Button2URL": ""
      }
    },
    "Overwatch": {
      "Default": {
        "Details": "{steam_display}",
        "State": "",
        "LargeAsset": "logo",
        "SmallAsset": "",
        "LargeAssetText": "Overwatch 2",
        "SmallAssetText": "",
        "Button1Text": "",
        "Button1URL": "",
        "Button2Text": "",
        "Button2URL": ""
      }
    },
    "Vampire Survivors": {
      "Default": {
        "Details": "In Main Menu",
        "State": "Coins: {coins}",
        "LargeAsset": "logo",
        "SmallAsset": "",
        "LargeAssetText": "Vampire Survivors",
        "SmallAssetText": "",
        "Button1Text": "",
        "Button1URL": "",
        "Button2Text": "",
        "Button2URL": ""
      },
      "Default_Adventure": {
        "Details": "In Main Menu",
        "State": "{adventure} - Coins: {coins}",
        "LargeAsset": "logo",
        "SmallAsset": "",
        "LargeAssetText": "Vampire Survivors",
        "SmallAssetText": "",
        "Button1Text": "",
        "Button1URL": "",
        "Button2Text": "",
        "Button2URL": ""
      },
      "Ingame": {
        "Details": "{character} - Lv. {level} - Coins: {coinsingame}",
        "State": "🕑{time} {stage} - Kills: {kills}",
        "LargeAsset": "logo",
        "SmallAsset": "book",
        "LargeAssetText": "Vampire Survivors",
        "SmallAssetText": "{modes}",
        "Button1Text": "",
        "Button1URL": "",
        "Button2Text": "",
        "Button2URL": ""
      },
      "Ingame_Adventure": {
        "Details": "{character} - Lv. {level} - Coins: {coinsingame}",
        "State": "🕑{time} {stage} - Kills: {kills}",
        "LargeAsset": "logo",
        "SmallAsset": "book",
        "LargeAssetText": "Vampire Survivors",
        "SmallAssetText": "Playing {adventure} - Modes: {modes}",
        "Button1Text": "",
        "Button1URL": "",
        "Button2Text": "",
        "Button2URL": ""
      }
    },
    "Visions of Mana": {
      "Default": {
        "Details": "Lv. {level} ({difficulty})",
        "State": "HP: {hp}/{hpmax} | MP: {mp}/{mpmax}",
        "LargeAsset": "logo",
        "SmallAsset": "",
        "LargeAssetText": "Visions of Mana",
        "SmallAssetText": "",
        "Button1Text": "",
        "Button1URL": "",
        "Button2Text": "",
        "Button2URL": ""
      }
    }
  }
}
```
