## Introduction

One of the most important ideas in the game is the isometric view. We wanted to be able to place both 2D and 3D shapes in a way such that seen from the z-axis with an orthographic camera it would look like a 3D grid. Note that the idea of the grid is very important since the whole back-end is thought of in terms of a 2D grid. What our solution does is translating grid coordinates to points in 3D in a way that it preserves the illusion of it being a grid. Of course, the sprites also need to be designed in a specific way. In this section, we will explain the maths behind it.

![Behind the scenes](http://i68.tinypic.com/ilejpl.png)

There are two files that have a vital role in the implementation of the isometric view: 
* `Constants.cs`, which holds the variables `IsometricShiftX` and `IsometricShiftY`.
* `IsometricPosition.cs`, which is attached to every game object in the scene and is used to set their positions.

## Constants

Currently, the values are the following:

![values](http://www.sciweavers.org/upload/Tex2Img_1504884260/render.png)

If we take a tile with an isometric view, this is what these values represent:

![](http://i67.tinypic.com/33cqbk2.png)

