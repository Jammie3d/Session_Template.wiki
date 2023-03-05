# Loading in the Dummy Levels
## Folder Structure
This method is very similar to how the GameMode and PMAT dummy files work. You will need to create these folders in your Content Folder:

`Art\Env\NYC`

![Folder Structure](https://user-images.githubusercontent.com/60801006/222936696-4767a272-c14a-469b-baae-d2e7e92d4680.png)

As with the `Data` folder **DO NOT** copy these folders from your Cooked Content into your session directory, or include them in your release .zip file.

## Dummy Levels
In the Top left go to Window > Levels, this is where you can see a list of all the level files that are in your project.

![Window>Levels](https://user-images.githubusercontent.com/60801006/222936709-99281df0-26d7-4612-9a18-a74e040f5173.png)

Click on Levels > Create New... and create 3 Empty Levels in `Content\Art\Env\NYC` with the following names:

`NYC01_Sky`

`NYC01_PostProcess`

`NYC01_SFX`

![Create New...](https://user-images.githubusercontent.com/60801006/222936721-73d996fb-6bff-4b12-9ac0-7705c8d3e108.png)

![Empty Level](https://user-images.githubusercontent.com/60801006/222936730-26eec8c6-1f05-4b48-afa7-cb5506a8fc3a.png)

![Save Level As](https://user-images.githubusercontent.com/60801006/222936738-2366c0b6-2778-4011-819e-75b4c5bbc4c1.png)

Once the files are in place you will need to tell the game to load them, right click on each new level and set them to be always loaded.

![Always Loaded](https://user-images.githubusercontent.com/60801006/222936742-71141462-ead4-47fa-a05d-1b8abeaa5047.png)

If done correctly there should be no blue dots to the left of the level names.

**NOTE:** Double clicking on a level will load it, to avoid accidentally making changes in these dummy levels I suggest locking them. When working on your map the Persistent Level should be coloured blue.

## Disabling Custom Lighting
You will also need to disable your existing lighting actors e.g. Atmospheric Fog, Directional Light, PostProcessVolume and SkyLight.
For a list of any other actors that may overlap with the linked vanilla maps, see Bonus section for the actors used by creā-ture.

I suggest moving these lighting actors into one of the dummy files, this way you can revert them and add them back fairly easily.

First, enable the Show: “Only in Current Level” view option in your World Outliner.

![Only In Current Level](https://user-images.githubusercontent.com/60801006/222936750-d0cc1b68-1d53-4688-8f8e-30b6e9bc6bb4.png)

When in the Persistent Level, select your Lighting Actors and Cut them. Change to the `NYC01_Sky` Level and then Paste.

Once they are moved they should be set to be editor only, so that you can use them as basic lights whilst editing your map.
Because they’re Editor Only and in the dummy file, they won't be loaded once you’re ingame.

![Editor Only](https://user-images.githubusercontent.com/60801006/222936760-04db24f3-571f-430b-938e-9a5e40bc29d2.png)

## Final Steps
Make sure that your Project settings are set correctly.

[Project Settings](../wiki/Project-Settings)

Save all, Cook and remember not to copy the `Art` or `Data` folder over.

# Adding Music Without the NYC01_SFX Map (Optional)

If you would like to load in the music player but not the ambient city sounds it's possible by referencing the `PBP_MusicSelector` with a dummy Blueprint Actor.

Firstly, if you have `NYC01_SFX` loaded you no longer need it, simply remove it from the Levels List (Window > Levels).

Then add the following folders to your root Content folder:

`Audio\Music\`

Right click and add a Blueprint Class, select Actor as the Parent Class and name it `PBP_MusicSelector`.

![Parent Class](https://user-images.githubusercontent.com/60801006/164298338-45108897-ae9c-47d8-a67e-c2fbd2e5eaff.png)

![PBP_MusicSelector](https://user-images.githubusercontent.com/60801006/164297753-54d33013-b834-4af2-9fef-cb7da698b804.png)

In your Level Blueprint add a `Spawn Actor from Class` and attach it to the `EventBeginPlay` node, set `Class` to the `PBP_MusicSelector` then right click on `Spawn Transform` and choose `Promote to Variable`.

![Opening Level Blueprint](https://user-images.githubusercontent.com/60801006/164298763-a85ff72e-6126-4f61-8bd9-206dca25464b.png)

![Level Blueprint](https://user-images.githubusercontent.com/60801006/164300184-f4e2795a-a349-4e9f-a870-bc6e492a5492.png)

**NOTE:** As with the `Art` and `Data` folders, you should make sure not to copy the `Audio` folder from your cooked content, and make sure it's not included in your final .zip file.

# Bonus - Actors included in these dummy files
### NYC01_Sky

![NYC01_Sky](https://user-images.githubusercontent.com/60801006/222936790-df470c56-5cdf-4184-b745-f060ce7abec5.png)

### NYC01_PostProcess

![NYC01_PostProcess](https://user-images.githubusercontent.com/60801006/222936792-ca406fe8-80bc-44d7-bac2-e504f435e359.png)

### NYC01_SFX

![NYC01_SFX](https://user-images.githubusercontent.com/60801006/222936800-20cacccb-f9a8-4384-985f-4c79f87c19a2.png)
