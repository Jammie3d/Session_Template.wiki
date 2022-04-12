## Folder Structure
This method is very similar to how the GameMode and PMAT dummy files work. You will need to create these folders in your Content Folder:

`Art\Env\NYC`

![Folder Structure](https://github.com/JammieDodgerr/Session_Template/blob/main/Wiki/img/Sky_01.png)

As with the Data folder **DO NOT** copy these folders from your Cooked Content into your session directory, or include them in your release .zip file.

## Dummy Levels
In the Top left go to Window > Levels, this is where you can see a list of all the level files that are in your project.

![Window>Levels](https://github.com/JammieDodgerr/Session_Template/blob/main/Wiki/img/Sky_02.png)

Click on Levels > Create New... and create 3 Empty Levels in `Content\Art\Env\NYC` with the following names:

`NYC01_Sky`

`NYC01_PostProcess`

`NYC01_SFX`

![Create New...](https://github.com/JammieDodgerr/Session_Template/blob/main/Wiki/img/Sky_03.png)

![Empty Level](https://github.com/JammieDodgerr/Session_Template/blob/main/Wiki/img/Sky_04.png)

![Save Level As](https://github.com/JammieDodgerr/Session_Template/blob/main/Wiki/img/Sky_05.png)

Once the files are in place you will need to tell the game to load them, right click on each new level and set them to be always loaded.

![Always Loaded](https://github.com/JammieDodgerr/Session_Template/blob/main/Wiki/img/Sky_06.png)

If done correctly there should be no blue dots to the left of the level names.

**NOTE:** Double clicking on a level will load it, to avoid accidentally making changes in these dummy levels I suggest locking them. When working on your map the Persistent Level should be coloured blue.

## Disabling Custom Lighting
You will also need to disable your existing lighting actors e.g. Atmospheric Fog, Directional Light, PostProcessVolume and SkyLight.
For a list of any other actors that may overlap with the linked vanilla maps, see Bonus section for the actors used by creā-ture.

I suggest moving these lighting actors into one of the dummy files, this way you can revert them and add them back fairly easily.

First, enable the Show: “Only in Current Level” view option in your World Outliner.

![Only In Current Level](https://github.com/JammieDodgerr/Session_Template/blob/main/Wiki/img/Sky_07.png)

When in the Persistent Level, select your Lighting Actors and Cut them. Change to the `NYC01_Sky` Level and then Paste.

Once they are moved they should be set to be editor only, so that you can use them as basic lights whilst editing your map.
Because they’re Editor Only and in the dummy file, they won't be loaded once you’re ingame.

![Editor Only](https://github.com/JammieDodgerr/Session_Template/blob/main/Wiki/img/Sky_08.png)

## Final Steps
Make sure that your Project settings are set correctly.

![Project Settings](https://github.com/JammieDodgerr/Session_Template/blob/main/Wiki/img/Sky_09.png)

Project Settings > Engine > Rendering > Lighting

- Allow Static Lighting = False
- Generate Mesh Distance Fields = True
- Eight Bit Mesh Distance Fields = True
- Light Propogation Volumes = True

Save all, Cook and remember not to copy the Art or Data folder over.

## Bonus - Actors included in these dummy files
### NYC01_Sky

![NYC01_Sky](https://github.com/JammieDodgerr/Session_Template/blob/main/Wiki/img/Bonus_01.png)

### NYC01_PostProcess

![NYC01_PostProcess](https://github.com/JammieDodgerr/Session_Template/blob/main/Wiki/img/Bonus_02.png)

### NYC01_SFX

![NYC01_SFX](https://github.com/JammieDodgerr/Session_Template/blob/main/Wiki/img/Bonus_03.png)