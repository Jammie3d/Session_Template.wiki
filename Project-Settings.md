# Game Mode

We need to link to the Session game mode so that we can control the skater in our custom maps.

Firstly add the `Data` folder within your projects `Content` folder.

Then in the `Data` folder, right click to add a Blueprint Class and choose Game Mode Base, name it `PBP_InGameSessionGameMode`.

Now, in the World Settings tab, set the Game Mode Override to `PBP_InGameSessionGameMode`.

![image](https://user-images.githubusercontent.com/60801006/193433205-eabb55fd-ec97-4d97-ad2c-d7afa53c37b7.png)

I would also recommend setting the Default GameMode in your Project Settings under Maps and Modes, as well as your Default Maps.

![image](https://user-images.githubusercontent.com/60801006/193433306-0cb6f097-fbb3-4d95-a056-a08e8b9097b2.png)

**Note:** Make sure that you do not include the `Data` folder in your .zip file when sharing your map.

# Materials

In order for Materials to cook properly you will need to set `Share Material Shader Code` to False.

Project Settings > Project > Packaging

![Share Material Shader Code](https://user-images.githubusercontent.com/60801006/163379449-d1a6ef23-3b62-45ea-b68f-45a7201cb576.png)

# Lighting

Project Settings > Engine > Rendering > Lighting

![Lighting Settings](https://user-images.githubusercontent.com/60801006/163379852-9170edb6-7873-48eb-8f19-75efe4a0e8df.png)

- Allow Static Lighting = False
- Generate Mesh Distance Fields = True
- Eight Bit Mesh Distance Fields = True
- Light Propogation Volumes = True

You should also ensure that all lights in your scene are set to movable.

# Collisions

It is also reccomended that you set your collision complexity to `Use Simple Collision As Complex`.

Project Settings > Engine > Physics > Simulation

![Use Simple Collision as Complex](https://user-images.githubusercontent.com/60801006/163379971-ef61555b-6686-43ad-a0ee-57bdf424b1dc.png)