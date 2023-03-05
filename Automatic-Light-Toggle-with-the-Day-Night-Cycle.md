## Actor Tags

When using Session's built in Sky you simply need to set the Actor tag to `NightLight` on each light.

**NOTE:** Not to be confused with the Component tag. If you can't see where to set the Actor tag, it's under the Advanced Options.

If done correctly they will automatically toggle off during the day, and on at night.

![Actor Tag Screenshot](https://user-images.githubusercontent.com/60801006/222936589-978428e5-55fd-4c3b-bca0-8bc09701052f.png)


## Emissive Materials

You may also want to change the emissive properties of a material when the time of day changes.

Here we're essentially grabbing the SkyAtmosphere's brightness, inverting it and then using it to drive the strength of our Emission.

![Day/Night Check Node Closeup](https://user-images.githubusercontent.com/60801006/165182258-8849a059-479c-42eb-a978-d62b54738714.png)

![Emissive Material Graph](https://user-images.githubusercontent.com/60801006/222936604-cad62e54-38f4-4f58-b44a-51e32a83e32c.png)

As you can see here, you can combine this with a mask texture to specify where the emission should be.

**NOTE:** You can test to see if your material toggles correctly in the editor by rotating the Directional Light (Ctrl + L).

For more information on how to set up an Emissive material, check the UE4 Documentation:
[Using the Emissive Material Input](https://docs.unrealengine.com/4.27/en-US/RenderingAndGraphics/Materials/HowTo/EmissiveGlow/)