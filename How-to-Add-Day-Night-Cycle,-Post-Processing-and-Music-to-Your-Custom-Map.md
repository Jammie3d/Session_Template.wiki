# How to Add Day/Night Cycle, Post Processing and Music to Your Custom Map

## Step 1 - Folder Structure
This method is very similar to how the GameMode and PMAT dummy files work. You will need to create these folders in your project:

`Content\Art\Env\NYC`.

![Folder Structure](https://github.com/JammieDodgerr/Session_Template/blob/main/Wiki/img/Sky_01.png)

As with the Data folder **DO NOT** copy these folders from your Cooked Content into your session directory, or include them in your release .zip file.

## Step 2 - Dummy Levels
Go to Window>Levels in UE4, this is where you can see a list of all the level files that are in your project.

![Window>Levels](https://github.com/JammieDodgerr/Session_Template/blob/main/Wiki/img/Sky_02.png)

Click on Levels>Create New... and create 3 Empty Levels in Content\Art\Env\NYC with the following names:

`NYC01_Sky`

`NYC01_PostProcess`

`NYC01_SFX`

![Create New...](https://github.com/JammieDodgerr/Session_Template/blob/main/Wiki/img/Sky_03.png)

![Empty Level](https://github.com/JammieDodgerr/Session_Template/blob/main/Wiki/img/Sky_04.png)

![Save Level As](https://github.com/JammieDodgerr/Session_Template/blob/main/Wiki/img/Sky_05.png)

Once the files are in place you will need to tell the game to load them, right click on each new level and set them to be always loaded.

![Always Loaded](https://github.com/JammieDodgerr/Session_Template/blob/main/Wiki/img/Sky_06.png)

If done correctly there should be no blue dots to the left of the level names.

**NOTE:** Double clicking on a level will load it, to avoid accidentally making changes in these dummy levels I suggest enabling the Show: “Only in Current Level” view option in your World Outliner.

![Only In Current Level](https://github.com/JammieDodgerr/Session_Template/blob/main/Wiki/img/Sky_07.png)

You will also need to disable your existing lighting actors e.g. Atmospheric Fog, Directional Light, PostProcessVolume and SkyLight.
For a list of any other actors that may overlap with the linked vanilla maps, see Bonus section for the actors used by creā-ture.

I suggest moving these lighting actors into one of the dummy files, this way you can revert them and add them back fairly easily.
You can do this by cutting them from your Persistent Level and pasting them into one of the dummy levels, once they are moved they should be set to be editor only, so that you can use them as basic lights whilst editing your map. Because they’re in the dummy file, they won't be loaded once you’re ingame.

![Editor Only](https://github.com/JammieDodgerr/Session_Template/blob/main/Wiki/img/Sky_08.png)

Once you save all of the levels I also suggest locking the dummy files with the padlock icon.
## Step 3 - Final Steps
As this technique is using dynamic lighting you will need to make sure LPV is enabled in your Project Settings.

Save all, Cook and remember not to copy the Art folder over.

## Bonus - Actors included in these dummy files
###NYC01_Sky

![NYC01_Sky](https://github.com/JammieDodgerr/Session_Template/blob/main/Wiki/img/Bonus_01.png)

###NYC01_PostProcess

![NYC01_PostProcess](https://github.com/JammieDodgerr/Session_Template/blob/main/Wiki/img/Bonus_02.png)

###NYC01_SFX

![NYC01_SFX](https://github.com/JammieDodgerr/Session_Template/blob/main/Wiki/img/Bonus_03.png)