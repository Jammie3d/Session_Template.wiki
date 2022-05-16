# Random Spawnpoint at Level Start

Add multiple `Player Start` actors to your level in different locations.

Open your Level Blueprint and add a `Get All Actors Of Class` node, connect it to `Event BeginPlay`.

![Open level Blueprint](https://user-images.githubusercontent.com/60801006/164298763-a85ff72e-6126-4f61-8bd9-206dca25464b.png)

In the `Actor Class` dropdown, select `PlayerStart`. Right click on `Out Actors` and `Promote to Variable`.

Attach the `Out Actors` Set output to a `Length` array node and a `Get (A Copy)` node. Add a `Random Integer` between the `Length` and `Get (A Copy)` nodes.

Attach the `Get (A Copy)` node to a `Restart Player at Player Start` node and attach the Exec white line.

Attach `Get Game Mode` and `Get Player Controller` nodes to the `Restart Player at Player Start`.

![Nodes](https://user-images.githubusercontent.com/60801006/165000421-ab5177d1-3c19-4497-b45b-5db5c201570c.png)

# Sound Effects with Ingame Volume Control

When adding Audio to your map it's a good idea to have a way to control the volume, if we set up a Sound Class dummy file we can use the ingame settings to work with our custom sounds.

Firstly, add the following folders to your Content folder:

`Audio\SoundClasses\`

Right Click and create a new Sound Class and name it `SNDCLASS_Sfx`.

![Add Sound Class](https://user-images.githubusercontent.com/60801006/168696950-867fbd3f-cc30-4891-aecb-fc7d0d8dfac7.png)

Now you just need to set `SNDCLASS_Sfx` as the Sound Class for for your Sound Waves and/or Sound Cues.

As always with dummy files, make sure not to copy the `Audio` folder into your Session directory or include it with your release .zip file.

**Sound Cue:**

![Sound Cue Example](https://user-images.githubusercontent.com/60801006/168697202-17b2e732-f8b2-4a6b-8157-a40e544b08b4.png)

**Sound Wave:**

![Sound Wave Example](https://user-images.githubusercontent.com/60801006/168697277-fcbc727f-917b-4948-af22-9a1ee361abc4.png)