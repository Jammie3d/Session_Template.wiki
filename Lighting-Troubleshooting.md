# Glowing Objects

If you are using the Session ingame sky you may notice some objects glow at certain times of the day.

![example of glowing](https://user-images.githubusercontent.com/60801006/168689411-e2a68baf-87c7-4188-baae-b258ce4ea295.png)

This is caused by the LPV Dynamic Global Illumination, there are two main ways to adjust this.

## GIReplace

If you want to be able to control the effect you can use the `GIReplace` node in your Materials.

![GIReplace example](https://user-images.githubusercontent.com/60801006/168689932-300883d8-4500-4cf6-b767-4ac0cb513271.png)

A value of 0.2 should work for most objects but you can always adjust it or set it to 0 if needs be.

I'd recommend adding this to your Master Material so that it can be easily adjusted in each Material Instance.

[UE4 Documentation: GIReplace](https://docs.unrealengine.com/4.27/en-US/RenderingAndGraphics/Materials/ExpressionReference/Utility/#gireplace)

## Disable GI with Post Processing

Another option is to disable the Global Illumination completly with a Post Processing Volume.

As you can see I have set the priority to 1 to make sure that it works alongside the ingame Post Processing.

![Post Processing Settings](https://user-images.githubusercontent.com/60801006/168690840-a85fcae5-7258-4e4c-ba13-8bd37b4622b3.png)


