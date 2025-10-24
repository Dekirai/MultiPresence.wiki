# What are placeholders?
Placeholders are specific strings that get replaced with values read from the game if written correctly.  
So for example if I am playing Devil May Cry 3 and I use `{maxhealth}` as a placeholder it would display my current max health that I have in the game
# How to set up placeholders
First, make sure you have a folder named "Config" at this location -> `../MultiPresence/Assets/Config/`  
If you do not have such folder, please download the latest [Config.zip](https://github.com/Dekirai/MultiPresence/raw/refs/heads/main/Config.zip) and paste the "Config" folder into the "Assets" folder.  
In said folder there should be many .json files for each game MultiPresence supports.  
If you don't care about all the games you can just delete the ones you don't need or don't want to change
# How to actually use it
In this example I use `Dark Souls`.  
I will now go into the config folder and search for `Dark Souls I.json` and open it with any editor program.

This is what I see now
```json
{
   "Games":{
      "Dark Souls: Remastered":{
         "Default":{
            "Details":"Lv. {level} - {class}",
            "State":"{hp}/{maxhp} HP - {mp}/{maxmp} MP",
            "LargeAsset":"logo",
            "SmallAsset":"",
            "LargeAssetText":"Dark Souls: Remastered",
            "SmallAssetText":"",
            "Button1Text":"",
            "Button1URL":"",
            "Button2Text":"",
            "Button2URL":""
         }
      }
   }
}
```
Now you already see how placeholders are being used.  
All you have to do is change it to whatever you'd like.    

For example, I want people to see how many times I have died.  
In my case, I want to show it on "Details", so I take this line `"Details":"Lv. {level} - {class}"` and customize it to my liking.  
I don't care about level or class, so I change it to `"Details":"{nickname} - Deaths: {deaths} (NG+{clearcount})"`  
As you can see, I completely changed the line and it would now show my nickname, my total deaths, and my current NG+ count.  
# Making use of the Buttons
Buttons are kind of buggy, they're invisible to you, but others can see them.  
You can either log into another account using a multi-client or any other device, or just ask a friend what the button looks like.  
To make the buttons really work, __**you need to enter**__ a URL to make the button visible.  
If you don't want to provide a URL, you can simply put in `about:blank`, which will not follow any URL or open the browser at all.  
Also, if you use Button2 but Button1 is empty, then no button will be displayed.  
You must always use Button1 to use Button2.  

So using `Dark Souls I` again, we could do this
```json
{
   "Games":{
      "Dark Souls: Remastered":{
         "Default":{
            "Details":"Lv. {level} - {class}",
            "State":"{hp}/{maxhp} HP - {mp}/{maxmp} MP",
            "LargeAsset":"logo",
            "SmallAsset":"",
            "LargeAssetText":"Dark Souls: Remastered",
            "SmallAssetText":"",
            "Button1Text":"NG+{clearcount}",
            "Button1URL":"about:blank",
            "Button2Text":"Deaths: {deaths}",
            "Button2URL":"about:blank"
         }
      }
   }
}
```
Now on the first button it would display my new game+ count and on the second button it would display my deaths.  
But again, yourself won't see the buttons.