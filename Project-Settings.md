# Materials

In order for Materials to cook properly you will need to set `Share Material Shader Code` to False.

Project Settings > Project > Packaging

![Share Material Shader Code](https://user-images.githubusercontent.com/60801006/163379449-d1a6ef23-3b62-45ea-b68f-45a7201cb576.png)

# Lighting
![Lighting Settings](https://user-images.githubusercontent.com/60801006/163379852-9170edb6-7873-48eb-8f19-75efe4a0e8df.png)

Project Settings > Engine > Rendering > Lighting

- Allow Static Lighting = False
- Generate Mesh Distance Fields = True
- Eight Bit Mesh Distance Fields = True
- Light Propogation Volumes = True

You should also ensure that all lights in your scene are set to movable.

# Collisions

It is also reccomended that you set your collision complexity to use `Use Simple Collision As Complex`.

Project Settings > Engine > Physics > Simulation

![Use Simple Collision as Complex](https://user-images.githubusercontent.com/60801006/163379971-ef61555b-6686-43ad-a0ee-57bdf424b1dc.png)

