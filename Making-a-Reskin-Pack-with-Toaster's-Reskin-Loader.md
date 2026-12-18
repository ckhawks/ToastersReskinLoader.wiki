# The Simple Way
**READ THIS**: There is now an **easier way** to create reskin packs for Toaster's Reskin Loader. Check out the [Reskin Pack Workshop](https://github.com/ckhawks/ReskinPackWorkshop) tool.

Reskin Pack Workshop is a desktop application that can streamline the reskin pack creation process as well as Steam Workshop uploading.

### Install
Navigate to the [Reskin Pack Workshop](https://github.com/ckhawks/ReskinPackWorkshop) GitHub page.  
Look for the releases on the right side:  
<img width="292" height="121" alt="image" src="https://github.com/user-attachments/assets/0eeb56cc-6ae5-4369-9ff7-7b882398f0c2" />  
Then find the most recent one, and download the .exe:  
<img width="1240" height="1117" alt="download-" src="https://github.com/user-attachments/assets/7537c8ff-22c1-4c8e-a4bd-f165cbcfb19a" />  

Run the .exe to run Reskin Pack Workshop.


# The Manual Way: Making a Reskin Pack
1. Create a folder at `steamapps/common/Puck/reskinpacks/YourReskinPack`.
2. Create a new file in this folder called `reskinpack.json`.
3. Place the textures you want to include with your pack inside this folder, organized however makes the most sense to you.
4. Open the `reskinpack.json` file in a plain-text editor, such as VS Code or Notepad++. Do not use Wordpad or Word.
5. Copy the following template and paste it into this file:
```json
{
  "name": "Stellaric's Reskins",
  "unique-id": "stellarics-reskins",
  "version": "1.0.0",
  "pack-format": 1,
  "reskins": [
    {
      "type": "stick_attacker",
      "name": "Marbled Red, Modified",
      "path": "textures/sticks/attacker/marbled-red.png"
    },
    {
      "type": "rink_ice",
      "name": "Cool ice",
      "path": "textures/rink_ice/cool-ice.png"
    },
    {
      "type": "jersey_torso",
      "name": "Awesome Red Jersey",
      "path": "textures/jerseys/red-awesome-jersey-torso.png"
    }
  ]
}
```
6. Modify the `name` and `unique-id` fields.
   - Choose whatever name you would like your pack to show up as within Toaster's Reskin Loader as the name.
   - Choose a `unique-id` that is related to that name.
   - The `unique-id` should not have any spaces or non-standard characters (only alphanumeric and dashes or underscores).
   - You may modify `version` as you update your pack, but it is not currently used by Toaster's Reskin Loader.
   - Do not modify `pack-format`; this is used internally by Toaster's Reskin Loader.
7. At this point, you are ready to start filling out the reskins section.

# Defining Reskins
Every reskin (each different texture) requires its own entry in the `reskinpack.json` file.
- The `type` field is used to define what reskin category the texture is targeting. The options are:
   - `stick_attacker` - Attacker stick textures
   - `stick_goalie` - Goalie stick textures
   - `rink_ice` - Ice texture
   - `net` - Goal net texture
   - `puck` - Puck texture
   - `jersey_torso` - Jersey torso texture
   - `jersey_groin` - Jersey groin texture
   - `legpad` - Goalie leg pads
   - `helmet` - Skater and goalie helmet (shared)
   - `goalie_mask` - Goalie lower neck shield
   - `tape` - Stick tape (any stick, blade or shaft). See the [tape guide](How-to-Reskin-—-Texture-Templates-and-Guides#stick-tape).
   - _The old `tape_attacker_blade`, `tape_attacker_shaft`, `tape_goalie_blade` and `tape_goalie_shaft` types stopped working in Puck B1676, when the game started winding tape in code. TRL skips them._
- The `name` field defines what the reskin will visually be displayed as within Toaster's Reskin Loader. _This name ideally should not be modified after your pack as been released, as the user profile looks for reskins by this name when loading._
- The `path` field defines where the texture image is located, relative to the root folder containing the `reskinpack.json` file. _The path should **NOT** start with a slash, and the path should end with your file's name (marbled-red.png, in the above sample)._

![image](https://github.com/user-attachments/assets/b924ffb5-4de8-4bc6-85ae-9ce9881d7977)

At this point, you can begin to define your own reskin entries within your `reskinpack.json`. _**Make sure to be VERY particular when it comes to the details.**_ It will not work at all if you miss a comma or a bracket or misspell something or any errors like that.

Once you have finished adding reskin entries, you can validate your file using a website like [JSON Validator](https://jsonformatter.curiousconcept.com/). This will show you if there are errors in your formatting.

# Working on your pack further
- Toaster's Reskin Loader **allows reloading while the game is open**. If you modify your `reskinpack.json` file, or modify a texture that is included in your pack, it will be reloaded when you click the "Reload" button within Toaster's Reskin Loader, and live update in the menu or in game. This can be especially useful for quickly iterating on ice, puck, or stick textures, for example.

# Publishing
Once you have all of your reskin entries defined and everything is formatted as you would like it to be, you can export your pack to the Steam Workshop.

**IMPORTANT**: You can upload to the Steam Workshop with [Reskin Pack Workshop](https://github.com/ckhawks/ReskinPackWorkshop). The installation guide is at the top of this page. **You do not need to do any of the other steps here if you're using RPW.**

---

## Old Way
While a little finnicky, I have used [Steam Workshop Uploader](https://github.com/nihilocrat/SteamWorkshopUploader). After downloading and extracting to your desired location, you have to edit `steam_appid.txt` to match your Puck's app ID, which is `2994020`.

![image](https://github.com/user-attachments/assets/9f675a73-f263-4e07-a0c8-a4db741b8e42)


Afterwards, you can open `SteamWorkshopUploader.exe`. Enter a name for your workshop item in the bottom left (this name is only for your purposes), and click "Create Item".

![image](https://github.com/user-attachments/assets/d7666b45-910f-4ca1-aa27-2560680bf33b)

- Copy your files from inside your `steamapps/common/Puck/reskinpacks/YourReskinPack` folder to the `SteamWorkshopUploader/WorkshopContent/YourReskinPack` folder, such that your `reskinpack.json` file is at `SteamWorkshopUploader/WorkshopContent/YourReskinPack/reskinpack.json`, with your desired textures in their designated locations relative to the `reskinpack.json` file.
- You can place your thumbnail for your Workshop upload at `SteamWorkshopUploader/WorkshopContent/YourReskinPack-Thumbnail.png`. Then, for "Preview image filename", write `YourReskinPack-Thumbnail.png`.
- Write your title and description. I recommend writing the description in a separate Notepad document, as this application likes to clear your input fields for some reason. You can use [BBCode tags](https://www.bbcode.org/reference.php) to format your description.
- For tags, enter the following `Resource Pack, Client-sided, B202`. Change the build number to whatever version the game is currently.
- Select Public for visiblity.
- Write a change note, such as "Initial workshop upload!"
- Click Submit.

Almost there! There's one more step that will make it easier for people interested in your reskin pack to use it.

On your item's Steam Workshop page, within the Owner Controls click on "Add/Remove Required Items".

![image](https://github.com/user-attachments/assets/cd411ba6-6796-4748-9f45-a744199e054b)

Switch the tab to Subscribed Items, find Toaster's Reskin Loader, and add it as a required dependency. This will prompt users who subscribe to your Workshop item to also subscribe to Toaster's Reskin Loader so that they can actually use your reskin pack.

**Congratulations, you've successfully published your reskin pack on the Steam Workshop ready for someone to download!** Now, you can share your reskin pack's link with others, and they will be able to subscribe to the pack and immediately use it with Toaster's Reskin Loader in Puck.