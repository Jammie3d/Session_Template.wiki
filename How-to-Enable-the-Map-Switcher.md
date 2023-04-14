In custom maps the Select Map option in the pause menu does not work by default.
However, all that's needed is a dummy blueprint file.

Create a `Transit` folder in your `Content` root directory.

In the `Transit` folder, create a Blueprint Class and select Actor as the Parent Class, name it `PBP_TransitManager`.

Drag the `PBP_TransitManager` into your map, the location does not matter but I'd suggest placing it at 0, 0, 0.

As with other dummy files, ensure that you do not copy the `Transit` folder into your Session directory or include it in your release .zip file.

![Blueprint Actor](https://user-images.githubusercontent.com/60801006/231925411-779c9f5a-d94f-4c63-aeaa-2e06eb7d5065.png)
