## Introduction

One of the most important ideas in the game is the isometric view. We wanted to be able to place both 2D and 3D shapes in a way such that seen from the z-axis with an orthographic camera it would look like a 3D grid. Note that the idea of the grid is very important since the whole back-end is thought of in terms of a 2D grid. What our solution does is translating grid coordinates to points in 3D in a way that it preserves the illusion of it being a grid. Of course, the sprites also need to be designed in a specific way. In this section, we will explain the maths behind it.

![Behind the scenes](http://i68.tinypic.com/ilejpl.png)

There are two files that have a vital role in the implementation of the isometric view: 
* `Constants.cs`, which holds the variables `IsometricShiftX` and `IsometricShiftY`.
* `IsometricPosition.cs`, which is attached to every game object in the scene and is used to set their positions.

## Constants

If we take a tile with an isometric view, this is what the values represent:

![](http://i65.tinypic.com/2afcyol.png)

Currently the ration between them is 1/sqrt(3) because of the angle that we have chosen for the view. We have 120 degrees on the vertical corners and 60 degrees on the horizontal corners, which is the standard isometric view. It is important to preserve this ratio since otherwise the sprites won't look right. However, it is perfectly fine to increase the scale.

## IsometricPosition

The key function in this script is the following:

```
public void Set(float x, float y, float relativeDepth)
{
    this.x = x;
    this.y = y;
    this.depth = x + y + relativeDepth;

    ChangeAllSpriteRenderersSortingOrder();

    transform.position = new Vector3(
        (x - y) * Constants.IsometricShiftX * ShiftScale,
        (x + y) * Constants.IsometricShiftY * ShiftScale,
	this.depth);
}
```
The idea is that we should never set the position of the game objects directly and instead do it always through this script.

It takes a 2D coordinate representing the object's position in the grid and a relative depth which is by default set to zero but that might be useful if we need to push a sprite further back, namely floor tiles. The camera is in the z-axis, so the z value represents the depth, which increases as the sum of the coordinates increase. And to compute the actual x and y values we use the isometric shifts described above. The adding and subtracting involved might not be that intuitive, so let's consider an example. Let's forget about the z-axis and observe the scene from the point of view of the camera. In this case we want to place an object in the position (2,1) in the grid, say. From the formulas above we notice that it has to go 3 `IsometricShiftY`s up and 1 `IsometricShiftX` right, as illustrated in:

![tiles](http://i68.tinypic.com/2ue7390.png)
