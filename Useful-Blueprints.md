# Random Spawnpoint at Level Start

Add multiple `Player Start` actors to your level in different locations.

Open your Level Blueprint and add a `Get All Actors Of Class` node, connect it to `Event BeginPlay`.

![Open level Blueprint](https://user-images.githubusercontent.com/60801006/164298763-a85ff72e-6126-4f61-8bd9-206dca25464b.png)

In the `Actor Class` dropdown, select `PlayerStart`. Right click on `Out Actors` and `Promote to Variable`.

Attach the `Out Actors` Set output to a `Length` array node and a `Get (A Copy)` node. Add a `Random Integer` between the `Length` and `Get (A Copy)` nodes.

Attach the `Get (A Copy)` node to a `Restart Player at Player Start` node and attach the Exec white line.

Attach `Get Game Mode` and `Get Player Controller` nodes to the `Restart Player at Player Start`.

![Nodes](https://user-images.githubusercontent.com/60801006/165000421-ab5177d1-3c19-4497-b45b-5db5c201570c.png)

# Simple Light Toggle with Keypress
# Sound Effects with Ingame Volume Control