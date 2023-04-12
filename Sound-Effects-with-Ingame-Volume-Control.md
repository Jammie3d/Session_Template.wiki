When adding custom Audio to your map it's a good idea to have a way to control the volume, if we set up a Sound Class dummy file we can use the ingame settings to work with our own sounds.

Firstly, add the following folders to your Content folder:

`Audio\SoundClasses\`

Right Click and create a new Sound Class and name it `SNDCLASS_Sfx`.

![Add Sound Class](https://user-images.githubusercontent.com/60801006/168696950-867fbd3f-cc30-4891-aecb-fc7d0d8dfac7.png)

Now you just need to set `SNDCLASS_Sfx` as the Sound Class for for your Sound Waves and/or Sound Cues.

If you would like to have your sounds controlled by the Ambience volume slider instead, simply rename `SNDCLASS_Sfx` to `SNDCLASS_Ambiances`

As always with dummy files, make sure not to copy the `Audio` folder into your Session directory or include it with your release .zip file.

**Sound Cue:**

![Sound Cue Example](https://user-images.githubusercontent.com/60801006/168697202-17b2e732-f8b2-4a6b-8157-a40e544b08b4.png)

**Sound Wave:**

![Sound Wave Example](https://user-images.githubusercontent.com/60801006/168697277-fcbc727f-917b-4948-af22-9a1ee361abc4.png)